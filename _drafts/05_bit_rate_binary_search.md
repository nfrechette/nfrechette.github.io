---
layout: post
title: "Why binary search did not pan out for ACL bit rate optimization"
tags: [animation-compression, performance]
description: "Why binary search over bit-rate size groups was 28% to 34% slower than a linear scan in ACL 2.2, due to floating-point noise and asymmetric early rejection."
---
In [ACL 2.2]({% post_url 2026-12-12-acl_v2.2.0 %}), the new bit rate optimizer searches a table of bit-rate permutations sorted by total bit count for each joint. While I designed that search, I opened [issue #495](https://github.com/nfrechette/acl/issues/495) with an obvious question: if more bits give lower error, can we replace the linear scan with a binary search over the size groups? I prototyped it and measured it on two large sets of raw clips (**2,534** and **6,558** clips). It did not pan out: binary search was **28% to 34% slower** and produced **larger** clips.

*TL;DR: Two effects defeated binary search in ACL 2.2. First, floating-point rounding breaks strict monotonicity near the precision threshold, so a plain binary search misses the smallest good group **4.4% to 5.1%** of the time. Second, and far more important, raw-first early rejection makes bad size groups cheap and good size groups expensive. The linear scan walks through cheap bad groups and measures only **1** expensive good group, while binary search probes several expensive good groups.*

## The idea: binary search over size groups

In `find_optimal_bit_rates_v2`, ACL optimizes one joint at a time from the leaves up. Each joint has **1**, **2**, or **3** variable tracks (rotation, translation, and scale), and each track has **25** possible bit rates (from **0** constant bits up to **23** bits per component, plus **32** raw bits).

ACL precomputes all permutations in `transform_bit_rate_permutations.h`, ordered strictly by total bit count:

* **1** variable track: **25** permutations across **25** size groups
* **2** variable tracks: **625** permutations across **57** size groups
* **3** variable tracks: **15,625** permutations across **89** size groups

The linear search starts at the smallest size group and moves up one group at a time. Once a group contains at least one permutation where every critical transform stays within its precision threshold, ACL finishes the rest of that exact size group (to pick the lowest error at that bit count) and stops. Because the table is sorted by size, this guarantees the smallest bit count that meets the precision threshold.

On paper, a linear scan over up to **89** size groups looks wasteful. If error decreases monotonically as the bit count grows, every group below the optimal size is bad and every group at or above it is good. A binary search over the size groups would probe only **5 to 7** groups instead of a linear scan.

I noted one caveat right away in [issue #495](https://github.com/nfrechette/acl/issues/495): if fewer bits can sometimes give a smaller error than more bits, the predicate is not sorted, and binary search could pick a sub-optimal size.

## Is the error actually sorted by size?

As I suspected when I first thought about the problem, floating-point rounding breaks monotonicity. Once the error approaches its floor or the precision threshold, extra bits can shift a quantized value slightly and cause the error to rise instead of fall.

To measure how often this occurs, I ran every permutation for **400** random clips (**167,000** searches total, at level Medium with default settings) drawn from two large data sets of raw clips (**2,534** motion capture clips and **6,558** game clips). For each `(segment, transform)` search and each size group, I recorded two values: the lowest error in that group, and whether the group had at least one permutation that met the precision threshold ("good enough").

| Metric | Data set 1 (2,534 clips) | Data set 2 (6,558 clips) |
| --- | --- | --- |
| Lowest error goes up from one group to the next | **17.8%** of pairs | **15.8%** of pairs |
| "Good enough" stays true after the first good group | **91.6%** | **91.8%** |
| Median `error / precision` of a bad group after the first good group | **1.006** | **1.009** |
| Binary search on "good enough" finds the same group | **95.6%** | **94.9%** |
| Binary search + backward scan of **8** groups finds the same group | **99.8%** | **99.8%** |

The lowest error is clearly not sorted: it goes up between consecutive size groups **15.8% to 17.8%** of the time. You cannot binary search on the error value itself.

The boolean "good enough" flag is much closer to sorted. It stays true after the first good group more than **91%** of the time, and when a later group fails, its median error is only **0.6% to 0.9%** above the precision threshold -- pure noise right at the boundary. A plain binary search on "good enough" still misses the earliest good group **4.4% to 5.1%** of the time, but a short backward scan of **8** groups recovers **99.8%** of the exact linear-search results.

## The binary search prototype

Next, I built a binary search prototype on top of bit rate search v2 and measured it on both full data sets (level Medium, default settings, same executable for each mode).

The prototype worked in three steps:

1. Binary search over the size groups. Inside each probed group, stop at the first permutation that meets the precision threshold (we only need to know whether the group is good).
2. Optionally, scan backward up to **N** groups from the found group to catch an earlier good group that noise hid.
3. Measure the final chosen group in full to pick the permutation with the lowest error at that size, just as the linear search does.

| Setting | Size (Data set 1) | Time (Data set 1) | Size (Data set 2) | Time (Data set 2) |
| --- | --- | --- | --- | --- |
| Linear search | reference | reference | reference | reference |
| Binary search, no backward scan | +0.92% | **+28%** | +1.46% | **+28%** |
| Binary search, backward scan of **8** groups | +0.035% | **+34%** | +0.046% | **+28%** |

Binary search lost on both metrics. Without the backward scan, clips are **0.92% to 1.46% larger** and compression is **28% slower**. With the backward scan of **8** groups, the size overhead nearly vanishes (**+0.035% to +0.046%**), but compression is **28% to 34% slower**.

## Why binary search lost: asymmetric group cost

How can an `O(log G)` binary search be **28% to 34% slower** than an `O(G)` linear scan? The answer lies in the cost of each probe.

When I first opened [issue #495](https://github.com/nfrechette/acl/issues/495), the optimizer rejected a permutation only when one critical transform reached `best_error`, and `best_error` started at `1e10`. Until the search found a good permutation, it had to measure every permutation across every sample of every critical transform. Under that old cost model, every bad size group was expensive, and binary search looked very attractive.

Before I ran the binary search experiment, I landed a much simpler optimization in commit `2d9270e6` (`perf(compression): use the precision to reject bit rate permutations early`). Before the search loop starts, ACL measures the last (raw) permutation first. When its error is within the largest precision of the critical transforms, ACL sets `search_threshold` to that precision. Any permutation whose error exceeds `min(best_error, search_threshold)` on any sample of any critical transform is rejected at once. Because the search would never select such a permutation anyway, the output is bit-for-bit identical, and compression is **57% to 66% faster**.

That single change broke the uniform-cost assumption of binary search. With raw-first early rejection in place, the two kinds of size groups have completely different costs:

* **A bad group (no good permutation) is cheap**: each permutation exceeds the precision threshold right away and exits on its first bad sample.
* **A good group (at least one good permutation) is expensive**: a good permutation never triggers early exit, so ACL must measure it across **every sample** of **every critical transform**.

Once you see that asymmetry, the result makes complete sense:

* **Linear search** walks through cheap bad groups until it hits the first good group. It measures only **1** expensive group and stops.
* **Binary search** probes about **5** groups, and roughly half of them are good -- thus expensive. The backward scan visits even more good groups, and the final group is measured a second time to select its lowest-error permutation.

*Side note: In an earlier comment on the issue, I also wondered whether we could use binary search to guess a good permutation first, and then run a pruned exhaustive search with its error as a bound. Raw-first early rejection already gives us that bound (`search_threshold`) before the search starts, without any guess and without the extra good-group probes.*

## Conclusion

Big-O step counts assume that every probe costs roughly the same amount. In ACL's bit rate optimizer, early rejection makes failed probes much cheaper than successful probes, which flips the trade-off in favor of a simple linear scan.

I closed [issue #495](https://github.com/nfrechette/acl/issues/495) and kept the linear search in ACL 2.2. If the cost model changes in the future -- for example, if we find a much cheaper way to measure a good permutation -- binary search with a backward scan of **8** groups is the variant to try again.
