---
layout: post
title: "Revisiting the ACL error metric"
tags: [animation-compression, math]
description: "Why fixed virtual vertices miss worst-case error around a joint, and how ACL 2.2 computes the exact maximum error on a sphere in float64."
image: /public/acl/error_metric_rotation_translation.png
twitter:
  card: summary_large_image
---
I first wrote about how to [measure animation compression error]({% post_url 2016-11-01-anim_compression_accuracy %}) in late 2016. A year later, I [released the Animation Compression Library (ACL)]({% post_url 2017-06-25-introducing_acl %}), and it used that metric for almost 10 years. While I investigated strange compression behavior, I found that the old metric was not conservative enough in several cases. This led me to revisit what I had taken for granted and derive an exact analytical metric for [ACL 2.2]({% post_url 2026-12-12-acl_v2.2.0 %}).

*TL;DR: Fixed sample points on a sphere miss the worst-case error when the rotation axis shifts, and they can report a different error even under an error-free parent. In ACL 2.2, `precise_transform_metric` finds the exact maximum displacement on the sphere directly in `float64` without a delta transform, cuts maximum error by up to **5.0x** on clips without scale, and reaches **100.00%** of samples below **0.01 cm**.*

## Recap of the old error metric

An animation compression error metric estimates visual fidelity. Unlike an image or a video, a skeletal animation drives a hierarchy of joints that deform a mesh around them.

Over the years, game engines have used three main approaches:

* **Local curve error**: Unity and many older engines ignore the mesh and measure the error on the animated curves directly. This gives poor compression ratios and is hard to tune, because curves live in local space while the mesh lives in object space.
* **One virtual vertex**: Unreal Engine simulates mesh skinning on a single virtual vertex at `(x, x, x)` from each joint, where `x` is a fixed distance. This is a large step forward because it supports both local and object space. However, if that vertex happens to be colinear with the rotation axis of a joint, it does not move under rotation and hides the error.
* **Three axis-aligned vertices**: In my 2016 post, I used three virtual vertices on a rigid shell around each joint: `(x, 0, 0)`, `(0, x, 0)`, and `(0, 0, x)`. Without scale, two perpendicular vertices are enough because no single rotation axis can be colinear with both. With scale, all three are necessary.

That third option worked well for a long time. ACL showed that it lets a compressor push compression ratios much further while it keeps high visual fidelity.

## The problem with fixed sample points

When I designed the three-point metric, I asked: how do we make sure that rotation error is always visible? That is the wrong question. The right question is: where on the sphere around a joint is the error largest?

Not every point on the sphere moves by the same amount under a rotation. A point on the rotation axis does not move at all. A point close to the rotation axis moves much less than a point on the plane perpendicular to that axis.

This gap causes counter-intuitive behavior. Suppose joint B has a small rotation error between its raw rotation and its lossy rotation. Now combine joint B with a parent joint A that is not the identity rotation, has no scale, and has **0** error. Because A is a rigid transform with no error, the true worst-case error on the sphere around B in object space must equal its local-space error. With fixed axis-aligned points, it does not.

The reason is the rotation axis: the parent rotation A changes the orientation of the delta rotation axis of B. When that axis rotates, the three fixed sample points sit at different angles to it and measure a different displacement.

![Side-by-side comparison of fixed shell points in local space versus object space under an error-free parent rotation that tilts the delta rotation axis and causes fixed points to under-report the true error](/public/acl/error_metric_fixed_points_miss.png){: width="1280" height="700"}

*Left: in local space, the delta rotation axis `u` points along Z, so the fixed shell points X and Y sit on the rotation plane and measure **100%** of the true error. Right: an error-free parent rotation A tilts `u` toward +X, so fixed point X moves by only **42%** of the true worst-case displacement.*

This single flaw explains several strange results that I saw for years:

* The measured error of a joint changes when we include an error-free parent.
* More bits on a rotation track can *increase* the measured error, if the new quantized rotation tilts the delta axis closer to perpendicular to one of the fixed points.
* Errors above the target threshold slip past the metric whenever the worst-case point sits between the fixed sample points.

## Deriving the exact error metric

To measure the true error, we need the largest displacement over *every* point `p` on the sphere of radius `r` around a joint.

<!-- TODO: link to the WebGL rotation error playground -->

Let us define our notation:

* Raw rotation `R0` and lossy rotation `R1`, both unit quaternions. We write the conjugate (inverse) of `R0` as `R0^-1`.
* Raw translation `t0` and lossy translation `t1`.
* A point `p` on the sphere of radius `r` (`|p| = r`).
* The displacement error `e(p)` between the raw and lossy positions of `p`.

### Rotation only

For a rotation alone, we transform `p` with each quaternion and take the distance between the two points:

```
p0 = R0 * p
p1 = R1 * p
e(p) = |p1 - p0| = |R1 * p - R0 * p|
```

