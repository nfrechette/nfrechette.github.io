---
layout: post
title: "Optimal segment length and per-clip segment selection in ACL"
tags: [animation-compression, performance]
description: "How a segment balance bug inflated short clips in ACL, why one segment length does not fit all clips, and how a pre-quantization estimator saves up to 0.67%."
---
When I first implemented [uniform segmenting]({% post_url 2016-11-10-anim_compression_uniform_segmenting %}) in the Animation Compression Library (ACL), I picked an ideal length of **16** samples per segment and a maximum of **31** samples without a systematic measurement ([issue #404](https://github.com/nfrechette/acl/issues/404)). Years later, while I wrote unit tests for `split_samples_per_segment`, I also spotted a bug in segment balance ([issue #403](https://github.com/nfrechette/acl/issues/403)): a clip of **48** samples split into **2** segments of **24** samples instead of **3** segments of **16**. I recently investigated both issues on two large sets of raw clips (**2,534** motion capture clips and **6,558** game clips).

*TL;DR: A bug in `split_samples_per_segment` caused every clip with **33** or more samples to merge its last segment, so short clips ended up with **20 to 24** samples per segment. A balanced nearest-count split fixes that bug and saves **0.13%** on the game data set, but a single fixed length of **16** still cannot fit both short high-motion clips and long slow clips. A fast pre-quantization cost estimator that picks per clip from `{10, 12, 16, 20, 24}` saves **0.17%** on the motion capture data set and **0.67%** (**1.11 MB**) on the game data set, runs up to **3.1% faster**, and needs no binary format or decompression change.*

## The bug in segment balance (issue #403)

In ACL, clips with at most `max_num_samples` (**31**) samples stay as a single segment with no segment range reduction. Clips with **32** or more samples split into multiple segments so that each segment gets its own [range reduction]({% post_url 2016-11-09-anim_compression_range_reduction %}) and bit rates.

The old `split_samples_per_segment` function estimated the segment count as `ceil(num_samples / ideal_num_samples)` and then checked whether the prior segments had enough slack (`max_num_samples - ideal_num_samples`) to absorb the last segment:

```cpp
const uint32_t num_estimated_segments = (num_samples + ideal - 1) / ideal;
const uint32_t last_segment_index = num_estimated_segments - 1;
const uint32_t num_last_segment_samples = ideal - (num_estimated_segments * ideal - num_samples);
const uint32_t slack_per_segment = max_num_samples - ideal;
const uint32_t total_slack_present = last_segment_index * slack_per_segment;

if (total_slack_present >= num_last_segment_samples)
{
    // Spread the last segment across the prior segments and drop it
    ...
    num_segments--;
}
```

With `ideal = 16` and `max_num_samples = 31`, `slack_per_segment` equals **15**. For `num_samples = 32`, `last_segment_index = 1`, so `total_slack_present = 15 < 16` and the clip stays at `[16, 16]`.

For every clip with `num_samples >= 33`, however, `num_estimated_segments >= 3` and `last_segment_index >= 2`. That makes `total_slack_present >= 30`, while `num_last_segment_samples` is always at most **16**. The `if` condition is **always true** for every clip with **33** or more samples, even when the last segment is full (`num_last_segment_samples == 16`) or nearly full (`num_last_segment_samples == 15`).

In practice, the entire loop collapsed to `K = floor((num_samples - 1) / 16)` for all `num_samples >= 33`:

* **47** samples -> **2** segments `[24, 23]`
* **48** samples -> **2** segments `[24, 24]`
* **64** samples -> **3** segments `[22, 21, 21]`
* **80** samples -> **4** segments `[20, 20, 20, 20]`

No multi-segment clip ever received a segment shorter than **16** samples, and short clips regularly landed at **20 to 24** samples per segment.

## The hidden constraint in decompression

Before we change the segment split, we must check decompression. In `decompression.transform.h`, ACL locates the segment that contains `clip_key_frame0` without a binary search:

```cpp
const uint32_t approx_num_samples_per_segment = header.num_samples / num_segments;
const uint32_t approx_segment_index = clip_key_frame0 / approx_num_samples_per_segment;

const uint32_t start_segment_index = approx_segment_index > 0 ? (approx_segment_index - 1) : 0;
const uint32_t end_segment_index = start_segment_index + 4;

for (uint32_t segment_index = start_segment_index; segment_index < end_segment_index; ++segment_index)
{
    if (clip_key_frame0 < segment_start_indices[segment_index])
    {
        segment_index0 = segment_index - 1;
        ...
        break;
    }
}
```

The lookup computes the integer floor `A = floor(N / K)`, estimates `approx = floor(f / A)`, and scans only the **4** entries `[max(approx - 1, 0), max(approx - 1, 0) + 4)` (terminated by a `0xFFFFFFFFU` sentinel at `segment_start_indices[K]`).

For a balanced split with `R = N % K` segments of `A + 1` samples followed by `K - R` segments of `A` samples, how far ahead of the true segment `t` can `approx` drift? Because `A` is floored, the offset accumulates up to `R` frames by segment `t = R`:

* At the last sample of segment `t = R`, `f = (R + 1) * A + R - 1`, so `approx = t + 1 + floor((R - 1) / A)`.
* The loop finds segment `t` and stays in bounds if and only if `start_segment_index <= t + 1`, which simplifies to `approx <= t + 2`, or **`R <= 2 * A`**.

This constraint catches two naive fixes:

* A naive **nearest-count split** `K = round(N / 16)` fails at `N = 511` (`K = 32`, `A = 15`, `R = 31 > 30`). At `f = 495` it picks the wrong segment, and at `f = 510` it sets `start_segment_index = 33`, which reads past the sentinel at `segment_start_indices[32]`.
* An **unbalanced fix** that keeps `[16, 16, ..., num_last]` when `num_last >= 8` fails even earlier, at `N = 504`.

The fix is simple and `O(1)`. First compute `K = max(min_num_segments, (N + ideal / 2) / ideal)` where `min_num_segments = ((N - 1) / max_num_samples) + 1`. If `(N % K) > 2 * (N / K)`, fall back to `N / ideal` (when that stays at or above `min_num_segments`), or otherwise to `N / (N / K)` (whose remainder is strictly less than `N / K`). Every split then keeps all segments at or below `max_num_samples`, distributes samples evenly, and satisfies `R <= 2 * A` for every `N > max_num_samples` with no binary format or decompressor change.

## Measurements of fixed segment lengths (issue #404)

To measure the effect of segment balance and segment length, I compressed two full sets of raw clips at level Medium with default [ACL 2.2]({% post_url 2026-12-12-acl_v2.2.0 %}) settings (`quatf_drop_largest_variable`):

* **Data set 1**: **2,534** motion capture clips (**66.57 MB** compressed baseline, mostly long clips with small skeletons).
* **Data set 2**: **6,558** game clips (**166.10 MB** compressed baseline, many short and medium clips with larger skeletons).

First, I tested the balance fix alone at `ideal = 16`, across different merge thresholds `T` (keep `K + 1` segments when `num_last >= T`, with the `R <= 2 * A` fallback). `T = 16` changes only exact multiples of **16** (`N >= 48`), while `T = 8` is the nearest-count balanced split (`round_nearest_safe`).

| Strategy (`ideal = 16`) | Data set 1 changed | Data set 1 delta | Data set 2 changed | Data set 2 delta |
| --- | ---: | ---: | ---: | ---: |
| `T = 16` (exact multiples only) | 146 clips (5.8%) | +2,072 B (+0.003%) | 217 clips (3.3%) | -20,184 B (-0.012%) |
| `T = 12` | 630 clips | +4,096 B (+0.006%) | 1,184 clips | -142,383 B (-0.082%) |
| `T = 10` | 877 clips | -383 B (-0.001%) | 1,596 clips | -178,424 B (-0.102%) |
| `T = 8` (`round_nearest_safe`) | 1,130 clips (44.6%) | +7,875 B (+0.011%) | 2,237 clips (34.1%) | **-221,239 B (-0.127%)** |

On Data set 2, exact multiples (`T = 16`) save **0.92%** on **48**-sample clips (`[24, 24] -> [16, 16, 16]`), **0.81%** on **64**-sample clips, and **0.60%** on **80**-sample clips. However, `T = 16` touches only **3.3%** of clips and leaves a sharp cliff between **47** samples (`[24, 23]`) and **48** samples (`[16, 16, 16]`). The nearest-count split (`T = 8`) removes that cliff and captures **11x** more savings (**-221 KB** vs **-20 KB**) because common 30 fps clip durations (`45`, `60`, `75`, `90`, `105`, and `120` samples) fall in `mod 8..15`, not `mod 0`.

Next, I swept `ideal_num_samples` across **12**, **16**, and **20** with `round_nearest_safe`:

| Configuration | Data set 1 size | Data set 1 delta | Data set 1 time | Data set 2 size | Data set 2 delta | Data set 2 time |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| `ideal = 12` | 70,372,868 B | +0.810% | 76.4 s | 175,109,960 B | +0.538% | 295.3 s |
| `ideal = 16` (`round_nearest_safe`) | 69,815,574 B | +0.011% | 76.7 s | **173,951,490 B** | **-0.127%** | 323.1 s |
| `ideal = 16` (baseline) | 69,807,699 B | +0.000% | 81.0 s | 174,172,729 B | +0.000% | 315.5 s |
| `ideal = 20` | **69,779,800 B** | **-0.040%** | 86.8 s | 174,438,323 B | +0.153% | 327.0 s |

My original guess of **16** turns out to sit right near the global optimum across both sets: **12** hurts both sets sharply (**+0.54% to +0.81%**), while **20** helps Data set 1 slightly (**-0.040%**) at the cost of Data set 2 (**+0.153%**) and slower compression.

## Why clip length changes the trade-off

When I broke down the `round_nearest_safe` (`ideal = 16`) delta by clip length, the behavior was not uniform. On Data set 2, clips of **32 to 64** samples shrank by **0.90% to 0.92%**, while clips above **512** samples grew by **+0.03%**. On Data set 1, clips of **32 to 64** samples grew by **+0.38% to +0.40%**.

Why does the sign flip across clip lengths? Each extra segment adds a fixed metadata cost `M` (segment header, start index, per-track bit rates, and 6-byte segment ranges) and reduces the animated payload `A(L)`. Total bytes per sample equal `A(L) + M / L`, which forms a U-shaped curve with a minimum at some optimal length `L*`.

To verify this, I measured the average per-segment animated payload change (`dAnim/seg`), metadata cost (`dMeta/seg`), and the ratio `Ratio A/M = (16 * AvgFrmB) / Meta_per_seg` (the animated payload of a 16-sample segment divided by one segment of metadata) across clip-length buckets:

| Data set & bucket | Clips | Avg `L0 -> L1` | `dAnim/seg` | `dMeta/seg` | `Net/seg` | `AvgFrmB` | `Meta/seg` | `Ratio A/M` |
| --- | ---: | --- | ---: | ---: | ---: | ---: | ---: | ---: |
| **Set 1** `32..48` | 77 | `22.1 -> 14.7` | -148 B | +169 B | +21 B | 79 B | 148 B | 8.54 |
| **Set 1** `65..80` | 103 | `19.0 -> 15.2` | -173 B | +169 B | -3 B | 74 B | 148 B | 8.01 |
| **Set 1** `257..512` | 219 | `16.6 -> 15.8` | -165 B | +171 B | +6 B | 69 B | 148 B | 7.41 |
| **Set 2** `32..48` | 586 | `21.6 -> 14.4` | -626 B | +507 B | **-119 B** | 220 B | 487 B | 7.22 |
| **Set 2** `65..80` | 240 | `19.1 -> 15.3` | -577 B | +505 B | **-73 B** | 197 B | 485 B | 6.49 |
| **Set 2** `257..512` | 212 | `16.6 -> 15.8` | -714 B | +678 B | -36 B | 180 B | 661 B | 4.35 |
| **Set 2** `>512` | 28 | `16.3 -> 15.9` | -470 B | +512 B | +43 B | 117 B | 488 B | 3.85 |

Two clear effects appear in the table:

1. **The baseline shift `L0 -> L1` crosses the U-curve at different points.** Short clips in baseline sit far to the right (`L0 ~ 21.6`), so one extra segment drops them down to **14.4**, near `L*` for Data set 2. Long clips in baseline already sit at `L0 ~ 16.3`. On Data set 1, smooth motion capture compresses well over **18 to 20** samples (`L* ~ 19`), so a drop from **22.1** to **14.7** overshoots left of `L*` where `M / L` rises steeply.
2. **Motion density drops on long game clips.** On Data set 2, `Ratio A/M` drops from **7.22** (`32..48`) to **3.85** (`>512`) as `AvgFrmB` falls from **220 B** to **117 B**. Long clips (cinematics, idles, dialogues) often have tracks that move in only one part of the clip. Once a track moves anywhere in the clip, it is clip-animated and pays its full segment metadata in every segment, even when still in most segments. That shifts `L*` upward.

This raised a natural question: how much space does a **per-clip** choice of segment length save? I computed an oracle over just the three already-measured targets `{12, 16, 20}`:

* **Data set 1 oracle `{12, 16, 20}`**: **-236,426 B (-0.339%)** vs baseline (winners for `N > 31`: **12**: 327, **16**: 1,076, **20**: 1,065).
* **Data set 2 oracle `{12, 16, 20}`**: **-1,424,567 B (-0.818%)** vs baseline (winners for `N > 31`: **12**: 1,470, **16**: 1,685, **20**: 1,340).

On the game data set, clips split almost evenly into thirds across **12**, **16**, and **20**. No single constant can capture that gain.

## Per-clip segment length selection before quantization

Can we predict the optimal segment length for a clip before the expensive bit-rate search runs?

Right after constant-track collapse (and before `select_dropped_rotation_components` and `segment_streams`), ACL already knows two key inputs:

1. **The exact fixed metadata bytes `M` per segment**: segment header, start index, format bytes, and padded segment range bytes.
2. **Each transform's `local_shell_distance` and `precision`** in `clip_shell_metadata`, along with every raw sample of every animated track.

In uniform scalar quantization, when we reduce a track's range from `R_clip` to `R_seg`, we save `-log2(R_seg / R_clip)` bits per component per sample. If we compute the estimate directly from `local_shell_distance` and `precision`, we get the same relative bit savings across candidate segment counts and a clean **0-bit** (segment-constant) floor when `max_ext * scale <= 1.0`, which avoids `log2(0)`.

For each candidate segment length (deduplicated by its actual `num_segments` `K`):

1. Scan each animated track across the `K` segments to compute the maximum component extent `max_ext` in each segment. For `quatf_drop_largest_variable`, track the component with the largest minimum absolute value `min_abs[dropped]` in the same loop, take `max_ext` over the other **3** components, and scale the rotation error tolerance by `1 / max(min_abs[dropped], 0.1)` because rebuild error scales with `1 / |dropped|`.
2. When `max_ext * scale > 1.0`, clamp `max_ext` from below by `clip_ext / 255` (for 8-bit segment range quantization) and estimate `bits = clamp(log2(quantized_ext * scale), 3, 23)` per component, which matches ACL's minimum non-zero bit rate of **3** bits.
3. Compute `estimated_bytes = K * M + w * (estimated_bits / 8)` and pick the candidate with the smallest estimate.

I tested four variants of this estimator on both full data sets:

* **H1**: candidates `{12, 16, 20}`, weight `w = 1.0`, no 3-bit floor.
* **H2**: candidates `{8, 10, 12, 16, 20, 24, 31}`, weight `w = 1.0`, no 3-bit floor.
* **H3**: same as H2 with a 3-bit minimum bit rate and `2x` precision scale.
* **H4**: candidates `{10, 12, 16, 20, 24}`, weight `w = 1.25`, 3-bit floor, and `1 / min_abs[dropped]` rotation rebuild error scale.

| Variant | Data set 1 size | Data set 1 delta | Data set 1 time | Data set 2 size | Data set 2 delta | Data set 2 time |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| Baseline (`16` old) | 69,807,699 B | +0.000% | 81.0 s | 174,172,729 B | +0.000% | 315.5 s |
| `round_nearest_safe` (`16`) | 69,815,574 B | +0.011% | 76.7 s | 173,951,490 B | -0.127% | 323.1 s |
| **H1** `{12, 16, 20}` | 69,710,473 B | -0.139% | 86.0 s | 173,091,466 B | -0.621% | 314.3 s |
| **H2** `{8..31}` | 69,767,541 B | -0.058% | 102.4 s | **172,798,407 B** | **-0.789%** | 349.0 s |
| **H3** `{8..31}` | 69,768,323 B | -0.056% | 94.9 s | 172,815,811 B | -0.779% | 347.8 s |
| **H4** `{10, 12, 16, 20, 24}` | **69,686,222 B** | **-0.174%** | **82.7 s** | 173,006,545 B | **-0.670%** | **305.8 s** |

Three points appear in these measurements:

* **H1 captured 75.9% of the `{12, 16, 20}` oracle** on Data set 2 (**-1.08 MB** out of **-1.42 MB**) in the first prototype, with no increase in compression time.
* **With `w = 1.0`, the estimator favored longer segments.** Compared against the `{12, 16, 20}` oracle, H1 picked a larger `ideal` than optimal **4.5x** more often on Data set 2 and **11x** more often on Data set 1. Hierarchical error accumulation across bone chains and worst-frame spikes inside longer segments make real bit-rate savings grow faster than a single-bone `log2(extent)` estimate. In H2, that bias pushed **1,341** clips on Data set 1 to **24** or **31** samples, which also slowed bit-rate search by **26%** on Data set 1 and **11%** on Data set 2.
* **H4 fixed the bias and speed trade-off.** When I added `1 / min_abs[dropped]`, set `w = 1.25`, and capped the candidate set at `{10, 12, 16, 20, 24}`, Data set 1 reached its smallest size (**-0.174%**, **-121 KB**), Data set 2 saved **1.11 MB** (**-0.670%**), and Data set 2 compression ran **3.1% faster** (**305.8 s** vs **315.5 s**).

*Side note: Decompression speed did not regress either. Across all **47** clips in `acl_decompressor`, median pose decompression time was **-0.97%** (geometric mean) faster and random sample decompression stayed within **+1.00%** noise. Because every split obeys `L <= 31` and `R <= 2 * A`, current ACL v2.x decompressors read the output with zero changes.*

## Conclusion

The original guess of **16** samples per segment was close to the best single constant, and the bug in [issue #403](https://github.com/nfrechette/acl/issues/403) had pushed short clips up to **20 to 24** samples per segment. A decompression-safe nearest-count split resolves [issue #403](https://github.com/nfrechette/acl/issues/403) cleanly.

More importantly, the investigation of [issue #404](https://github.com/nfrechette/acl/issues/404) showed that no single segment length is optimal for every clip: short, dense clips prefer **10 to 12** samples per segment, while long, sparse clips prefer **20 to 24**. A lightweight pre-quantization cost estimator that picks the length per clip from `{10, 12, 16, 20, 24}` reduces compressed size on both data sets (**-0.17%** on motion capture and **-0.67%** on game animations), keeps compression speed at or above baseline, and requires no binary format change.
