---
layout: post
title: "Revisiting the ACL bit rate optimization algorithm"
tags: [animation-compression, performance]
description: "How ACL 2.2 replaces top-down chain search with a leaves-first bit rate optimizer, an O(1) subtree transform cache, and early rejection."
---
After I revisited the error metric and studied [joint dominance]({% post_url 2023-02-26-dominance_based_error_estimation %}), I turned my attention to the bit rate optimization algorithm in the Animation Compression Library (ACL). In [ACL 2.2]({% post_url 2026-12-12-acl_v2.2.0 %}), I replaced the original top-down chain search with a leaves-first algorithm that supports every runtime transform type, removes virtual function calls in the hot loop, and cuts both compressed size and compression time.

*TL;DR: ACL 2.1 optimized bit rates from the root down with a factorial search across ancestor chains. ACL 2.2 flips the traversal to leaves first, optimizes one joint at a time against its descendants in O(1) with a relative transform cache, and adds raw-first early rejection plus move-to-front failure order. On **6,558** game clips with 3D scale, ACL 2.2 shrinks memory by **8.4%** and compresses **2.1x** faster.*

## Recap of the old algorithm (v1)

ACL compresses each clip segment with [variable bit rate quantization]({% post_url 2016-11-15-anim_compression_quantization %}): every rotation, translation, and scale sub-track gets the fewest bits that keep the object-space error below the target precision.

In ACL 2.1 and earlier, `find_optimal_bit_rates_v1` worked in two phases:

1. **Local-space lower bound**: for each joint on its own, find the lowest bit rate that meets the precision threshold in local space, as if every parent had infinite precision.
2. **Root-first chain search**: iterate from the root joints down to the leaves. Whenever the object-space error of a joint exceeds its precision threshold, search bit-rate increment permutations across the entire ancestor chain from the root to that joint. Pick the combination with the smallest memory increase that brings the joint below its threshold.

This design had two major limitations:

* **Factorial chain search**: for a chain of `N` joints, the number of bit-rate combinations grows as `O(T * N! * S)` where `T` is the number of transforms and `S` is the number of samples in the segment. The compression level existed largely to cap how much of that `N!` space ACL explored.
* **Repeated ancestor work**: when a child joint fails and forces a parent to take more bits, that parent change also affects every other branch below it -- including sibling branches that the search already visited or has not reached yet.

## Key insights behind the new algorithm (v2)

Three observations led to a much cleaner and faster design.

### Joints have at most one parent, but many children

A skeleton is a tree. In a root-first search, when you optimize a parent joint `X`, you do not yet know the quantization error of its descendants. Later, every descendant that fails forces you to revisit `X` and its ancestors.

If we flip the traversal to **leaves first** (bottom-up), the problem decouples cleanly. When the search reaches joint `X`:

* Every descendant of `X` already has its final quantized bit rate.
* Every ancestor of `X` is still unquantized (exact raw transforms), so the object-space transform of `parent(X)` is known and fixed.

Thus we optimize **only joint `X`**, never a chain of multiple joints. A single joint has at most **3** variable degrees of freedom (rotation, translation, and scale), each with **25** possible bit rates (from **0** constant bits up to **96** raw bits):

* **1** variable track: **25** permutations
* **2** variable tracks: **625** permutations (`25^2`)
* **3** variable tracks: **15,625** permutations (`25^3`)

ACL precomputes these three tables in `transform_bit_rate_permutations.h`, ordered strictly from the lowest total bit count to the highest. There is no `N!` chain expansion.

### Cache relative transforms for O(1) descendant measurement

When we test a candidate bit rate for joint `X`, we must measure the object-space error of `X` and of every descendant `D` in its subtree (its **critical transforms**). A naive implementation multiplies the entire chain from the root down to `D` on every sample and every candidate permutation.

When the transform product is associative (`VQ`, `VQS`, [VQM]({% post_url 2026-11-28-transforms_vqm %}), and `matrix3x4f`), we can evaluate any descendant `D` in constant time:

* For every ancestor not yet optimized, we cache its object-space transform `obj(parent(X))`.
* For every descendant `D` already optimized, we cache its relative transform from the child of `X` down to `D`, denoted `rel(D)`.

For any candidate local transform `local(X)`, two multiplies give the exact object-space transform of `D`:

```
obj(X) = local(X) * obj(parent(X))
obj(D) = rel(D) * obj(X)
```

Once the search selects the best bit rates for `X`, it folds `local(X)` into the cached transform of each descendant (`rel'(D) = rel(D) * local(X)`), ready for `parent(X)`. The cost to measure a descendant is `O(1)`, independent of skeleton depth.

*Side note: Some transform types are not associative. For example, `VQV` discards shear on each product, and a custom adapter can also report `is_associative() == false`. For those types, v2 automatically falls back to a chain multiply from `X` to `D`. For `mesh_rotation` space with `VQ` and `VQS`, ACL uses a dedicated closed-form cache (`mesh_rotation_cache_t`) that keeps `O(1)` measurement.*