Now substitute `q = R0 * p`. Because `R0` is a rigid rotation, `q` covers the exact same sphere of radius `r`, and `p = R0^-1 * q`:

```
e(q) = |(R1 * R0^-1) * q - q|
```

Let `delta_r = R1 * R0^-1` be the delta rotation from raw to lossy, with angle `a` around unit axis `u`. Any point on `u` does not move at all. Points perpendicular to `u` -- on the delta rotation plane -- move the farthest. Each point on that circle of radius `r` travels along a chord of length:

```
chord = 2 * r * sin(a / 2)
```

Every point on the circle where the delta rotation plane intersects the sphere sees that exact same maximum error. We do not even need to pick a point or apply a rotation to compute it. Because `delta_r` is a unit quaternion, its `w` component equals `cos(a / 2)`, and we can obtain it directly from the dot product of `R0` and `R1`:

```
cos(a / 2) = |dot(R0, R1)|
sin(a / 2) = sqrt(1 - cos(a / 2)^2)
max_error  = 2 * r * sin(a / 2)
```

*Side note: Why does the quaternion dot product equal `cos(a / 2)`? When we multiply `R1` by `R0^-1` to form the delta rotation, the conjugate negates the imaginary components `x`, `y`, and `z`. Those sign flips cancel the minus signs of quaternion multiplication in the `w` term, so `(R1 * R0^-1).w = R1.w * R0.w + R1.x * R0.x + R1.y * R0.y + R1.z * R0.z = dot(R0, R1)`.*

### Rotation and translation

When a transform has only translation, every point on the sphere moves by the same vector `delta_t = t1 - t0`, so every point sees error `|delta_t|`. When we combine rotation and translation, we apply the same substitution `q = R0 * p`:

```
p0 = R0 * p + t0
p1 = R1 * p + t1
e(q) = |(R1 * R0^-1) * q - q + (t1 - t0)|
     = |rot_move(q) + delta_t|
```

The rotation displacement `rot_move(q) = delta_r * q - q` always lies in the delta rotation plane (perpendicular to the axis `u`). As `q` moves around the circle of radius `r` in that plane, `rot_move(q)` traces a circle of radius `2 * r * sin(a / 2)` in the same plane. It can point in any direction in that plane.

Now split `delta_t` into two orthogonal parts relative to the unit axis `u`:

* `t_axis`: the part parallel to `u`, with length `|dot(delta_t, u)|`.
* `t_plane`: the part in the delta rotation plane, with length `sqrt(|delta_t|^2 - t_axis^2)`.

Because `rot_move(q)` is perpendicular to `t_axis` and can align directly with `t_plane`, the maximum error occurs at the point where `rot_move(q)` points in the exact same direction as `t_plane`. By the Pythagorean theorem:

```
error^2 = t_axis^2 + (|t_plane| + 2 * r * sin(a / 2))^2
```

![Two-panel geometric derivation: on the left, a view along axis u in the delta rotation plane shows that a chord colinear with t_plane maximizes in-plane displacement while an opposite or perpendicular chord is shorter; on the right, t_axis adds at 90 degrees to form a right triangle](/public/acl/error_metric_rotation_translation.png){: width="1280" height="740"}

*Left: in the delta rotation plane perpendicular to `u`, every point moves along a chord of length `2 * r * sin(a / 2)`. The point whose chord is colinear with `t_plane` adds directly to it (`MAX`), while the opposite point cancels it (`MIN`) and a point at 90 degrees gives a shorter diagonal. Right: `t_axis` is perpendicular to the plane and forms a right triangle with the maximum in-plane displacement.*

Notice what we do *not* need here: we do not need to construct a full delta transform or rotate `delta_t` into the local frame of `R0`. The length of `delta_t` and its projection onto `u` are invariant to the coordinate frame, so we compute everything directly in object space. In ACL 2.2, this change made compression **15%** faster on a large set of clips without scale, with identical error values.

We also check for the zero-angle case first. When `|dot(R0, R1)|` is near `1.0`, there is no rotation delta and the axis `u` is undefined. In that case, the squared error is simply `|delta_t|^2`.

### Uniform scale and non-uniform scale

With a uniform scale (`VQS`), a sphere remains a sphere. Let `s0` be the raw scale and `s1` be the lossy scale. The displacement of a point `p` on the sphere of radius `r` is:

```
e(p) = |s1 * R1 * p - s0 * R0 * p + (t1 - t0)|
     = |s0 * (R1 - R0) * p + (t1 - t0) + (s1 - s0) * R1 * p|
```

By the triangle inequality, `e(p)` is at most the rigid error on a sphere of radius `|s0| * r`, plus `|s1 - s0| * r`. If we rewrite the same expression around `s1` instead of `s0`, we get a second upper bound with radius `|s1| * r`:

