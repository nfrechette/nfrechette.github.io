---
layout: post
title: "Segment range extent scaling and 9/7 packing in ACL"
tags: [animation-compression, performance]
description: "An investigation of issue #50: why scaling segment range extents by (1 - min) only captures part of the ceiling, why squaring and a 9/7 split do much better, and the decompression trade-off on ARM64."
---
In December 2017, I opened [issue #50](https://github.com/nfrechette/acl/issues/50) in the Animation Compression Library (ACL) to investigate a simple observation about [range reduction]({% post_url 2016-11-09-anim_compression_range_reduction %}): after clip normalization, every segment range lives inside `[0.0, 1.0]`, so its `extent` can never exceed `1.0 - min`. Storing `extent / (1.0 - min)` uses the full `[0.0, 1.0]` range of the 8-bit integer instead of leaving roughly half of the `(min, extent)` pairs unused. Years later, I also linked [Permutation Coding for Vertex-Blend Attribute Compression](https://momentsingraphics.de/I3D2022.html) (I3D 2022) in the issue comments as a related idea for packing constrained tuples.

I recently measured the original proposal on three sets of raw clips, explored several 16-bit alternatives, and shipped the best one in ACL 2.3 (`v02_03_99_0`).

*TL;DR: Scaling `extent` by `1.0 - min` saves **0.145% to 0.246%** at Medium, which is only **11% to 14%** of the total segment range ceiling (**-1.285% to -1.907%**). Half of the ceiling comes from `min` rounding down, not `extent` rounding up, and linear spacing wastes bits on large extents. A 16-bit **9/7** split -- **9** bits for `min` and **7** bits for the squared extent scaled by `1.0 - min` -- saves **0.220% to 0.584%** (**1.03 MB** on the game data set) with the same 2 bytes per component. After fixing Clang inlining and vectorizing the single-rotation unpack path, decompression on ARM64 NEON costs about **+0.006 us** (`+1.85%` median, `+0.48%` sum) per full pose and **+0.036 us** (`+3.47%` median, `+2.92%` sum) per single-bone loop.*

## The original issue (issue #50)

In ACL, variable-rate transform sub-tracks go through two layers of [range reduction]({% post_url 2016-11-09-anim_compression_range_reduction %}) when a clip has multiple segments:

1. **Clip range reduction** stores `min` and `extent` as `float32` values for the entire clip, mapping every sample into `[0.0, 1.0]`.
2. **Segment range reduction** stores `min` and `extent` as `uint8_t` values per segment and per component, mapping each segment's samples into `[0.0, 1.0]`.

To guarantee that the quantized segment range always contains every raw sample, ACL rounds `min` **down** and `extent` **up**:

```cpp
// Legacy 8/8 linear format
M = floor(min * 255.0F) / 255.0F;
E = ceil((max - M) * 255.0F) / 255.0F;
value = sample * E + M;
```

Because `0 <= M <= M + E <= 1`, roughly half of the `256 x 256` `(min, extent)` states cannot occur. If `min = 0.6`, the extent is at most `0.4`, so issue #50 proposed decoding:

```cpp
E = (1.0F - M) * extent_scaled;
value = sample * E + M;
```

Issue #50 also noted that rotation clip ranges have known bounds (`[-1.0, 1.0]`). Today, ACL stores rotation clip ranges as `float32`, so scaling their extent adds no meaningful precision unless clip ranges are quantized to fewer bits in the future. That part of the issue does not apply to the current format.

## Where the wasted bits actually come from

Before changing any encoding, I measured the `(min, max)` distribution of every non-constant animated segment component across three sets of raw clips at compression level Medium:

* **Data set 1**: **2,534** motion capture clips (**51,960** segments in 2,468 multi-segment clips).
* **Data set 2**: **6,558** game clips (**56,102** segments in 4,495 multi-segment clips).
* **Data set 3**: **5** cinematic clips (**493** segments).

The numbers exposed three things immediately:

1. **Positions are symmetric around `0.5`.**
   On Data set 1 rotations, `max < 0.5` is **34.4%**, spans `0.5` is **31.6%**, and `min > 0.5` is **34.0%**. On Data set 2 rotations, it is **34.1%**, **32.7%**, and **33.2%**. Scaling by `1.0 - M` helps the top third a lot, the middle third a little, and the bottom third almost not at all.
2. **Tiny extents are common on game animations.**
   Components with `true_ext < 0.001` make up **12.1%** of rotations and **17.4%** of translations on Data set 2 (versus **0.2%** and **0.5%** on Data set 1).
3. **`min` rounding down wastes more bits than `extent` rounding up.**
   Measured as `log2(padded_extent / true_extent)`:
   * Data set 1 rotation: `min` rounding is **56.6%**, `extent` rounding is **43.4%**.
   * Data set 2 rotation: `min` rounding is **68.8%**, `extent` rounding is **31.2%**.
   * Data set 3 rotation: `min` rounding is **66.4%**, `extent` rounding is **33.6%**.

That third point is fundamental. If a segment has a tiny true extent of `0.0005` and `min` rounds down by `0.5 / 255 = 0.00196`, the range bloats by **4.9x** (**2.3 extra bits per sample**) even if `extent` were stored with infinite `float32` precision.

## Why squaring helps

Sample quantization error depends on the **relative** bloat of the segment range:

`extra_bits = log2(E_padded / E_true)`

A fixed absolute step (`1 / 255 = 0.00392`) hits small extents much harder than large ones:

* Adding `0.004` to an extent of `0.5` increases the range by **0.8%** (**0.011** extra bits).
* Adding `0.004` to an extent of `0.001` increases the range by **400%** (**2.32** extra bits).

Linear `uint8_t` spends half of its 256 levels on `[0.5, 1.0]` where the rounding loss is already below **0.011** bits, and leaves only **3** levels below `0.01`.

If we square the normalized extent value (`E = (e / max_e)^2`), the step size shrinks with `sqrt(E)`:

* Near `E = 0.001`, the 8-bit step drops from `0.00392` to `~0.00025` (**16x** finer).
* At `E = 0.25`, the step matches linear (`0.00392`).
* At `E = 1.0`, the step doubles to `0.00784`, which costs at most `log2(1 + 0.00784) = 0.011` bits.

Squaring trades **0.01** bits near `1.0` for large relative gains near `0.0`, and it works whether `min` is near `0.0`, `0.5`, or `1.0`. Combined with `(1.0 - M)` scaling, it helps both small extents everywhere and larger extents near `1.0`.

## Approaches we tested

I built a scratch test harness to sweep end-to-end compressed sizes across all three data sets, keeping each `(min, extent)` pair at **16 bits** (2 bytes per component):

* **8/8 linear** (baseline) and **8/8 scaled linear** (issue #50).
* **8/8 squared** and **8/8 scaled + squared**.
* **Asymmetric bit splits** (`9/7`, `10/6`, `11/5`, `12/4`) that move bits from `extent` to `min` to attack the `min` rounding half of the error.
* **Extent curves** inside each split: linear, squared, cubed, constant-ratio log LUT, and mini-floats (`E3M4`, `E4M3`, `E3M3`, `E4M2`, `E4M1`).
* **Theoretical ceilings**: exact `float32` extent with quantized `min` for each bit split (`ideal_e`), and exact `float32` for both `min` and `extent` (`f32/f32`).

I also checked a uniform triangular packing of `(min, max)` with `N = 361` (`361 * 362 / 2 = 65,341` states in 16 bits, inspired by the I3D 2022 paper). In the unweighted extra-bits analyzer, it scored close to issue #50 (`+0.0275` to `+0.0901` bits saved per rotation component, versus `+0.0234` to `+0.0575` for issue #50 and `+0.3087` for `8/8` squared on Data set 2) while requiring an integer square root at decode time, so I did not pursue it further.

| Configuration | Data set 1 (2,534 clips) | Data set 2 (6,558 clips) | Data set 3 (5 clips) |
| --- | ---: | ---: | ---: |
| `8/8 lin` (baseline) | 69,673,207 B (`0.000%`) | 176,199,857 B (`0.000%`) | 8,117,054 B (`0.000%`) |
| `8/8 scl_lin` (issue #50) | 69,572,265 B (`-0.145%`) | 175,766,657 B (`-0.246%`) | 8,101,823 B (`-0.188%`) |
| `8/8 sq` | 69,589,550 B (`-0.120%`) | 175,694,725 B (`-0.287%`) | 8,104,085 B (`-0.160%`) |
| `8/8 scl_sq` | 69,519,708 B (`-0.220%`) | 175,458,916 B (`-0.421%`) | 8,099,417 B (`-0.217%`) |
| `9/7 scl_lin` | 69,557,683 B (`-0.166%`) | 175,829,408 B (`-0.210%`) | 8,103,651 B (`-0.165%`) |
| **`9/7 scl_sq`** | **69,483,451 B (`-0.272%`)** | **175,171,757 B (`-0.583%`)** | **8,099,182 B (`-0.220%`)** |
| `9/7 scl_E3M4` | 69,516,241 B (`-0.225%`) | 175,217,586 B (`-0.557%`) | 8,104,544 B (`-0.154%`) |
| `10/6 scl_sq` | 69,542,863 B (`-0.187%`) | 175,297,036 B (`-0.512%`) | 8,108,949 B (`-0.100%`) |
| `10/6 scl_cube` | 69,571,551 B (`-0.146%`) | 175,311,730 B (`-0.504%`) | 8,114,828 B (`-0.027%`) |
| `10/6 scl_E3M3` | 69,617,171 B (`-0.080%`) | 175,373,920 B (`-0.469%`) | 8,121,593 B (`+0.056%`) |
| `11/5 scl_cube` | 69,818,333 B (`+0.208%`) | -- | 8,149,217 B (`+0.396%`) |
| `12/4 scl_log12` | 71,472,607 B (`+2.583%`) | -- | 8,395,555 B (`+3.431%`) |
| `8/8 ideal_e` (ceil) | 69,227,105 B (`-0.640%`) | 174,547,553 B (`-0.938%`) | 8,060,628 B (`-0.695%`) |
| `9/7 ideal_e` (ceil) | 69,103,742 B (`-0.817%`) | 174,023,523 B (`-1.235%`) | 8,046,222 B (`-0.873%`) |
| `10/6 ideal_e` (ceil) | 69,007,394 B (`-0.956%`) | 173,691,805 B (`-1.423%`) | 8,036,948 B (`-0.987%`) |
| `f32/f32 ideal_both` (ceil) | 68,777,823 B (`-1.285%`) | 172,840,140 B (`-1.907%`) | 8,004,093 B (`-1.392%`) |

Note that the `ideal_e` and `f32/f32` rows measure bit-rate savings only, without charging extra bytes for larger headers.

Three clear patterns stand out:

1. **Issue #50 alone captures only a small slice.**
   `8/8 scl_lin` saves **-0.145% to -0.246%**, which is **23% to 27%** of the `8/8` extent-only ceiling and **11% to 14%** of the total `f32/f32` ceiling.
2. **Pure log and minifloat curves hurt wide extents.**
   A constant multiplicative step penalizes the wide-extent, high-bit-rate segments that dominate file size. That is why `9/7 scl_sq` beats `9/7 scl_E3M4` on all three sets, and why `10/6`, `11/5`, and `12/4` regress quickly.
3. **`9/7 scl_sq` is the sweet spot.**
   It wins on all three data sets: **-0.272%** (**-189.8 KB**) on Data set 1, **-0.583%** (**-1.03 MB**) on Data set 2, and **-0.220%** (**-17.9 KB**) on Data set 3. Going one bit further to `10/6 scl_sq` loses more on wide extents than the 10-bit `min` gains on narrow extents.

## Implementation details

The `9/7 scl_sq` format ships under `compressed_tracks_version16::v02_03_99_0` (already bumped on the ACL 2.3 branch), while older versions (`< v02_03_99_0`) keep decoding with the legacy `8/8` linear path. Because the version check uses `get_version<decompression_settings_type>(...)`, the dead branch folds away completely when compiling for a single version.

Each component stays **16 bits** packed as `uint16_t((min_u9 << 7) | extent_u7)`:

* `min_u9` in `[0, 511]` decodes as `M = float(min_u9) * (1.0F / 511.0F)`.
* `extent_u7` in `[0, 127]` decodes as:

```cpp
E = float((511U - min_u9) * (extent_u7 * extent_u7)) * (1.0F / (511.0F * 127.0F * 127.0F));
```

That integer form has two nice properties:

1. **Exact float conversion across ISAs.** The product `(511 - min_u9) * (extent_u7 * extent_u7)` is at most **8,241,919** (`< 2^23`), so converting it to `float` is exact and completely immune to FMA contraction differences.
2. **No lookup table, no branches, and no per-sample overhead.** Remapping each sample stays a single multiply-add (`sample * E + M`).

One subtle float32 edge case turned up during exhaustive verification: at `extent_u7 == 127`, three values of `min_u9` (`468`, `484`, and `500`) produce `M + E = 0.99999994F`, one ULP below `1.0F`. When `quantize_segment_range_scalar_9_7` hits that case with `M + E < range_max`, it lowers `min_u9` by `1` (`467`, `483`, `499`), which makes `M + E == 1.0F` with zero decompression cost. All **65,409** valid `(min_u9, extent_u7)` pairs (including `min_u9 = 511, extent_u7 = 0`) round-trip bit-exactly.

The segment range memory layout keeps the exact same byte sizes and stays compatible with constant bit rate samples:

* **Rotations (SoA, 24 bytes per 4-bone group):** `x_lo[4], y_lo[4], z_lo[4], x_hi[4], y_hi[4], z_hi[4]`. Each bone owns one byte per 4-byte lane, so mixed constant and variable bones in the same group never collide.
* **Translations and non-uniform scales (AoS, 6 bytes per bone):** three little-endian `uint16_t` values.
* **Uniform scales (2 bytes per bone):** one little-endian `uint16_t` value.

All unpack paths have SSE2, NEON (ARM64 and ARMv7), WASM128, and scalar implementations, verified to match the scalar reference bit-for-bit.

## Final compression results and errors

Running the final implementation (real compression and decompression error verification) at Medium produced:

| Data set | Baseline (`8/8 lin`) | `9/7 scl_sq` | Delta | `mean_err` | `> 0.0105` | `> 0.02` |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| **Data set 1** (2,534 clips) | 69,673,207 B | 69,483,387 B | -189,820 B (`-0.272%`) | `0.009962 -> 0.009962` | `0 -> 0` | `0 -> 0` |
| **Data set 2** (6,558 clips) | 176,199,857 B | 175,170,932 B | -1,028,925 B (`-0.584%`) | `0.010112 -> 0.010115` | `756 -> 754` | `10 -> 12` |
| **Data set 3** (5 clips) | 8,117,054 B | 8,099,186 B | -17,868 B (`-0.220%`) | `0.010026 -> 0.010025` | `0 -> 0` | `0 -> 0` |

On Data set 2, clips above `0.01` dropped by **48** (`2,470 -> 2,422`), clips above `0.0105` dropped by **2** (`756 -> 754`), and the two clips that crossed `0.02` were already right below it (`0.019081 -> 0.020321` and `0.019869 -> 0.021521`). The single clip above `0.1` is the same known large-scale outlier clip (`0.337259 -> 0.380894`).

I also tested updating the segment length heuristic in `segment.transform.h`, which estimates the minimum quantized extent as `max_clip_ext / 255.0F`. Lowering that floor to `511.0F` or `1022.0F` slightly increased compressed size (**+0.002%** and **+0.003%** on Data set 1, **+0.012%** and **+0.018%** on Data set 2), so I left it at `255.0F`.

## Decompression performance on ARM64 NEON

I benchmarked baseline `8/8 lin` against `9/7 scl_sq` with `acl_decompressor` on the **47** clips in `decomp_data_v8` (3 rounds round-robin, `min` of 3 round medians, AppleClang ARM64 NEON, `-mllvm -align-all-functions=6`, `version_supported() = latest`).

The first benchmark immediately caught a nasty surprise:

* `Cold Pose Fwd`: median **+1.62%**, sum **+0.97%**.
* `Cold Bone Fwd`: median **+24.12%**, sum **+13.78%** (up to **+31.85%** on a single clip).

Inspecting the ARM64 disassembly showed why:

1. `unpack_segment_range_single_rotation_9_7` was calling the scalar unpack helper three times (52 instructions with 6 scalar `ucvtf`, 6 scalar `fmul`, and 6 scalar `mul`). I refactored it to share a SIMD helper (`unpack_segment_range_packed_u16x4_9_7`) with `unpack_segment_range_vector3_9_7_unsafe`.
2. Even after vectorizing it, `Cold Bone Fwd` stayed at **+24.42%** because Clang stopped inlining `unpack_single_animated_quat` into `unpack_rotation_within_group`, adding **2** out-of-line `bl` calls per bone.
3. After marking `unpack_single_animated_quat` `RTM_FORCE_INLINE`, Clang de-inlined `unpack_rotation_within_group` out of `decompress_track_v0` (dropping `Cold Bone Fwd` to **+3.99%** median).
4. After marking `unpack_rotation_within_group`, `unpack_segment_range_single_rotation_9_7`, and `unpack_segment_range_packed_u16x4_9_7` `RTM_FORCE_INLINE`, `decompress_track_v0` finally matched baseline's exact `bl` call list (**1,139** instructions vs **1,123** baseline, **+16** total).

Final benchmark numbers (Google Benchmark reports nanoseconds, converted to microseconds):

| Benchmark | Base median | New median | Median delta | Mean delta | Median `%` | Sum `%` |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| `Cold Pose Fwd` (47 clips) | `0.270 us` | `0.276 us` | **+0.006 us** (`+6.0 ns`) | **+0.0024 us** (`+2.4 ns`) | `+1.85%` | `+0.48%` |
| `Cold Bone Fwd` (47 clips) | `0.970 us` | `1.003 us` | **+0.036 us** (`+36.4 ns`) | **+0.0672 us** (`+67.2 ns`) | `+3.47%` | `+2.92%` |

In `decompress_tracks_v0`, both builds make the exact same 4 `bl` calls, and `9/7 scl_sq` adds **+64** instructions across all inlined AoS `vector3` unpack sites (replacing `zip`/`ushl` widening with `ushr`, `and`, `mvni`/`eor`, `mul.4h`, and `umull.4s`). That extra pair of serial integer multiplies (`e * e` followed by `rem * e^2`) before `ucvtf` accounts for the remaining **+2 to +6 ns** per pose and **+36 ns** per full-clip bone loop.

## Verification

* Native ARM64 NEON, x86_64 SSE2, and WASM128 (`emscripten/emsdk:6.0.11`, `-msimd128 -Wall -Wextra -Werror`, run on host `node`) unit tests for `segment_range_packing.h` passed all **1,008** assertions in 4 test cases.
* All **193** ACL unit tests (including `acl_validate_includes`) and all **22** regression configurations (**64** clips each) passed.
