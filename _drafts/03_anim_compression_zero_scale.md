---
layout: post
title: "Zero scale in animation compression"
tags: [animation-compression]
description: "A zero scale on a parent joint hides child errors at keyframes and breaks interpolation and cross-blends. ACL fixes this with a per-axis scale floor."
image: /public/acl/zero_scale_interpolation_error_poster.jpg
twitter:
  card: summary_large_image
---
The [Animation Compression Library (ACL)](https://github.com/nfrechette/acl) measures compression error in object space at each keyframe of a clip. This method works well until a joint has a scale of zero, or a scale very close to zero. When a parent joint has a zero scale, the object-space error of every child joint becomes zero at that keyframe. The compressor then discards the child tracks or quantizes them with too few bits. The error stays zero at the keyframes, but large errors appear between keyframes and during cross-blends.

## Zero scale in the wild

Zero scale occurs often in video games. A character skeleton frequently holds sub-hierarchies for body parts or accessories that equipment can cover. For example, a character wears gloves that cover the hands underneath, or equips a helmet that covers the face and hair. So that the original mesh does not poke through the equipment, the animator hides those joints and sets the scale of their parent joint to `[0, 0, 0]`. Many animation tools and math routines dislike singular matrices (a matrix with a zero determinant is not invertible). Animators thus also use a very small non-zero scale, such as **[0.0001, 0.0001, 0.0001]**, to hide the joints.

While the covered joints stay hidden, their child joints (such as fingers or hair locks) can sit at a rest pose or at the origin. They can also keep moving underneath. On the keyframe where the character removes the helmet or gloves, the parent scale changes from **0** (or **0.0001**) to **1**. At that keyframe, the child joints sit at their active pose -- for example, **100 cm** from the parent. The reverse also occurs: the hair starts visible at scale **1**, and collapses to scale **0** when the character equips the helmet.

In other clips, such as an idle or a walk cycle where the character wears a helmet, the hidden joints stay at scale **0** on every keyframe. The skeleton still carries those child joints, and another clip in the same state machine uses them at scale **1**.

<video width="1280" height="720" autoplay loop muted playsinline poster="/public/acl/zero_scale_helmet_hide_poster.jpg" aria-label="A 2D motorcycle racer puts on her racing helmet and scales her hair and face parent joint to 0 so they do not poke through">
  <source src="/public/acl/zero_scale_helmet_hide.mp4" type="video/mp4">
  <a href="/public/acl/zero_scale_helmet_hide.mp4">A 2D motorcycle racer puts on her racing helmet and scales her hair and face parent joint to 0 so they do not poke through</a>
</video>

*When the motorcycle rider puts on her racing helmet, the hair and face parent joint scales from **1** to **0** so the hair and face do not poke through. When she removes the helmet, the scale returns to **1**. While the parent scale is **0**, it hides any error on its child joints at keyframes.*

Animators also use the root joint scale to hide or show an entire mesh. For example, a character or object can start hidden at root scale **0** before it appears in a cutscene or an intro animation. On the frame where the mesh appears, the root scale changes to **1**, or it drops back to **0** when the mesh disappears. Because the root joint sits at the top of the skeleton, a zero root scale hides errors on every joint in the hierarchy.

<video width="1280" height="720" autoplay loop muted playsinline poster="/public/acl/zero_scale_root_hide_poster.jpg" aria-label="A 2D fox emerges from a point at root scale 0, unfurls in mid-air as the root scales to 1, and lands on its paws">
  <source src="/public/acl/zero_scale_root_hide.mp4" type="video/mp4">
  <a href="/public/acl/zero_scale_root_hide.mp4">A 2D fox emerges from a point at root scale 0, unfurls in mid-air as the root scales to 1, and lands on its paws</a>
</video>

*The fox emerges from a single point at root scale **0**, unfurls in mid-air as the root scales to **1**, and lands on its paws. It later curls back up as the root returns to **0**. Because the root sits at the top of the hierarchy, scale **0** collapses every joint to the origin.*

## Why naive error measurement fails during interpolation

To measure compression accuracy, ACL [simulates mesh skinning]({% post_url 2016-11-01-anim_compression_accuracy %}). It places a rigid shell around each joint and transforms that shell from local space to object space at each integer sample `i`. The error at sample `i` is the 3D distance between the raw shell and the lossy shell in object space.

Consider a child joint with local translation `t_child` under a parent joint with scale `S_parent` and rotation `R_parent`. In object space, the parent scale multiplies the local translation of the child:

```
t_object = t_child * S_parent * R_parent + t_parent
```

When `S_parent = 0` at sample `i`, `t_child * S_parent` equals `[0, 0, 0]` for any value of `t_child`. Any error `D` on the child translation vanishes from the object-space error at sample `i`.

Take a concrete example. Suppose the parent scale is **0** on frames `0` through `9`, and **1** on frames `10` through `20`. The child local translation is `[0, 0, 0]` while hidden (frames `0` through `9`), and `[100, 0, 0]` while visible (frames `10` through `20`). Now suppose the compressor replaces the child translation track with the single constant `[100, 0, 0]`:

* On frames `0` through `9`, the raw child is at `0` and the lossy child is at `100`. The local error is `D = 100 cm`, and `S_parent * D` is **0 cm**.
* On frames `10` through `20`, the raw child and the lossy child are both `[100, 0, 0]`: the object-space error is **0 cm**.

Every integer keyframe reports **0 cm** of error. To a compressor that checks only integer keyframes, the constant track looks completely lossless!

![Three aligned tracks across frames 0 to 20 showing parent scale 0 on frames 0 to 9 and 1 on frames 10 to 20, a 100 cm local child error masked by scale 0, and 0 cm object-space error at every integer keyframe with an unchecked 25 cm peak between frames 9 and 10](/public/acl/zero_scale_naive_keyframes.png){: width="1280" height="680"}

*Across all 21 integer keyframes, naive object-space error measurement reports **0 cm**. On frames `0` through `9`, `S_parent = 0` erases the **100 cm** local error. On frames `10` through `20`, the raw and lossy tracks both equal **100 cm**. The **25 cm** peak sits strictly between frames `9` and `10`.*

This single flaw affects every stage of ACL that relies on object-space error:

* **Pre-process and [constant sub-track detection]({% post_url 2016-11-03-anim_compression_constant_tracks %})** collapse a child track that moves while hidden into a constant or default value.
* **[Loop optimization]({% post_url 2022-04-03-anim_compression_looping %})** compares the first and last poses in object space. If a parent has a zero scale on the first or last frame, two different child poses appear identical. ACL then falsely marks the clip as a wrap loop and removes the last sample.
* **Quantization** assigns **0 bits** to a child track in any segment where the parent scale is zero or very small. It does this even when the next segment returns to a scale of **1**.
* **Own rotation error** also vanishes when a joint has a zero scale of its own. The local scale collapses the rigid shell of the joint to a point before the rotation applies. Any error on its own rotation then produces **0 cm** of error.

Why does this break at runtime? Games rarely sample an animation at exact integer keyframes. At runtime, the decompressor samples at an arbitrary time between frame `i` and frame `i + 1`, with an interpolation weight `alpha` in `[0, 1]`. Each component of the local transform interpolates on its own:

```
S(alpha)     = lerp(0, 1, alpha) = alpha
delta(alpha) = lerp(D, 0, alpha) = (1 - alpha) * D
```

In object space, the translation error of the child at weight `alpha` is:

```
error(alpha) = S(alpha) * |delta(alpha)| = alpha * (1 - alpha) * |D|
```

At `alpha = 0` and at `alpha = 1`, `error(alpha)` is **0**. That is why integer-frame checks never detect it. The peak occurs at the midpoint `alpha = 0.5`, where `alpha * (1 - alpha) = 0.25`:

```
error(0.5) = 0.25 * |D|
```

With `|D| = 100 cm`, the object-space error reaches **25 cm** halfway between frames `9` and `10`. Meanwhile, the error logged at every keyframe is **0 cm**, well below a precision threshold of **0.01 cm**!

<video width="1280" height="720" autoplay loop muted playsinline poster="/public/acl/zero_scale_interpolation_error_poster.jpg" aria-label="Interpolation between frame 9 and frame 10 creates a 25 cm error peak at alpha 0.5 despite zero error at both keyframes">
  <source src="/public/acl/zero_scale_interpolation_error.mp4" type="video/mp4">
  <a href="/public/acl/zero_scale_interpolation_error.mp4">Interpolation between frame 9 and frame 10 creates a 25 cm error peak at alpha 0.5 despite zero error at both keyframes</a>
</video>

*On the left, the parent scale `S(alpha)` multiplies the interpolated local translation of the raw child (top, green) and the constant `100 cm` naive lossy child (bottom, orange). Both tracks match at `alpha = 0` (`0.0 cm`) and `alpha = 1` (`100.0 cm`), but drift **25.0 cm** apart at `alpha = 0.50` (`25.0 cm` vs. `50.0 cm`). On the right, the naive error curve peaks at **25.0 cm**, while the scale floor keeps the error at or below **0.01 cm**.*

*Side note: An animator can set a step curve in the animation tool to switch a prop from scale `0` to scale `1`. Even then, uniformly sampled clips store keyframes at a fixed rate (such as 30 FPS) and linearly interpolate between them at runtime. Unless playback uses a `floor` or `nearest` [sample time round mode]({% post_url 2022-06-05-anim_compression_rounding_time %}), the runtime still evaluates `alpha = 0.5`.*

## Why we cannot just test interpolated samples

Because the error peaks at `alpha = 0.5`, a natural first idea is to measure error at midpoints between adjacent keyframes. We could also test several sub-frame offsets during compression. I looked into this option and rejected it for two reasons: compression speed and cross-blends.

### Slower compression and coupled segments

A test at every midpoint doubles the number of poses that compression must transform to object space and compare. It also adds the cost to interpolate every pair of raw and lossy transforms, such as quaternion interpolation. Every stage that measures error -- pre-process, loop detection, constant sub-track detection, and the bit rate search -- pays this cost.

Quantization adds a harder problem. ACL splits a clip into segments and searches for the best bit rates for each segment independently. However, a scale transition from `0` to `1` can sit on a segment boundary. That boundary separates the last sample of segment `k` from the first sample of segment `k + 1`. A midpoint test across that boundary couples adjacent segments and breaks independent segment optimization.

In addition, ACL lets callers supply custom transform adapters and custom error metrics. Those interfaces accept an integer `sample_index` (for example, to look up an additive base sample). Fractional sample times do not fit that model without extra interpolation paths.

### Cross-blends still fail

Even if midpoint tests had zero cost, they still would not fix cross-blends.

Consider an idle clip where a prop stays hidden at `S_parent = 0` on every frame. The animator still placed the child joints of the prop at a sensible pose, ready for use. Inside that clip, `S_parent` is **0** at every integer frame and at every midpoint between frames. The midpoint error is still **0 cm**, so the compressor still collapses the child tracks to constants or zeros.

Now suppose the game blends from that idle clip (`S_parent = 0`) into an action clip (`S_parent = 1`). Halfway through the cross-blend (`beta = 0.5`), the blended parent scale is **0.5**. At the same instant, the blended child pose carries half of the discarded error `D` from the idle clip:

```
error(0.5) = 0.5 * (0.5 * |D|) = 0.25 * |D|
```

The exact same **25%** error appears during the cross-blend, even though neither clip had any error on its own frames or midpoints. The same problem occurs when gameplay code overrides the parent scale to **1** at runtime. It also occurs when an additive clip adds scale to a base clip.

<video width="1280" height="720" autoplay loop muted playsinline poster="/public/acl/zero_scale_cross_blend_poster.jpg" aria-label="Cross-blend from an idle clip at scale 0 to an action clip at scale 1 creates a 25 cm error without a scale floor and 0 cm with a scale floor">
  <source src="/public/acl/zero_scale_cross_blend.mp4" type="video/mp4">
  <a href="/public/acl/zero_scale_cross_blend.mp4">Cross-blend from an idle clip at scale 0 to an action clip at scale 1 creates a 25 cm error without a scale floor and 0 cm with a scale floor</a>
</video>

*On the left, naive compression discards the child track in the idle clip (`S = 0`), so the cross-blend into the action clip (`S = 1`) peaks at **25.0 cm** of error at `beta = 0.50`. On the right, the scale floor (`1.0`) keeps the idle child track accurate, and the cross-blend matches the raw pose across the full transition.*

## Our solution: a per-axis scale floor

The root cause is clear: compression must never let a small or zero scale erase the error of a child joint. It must also not let a joint erase the error of its own rotation.

To prevent this, ACL computes a per-axis **scale floor** for each joint. When ACL measures error, it clamps any local scale whose magnitude falls below that floor. Crucially, ACL applies this clamp *only* inside error measurement during compression. It never modifies the scale values stored in the compressed clip. At runtime, the decompressor still outputs the exact `0` or `0.0001` scale from the raw animation.

### How to choose the floor

We cannot simply clamp every scale below `1.0` up to `1.0`. A constant small scale is a real and common case. For example, a character built in centimeters for a meter-based world has a root scale of **0.01** on every frame. Millimeters to meters gives **0.001**. If we clamped **0.01** to **1.0**, ACL would over-measure every error by **100x** and spend too many bits on every joint.

We cannot clamp to the average scale across the clip either. If a prop stays at scale **0** for 99 frames and appears at scale **1** for 1 frame, the average scale is **0.01**. That floor still hides **99%** of the error on the transition. And if the prop stays at scale **0** for the entire clip, the average is **0**, which still breaks cross-blends.

Instead, we can derive the exact threshold directly from the interpolation math. Suppose a parent scale moves from `S[i]` to `S[i + 1]` with `S[i] = r * S[i + 1]` (`0 < r <= 1`). Assume the integer-frame error is **0** at frame `i + 1` and at most our precision `p` at frame `i`:

```
S[i] * |D| <= p     ->     |D| <= p / S[i]
```

Between frames `i` and `i + 1`, the interpolated scale and child error are:

```
S(alpha)     = (1 - alpha) * S[i] + alpha * S[i + 1]
             = ((1 - alpha) * r + alpha) * S[i + 1]
delta(alpha) = (1 - alpha) * D
```

Multiply them together and substitute `|D| <= p / (r * S[i + 1])`:

```
error(alpha) <= (1 - alpha) * (1 - alpha + alpha / r) * p
```

Now plug in `r = 0.5` (the scale drops by half from `S[i + 1]` to `S[i]`):

```
error(alpha) <= (1 - alpha) * (1 - alpha + 2 * alpha) * p
              = (1 - alpha) * (1 + alpha) * p
              = (1 - alpha^2) * p
              <= p
```

At `r >= 0.5`, the error between frames **never exceeds `p`**! Below `r = 0.5`, the peak error between frames rises above `p`. At `r = 0.25`, it reaches **1.33 * p**, and as `r` approaches `0`, it grows without bound.

This gives us an exact formula. For each joint and each axis (`x`, `y`, `z`), ACL scans the clip for the largest absolute local scale `max_abs` on that axis and computes:

```cpp
constexpr float k_min_scale_floor_threshold = 1.0E-4F;

float floor = (max_abs <= k_min_scale_floor_threshold)
    ? 1.0F
    : min(max_abs * 0.5F, 1.0F);
```

Let us check how this formula behaves on every real-world case:

* **Prop transitions from `0` (or `0.0001`) to `1`:** `max_abs` is **1.0**, so `floor` is **0.5**. While hidden, ACL measures child errors at scale **0.5**, which keeps the interpolated error at or below `p` across the entire transition.
* **Prop stays hidden (`0` or `0.0001`) on every frame:** `max_abs <= 1.0e-4`, so `floor` falls back to **1.0**. The child joints keep full accuracy at unit scale, ready for any cross-blend with a visible clip. If that hidden prop sits under a rig root with a constant scale of **0.01**, the root keeps its **0.01** scale. The effective scale on the prop is `0.01 * 1.0 = 0.01`, the exact world unit scale.
* **Constant small rig scale (`0.01` or `0.001`):** `max_abs` is above `1.0e-4`, so `floor` is `0.5 * max_abs` (**0.005** or **0.0005**). Every sample stays above the floor, so the clamp never activates. There is no extra cost and no size increase.
* **Normal squash and stretch (for example, scale between `0.8` and `1.5`):** `floor` is `min(0.75, 1.0) = 0.75`. Every sample stays above `0.75`, so the clamp never activates here either.
* **Large scale (for example, scale from `10.0` down to `1.0`):** `min(max_abs * 0.5, 1.0)` caps the floor at **1.0**. ACL thus never inflates a normal unit scale.

### Implementation details

Several details are necessary to make this clamp fast and exact across the full pipeline:

* **Zero cost on normal clips:** When ACL scans the clip for `max_abs`, it also records `min_abs` per axis. It sets a boolean flag `needs_scale_clamp` only if `min_abs < floor` on at least one axis. Most clips have no sub-floor scales. On those clips, ACL skips the clamped path completely, with **zero** extra work and **zero** extra memory.
* **Dual error measurement (`max(unclamped, clamped)`):** In quantization and loop optimization, ACL checks whether a segment or clip has any joint with `needs_scale_clamp`. If so, ACL evaluates both the unclamped error and the clamped error and keeps the larger of the two. This guarantees that the clamp can only make compression more accurate and can never mask a real unclamped error.
* **Preserve the sign of the raw scale:** Scales can be negative to mirror geometry. Suppose a raw scale is `+0.0001` and quantization moves the lossy scale to `-0.0001`. If ACL clamped each sample with its own sign, the raw scale would jump to `+floor` and the lossy scale to `-floor`. That creates a false reflection and forces the compressor to spend extra bits. Instead, ACL clamps both scales with the sign of the **raw** scale on that axis (`+floor` when `raw >= 0`, `-floor` when `raw < 0`).
* **Own scale during rotation tests vs. scale tests:** A joint with its own zero scale hides errors on its own rotation sub-track. When ACL tests a rotation sub-track (constant, default, or identity), it clamps both the ancestor scales and the joint's own scale. When ACL tests a scale sub-track, it clamps only the ancestor scales. It leaves the joint's own scale unclamped, so that it measures the true error on the scale track directly.
* **Rigid shell propagation:** In [dominance based error estimation]({% post_url 2023-02-26-dominance_based_error_estimation %}), each child propagates its rigid shell distance to its parent. Normally, it multiplies that shell by its largest absolute scale across the clip. To handle a child that stays at scale **0** on every frame, ACL multiplies by `max(max_abs, floor)` instead of `max_abs`. The parent then still accounts for the child's shell.
* **One clean boundary for all transform types:** ACL applies the scale clamp in local `rtm::vqvf` space after it applies any additive base. It does this before it converts transforms to the runtime type (`vqvf`, `vqsf`, `vqmf`, `matrix3x4f`, or a custom adapter). Because the clamp runs at this single boundary, every transform representation and every custom error metric gets the same protection automatically.

Every lossy step in the compression pipeline now uses this scale floor. That covers pre-process, loop optimization, constant and default sub-track detection, bit rate search, and error contribution measurement.

## Conclusion

Zero and near-zero scales are a common way to hide covered body parts or entire meshes in game animations. Any error metric that checks object-space error only at integer keyframes misses the errors they hide. Tests at interpolated midpoints are slow and still fail when two clips cross-blend.

ACL now clamps sub-floor scales to `min(0.5 * max_abs, 1.0)` inside error measurement, with a `1.0` fallback at or below `1.0e-4`. This fixes both interpolation errors and cross-blend errors. It also keeps constant small scales compact and adds no overhead to normal clips.