```
e(p) <= min(rigid_error(|s0| * r), rigid_error(|s1| * r)) + |s1 - s0| * r
```

When `s0 == s1`, the scale difference is **0** and the result is exact. When the two scales differ, the bound is conservative and sits above the exact error by at most `|s1 - s0| * r`. Because the three rigid terms (`t_axis^2`, `|t_plane|`, and `2 * sin(a / 2)`) do not depend on the radius `r`, ACL computes them once and evaluates both radii at almost no extra cost.

Non-uniform 3D scale and shear (`VQV`, [VQM]({% post_url 2026-11-28-transforms_vqm %}), and `matrix3x4f`) behave differently. A non-uniform scale deforms the sphere into an ellipsoid, and the exact maximum distance between two arbitrarily rotated and translated ellipsoids has no simple closed-form solution. For transform types with 3D scale or shear, ACL 2.2 keeps the three-point shell approximation (`shell_transform_metric`).

## Precision with float64 and practical implications

In `float32`, the formula above loses precision when the rotation delta angle `a` is very small. When `a` approaches `0`, `|dot(R0, R1)|` sits very close to `1.0`. In `1.0 - dot * dot`, catastrophic cancellation erases most of the significant bits, which creates noisy or zero error estimates.

To avoid this instability, `precise_transform_metric` converts the raw and lossy rotations and translations to `float64` (`rtm::quatd` and `rtm::vector4d`) and normalizes both quaternions before it computes the error terms. Because [Realtime Math (RTM)]({% post_url 2019-01-19-introducing_realtime_math %}) provides `float32` and `float64` with full feature parity, this change took only a few lines of code.

![Log-log plot comparing measured chord error 2 * r * sqrt(1 - dot^2) at r = 3 cm in float64 versus float32 as the delta rotation angle decreases from 0.1 rad to 0.00001 rad, showing float32 staircase noise and collapse to 0 cm below 0.0005 rad](/public/acl/error_metric_float32_vs_float64.png){: width="1280" height="640"}

*Measured chord error `2 * r * sqrt(1 - dot^2)` at `r = 3 cm` as the delta rotation angle `a` decreases. In `float64` (green), the error stays smooth and exact. In `float32` (red), catastrophic cancellation creates staircase noise near `0.001 rad` and drops abruptly to **0 cm** below `~0.0005 rad`.*

To guard against division by zero when we normalize the axis of `delta_r`, ACL checks `|dot(R0, R1)| < 0.99999999999999822` (`0x3feffffffffffff0` in IEEE 754 `float64`). Above that threshold, ACL treats the rotation delta as zero and returns `|delta_t|^2`.

Even in `float64`, one subtle behavior remains: once the error on a track drops to a very small value near its minimum, a higher bit rate can still produce a slightly larger error because of floating-point rounding and quantization grid alignment. Thus we still cannot use binary search over bit rates, because more bits does not strictly guarantee a lower or equal error.

## Runtime transform types and metrics in ACL 2.2

In [ACL 2.2]({% post_url 2026-12-12-acl_v2.2.0 %}), I replaced the legacy `itransform_error_metric` interface with two separate concepts:

* A **transform adapter** (`itransform_adapter`), which defines how your runtime composes local transforms into object space (`vqf`, `vqsf`, `vqvf`, `vqmf`, `matrix3x4f`, or a custom type).
* A **transform metric** (`itransform_metric`), which measures the error between two transforms (`precise_transform_metric` or `shell_transform_metric`).

By default, ACL selects `precise_transform_metric` for `vqf` and `vqsf` transforms, and `shell_transform_metric` for transforms with 3D scale or shear. Even in a clip that contains 3D scale, ACL selects `vqf` with `precise_transform_metric` on every segment that has no scale.

## Results

In [ACL 2.2]({% post_url 2026-12-12-acl_v2.2.0 %}), `precise_transform_metric` is the default on segments without scale. Measured at the default **0.01 cm** error threshold and **3 cm** shell distance:

* On **2,534** motion capture clips (**1,429 MB** raw, no scale), maximum error dropped **5.0x** (from **0.0495 cm** to **0.0100 cm**) and samples below **0.01 cm** rose from **99.96%** to **100.00%**. Compressed size grew by **1.4%** because the exact metric caught errors that the old fixed-point approximation missed and gave those tracks the bits they needed.
* On the [Matinee fight scene]({% post_url 2017-10-05-acl_in_ue4 %}) (**5** clips, **62 MB** raw), maximum error dropped **2.4x** (from **0.0235 cm** to **0.0100 cm**) and samples below **0.01 cm** rose from **99.94%** to **100.00%**.
* Because ACL computes the rigid error terms directly in object space without a delta transform, compression is **15%** faster on clips without scale, with no change to the measured error.

Special thanks to Enki and the people from the bivector community for their help and guidance.