Can we trim the critical transform set with [joint dominance]({% post_url 2023-02-26-dominance_based_error_estimation %})? In theory, if one leaf dominates an intermediate joint, we do not need to measure the intermediate joint. In practice, bit rate changes shift which joint dominates, and non-uniform scale or mixed per-joint precisions can break a static dominance map. Thus ACL 2.2 keeps `X` and its descendants in the critical set, checks each against its own precision threshold, and uses dynamic order to skip almost all of them on bad permutations.

### Early rejection and failure-first order

Because the permutation table is sorted by total bit size, the first size group that contains a permutation where every critical transform meets its precision threshold gives the optimal bit count. ACL finishes the other permutations of that exact same bit count (to pick the lowest error at that size) and stops.

Even with `O(1)` measurement, a joint with **3** variable tracks has up to **15,625** permutations. Two simple optimizations reject bad permutations almost immediately, with **zero** change to the output:

1. **Measure the raw permutation first**: before the search finds a valid permutation, `best_error` is initialized to a huge value (`1e10`), so low-bit permutations cannot be rejected early. ACL now measures the last (raw) permutation first. If its error is within the largest precision of the critical transforms, ACL sets `search_threshold` to that precision. Any permutation whose error exceeds `min(best_error, search_threshold)` on any sample of any critical transform is rejected at once. Because the search would never select such a permutation anyway, the output does not change, and compression is **57% to 66%** faster.
2. **Measure the critical transform that failed first**: a permutation fails as soon as *any* critical transform reaches the reject threshold, in any order. Because consecutive permutations of the same joint are very similar, the critical transform that failed on the previous permutation is very likely to fail on the next one too. Whenever a critical transform triggers an early exit, ACL rotates it to the front of `critical_measure_order`. Again, the result is identical, and compression is up to **9x** faster on long clips with scale and deep transform chains.

### Static policies with zero virtual calls

In ACL 2.2, `find_optimal_bit_rates_v2_impl` is a template parameterized by a `policy_t` that bundles the transform math (`vq`, `vqs`, `vqv`, `vqm`, or `matrix3x4`) and the transform metric (`precise_transform_metric` or `shell_transform_metric`).

When you use a built-in transform adapter and a built-in metric, `dispatch_v2_policy` selects a `v2_static_policy`. The compiler sees the exact math and metric at compile time and removes every virtual function call from the inner loop. That change alone made compression **8%** faster with identical output. Custom adapters and custom metrics still work through `v2_adapter_policy`.

## The new algorithm step by step

In summary, `find_optimal_bit_rates_v2` runs as follows for each segment:

1. Convert the raw and initial lossy local poses into the runtime transform type and compute their object-space transforms.
2. Iterate over the joints **leaves first**.
3. If every sub-track of joint `X` is constant or default, fold `local(X)` into the cached transforms of its descendants and continue to the next joint.
4. Build the critical transform list (`X` and its descendants, leaf first) and measure the raw (last) permutation first to tighten `search_threshold` when possible.
5. Loop over the local bit-rate permutations for the variable DOFs of `X`, in order of total bit count:
   * If we already found a valid permutation and the bit count increased, stop.
   * For each critical transform in `critical_measure_order`, measure the maximum error over the segment (with the `O(1)` cache or chain fallback).
   * If a critical transform reaches `min(best_error, search_threshold)`, move it to the front of `critical_measure_order` and reject this permutation.
   * If the worst critical error improves on `best_error`, record this permutation as the new best.
6. Store the best bit rates for `X` and fold `local(X)` into the cached transforms of its descendants.

## Results

The v2 bit rate optimizer and its early-rejection optimizations delivered large gains in both speed and compressed size in [ACL 2.2]({% post_url 2026-12-12-acl_v2.2.0 %}):

* **Zero-virtual static policies**: **8%** faster compression with identical output.
* **Raw-first early rejection**: **57% to 66%** faster compression with identical output.
* **Move-to-front critical transform order**: up to **9x** faster on long clips with scale and deep transform chains, with identical output.
* On **6,558** game clips (**4,276 MB** raw, with 3D scale) at the default **0.01 cm** error threshold, ACL 2.2 shrinks compressed size by **8.4%** (from **181.25 MB** to **166.10 MB**), compresses **2.1x** faster (from **22m 41s** to **10m 58s**), lowers maximum error by **13.9x** (from **3.9834 cm** to **0.2861 cm**), and raises samples below **0.01 cm** from **99.52%** to **99.99%**.
* On a larger production game data set of over **8,000** clips (**16 GB+** raw), compressed size drops **8.2%** (from **391.00 MB** to **358.93 MB**, a **49.38 : 1** ratio), and the number of clips with a maximum error above **0.02 cm** drops from **5,223** to **22**.
