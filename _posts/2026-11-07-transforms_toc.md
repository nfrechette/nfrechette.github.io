---
layout: post
title: "Representing Affine Transforms: Table of Contents"
tags: [math]
toc: "Representing Affine Transforms"
description: "A series about popular affine transform types: affine matrices, VQ, VQS, VQV, VQM, and the scale orientation of OpenUSD."
---
Affine transforms are common in video games and other realtime applications. They can represent object rotations, translations, scale, and shear. These can also be mixed and combined in various ways (e.g. in a hierarchy of transforms). There are multiple ways to represent them and each format has its own strengths and drawbacks.

My library [Realtime Math (RTM)](https://github.com/nfrechette/rtm) implements most of these types. In this series, I will cover the popular formats and how they work.

Each post uses the conventions of RTM. Vectors are row vectors, and they multiply on the left of matrices: `p' = p * M`. Thus a product `A * B` applies `A` first, then `B`. The type names read from right to left in the order of operations. For example, a VQS applies the scale (S) first, then the rotation (Q), then the translation (V). I kept the mathematical convention for the type names, because it makes them easier to search for. The RTM documentation explains [the reason for its convention](https://github.com/nfrechette/rtm/blob/develop/docs/api_conventions.md#matrix-multiplication-ordering).

In the types below, the letters have the following meaning:
* `V`: A `vector3` that represents either a translation (on the left hand side) or a 3D scale (on the right hand side).
* `Q`: A normalized `quaternion` that represents a rotation or the scale orientation in `VQQV`.
* `S`: A single `scalar` that represents uniform scale.
* `M`: A `matrix3x3` that represents non-uniform scale and shear.

## Table of Contents

**Links will be added here once the posts are published.**

* [Affine Matrices]({% post_url 2026-11-08-transforms_matrix %}): 4x4 (or sometimes 3x4) matrices, the standard choice. Heavily used in rendering and 3D authoring software (e.g. Maya, Blender).
* [VQ and VQS]({% post_url 2026-11-14-transforms_vq_vqs %}): a rotation and a translation, without and with a uniform scale. Also called a TRS (translation-rotation-scale) or SQT (scale-quaternion-translation) transform.
* [VQV]({% post_url 2026-11-21-transforms_vqv %}): a rotation and a translation with a non-uniform scale (a scale per axis).
* [VQM]({% post_url 2026-11-28-transforms_vqm %}): an affine transformation with non-uniform scale and shear.
* [VQQV]({% post_url 2026-12-05-transforms_vqqv %}): an affine transformation with non-uniform scale and shear. Unlike VQM which represents scale and shear as a 3x3 matrix, here it is represented as a scale and orientation.

Note that the list is not exhaustive. Some notable alternatives that I do not plan to cover at this time:
* Dual quaternions: a pair of quaternions (rotation and translation) to represent a screw motion. Note that this motion differs from VQ.
* Motors: a representation equivalent to dual quaternions in Projective Geometric Algebra.
* Versors: a representation in Conformal Geometric Algebra with 16 components for even versors (32 for a full multivector) for rotations, translations, uniform scale, inversions, and transversions. Despite all those components, it cannot represent non-uniform scale and shear.

## Quick reference

| Type | Parts | Floats (SIMD storage) | Group | Interpolates | Scale | Shear |
| ---- | ----- | --------------------- | ----- | ------------ | ----------------- | ----- |
| Affine matrix | 3x3 matrix, translation | 12 (16) | Yes | No | Yes | Yes |
| VQ | quaternion, translation | 7 (8) | Yes | Yes | No | No |
| VQS | quaternion, translation, scalar | 8 (8) | Yes | Yes | Uniform only | No |
| VQV | quaternion, translation, vector3 | 10 (12) | No | Authored parts only | Yes | No (discarded) |
| VQM | quaternion, translation, 3x3 matrix | 16 (16) | Yes | Yes | Yes | Yes |
| VQQV | quaternion, translation, vector3, quaternion | 14 (16) | Yes (through a matrix) | Authored parts only | Yes | Yes |

*Group*: in exact arithmetic, the product of two transforms is exact and associative, and each invertible transform has an exact inverse.

*Authored parts only*: the parts that an artist sets interpolate correctly. The parts that come from a product do not. A VQV product discards the shear, thus the interpolation takes a wrong path with a wrong scale. A VQQV product needs a decomposition, thus the interpolation can also jump.

## Which type to choose

No single type is best for every stage of a pipeline. I recommend that you match the type to the work:

* **Rigid objects and gameplay (no scale):** use **VQ**. It is compact (32 bytes), forms a group, interpolates cleanly, and does not drift into shear.
* **Objects with uniform scale:** use **VQS**. In RTM, the scalar scale fits in the unused `[w]` lane of the translation, so it takes the same 32 bytes as VQ and still forms a group.
* **Local animation storage and clips:** use **VQV**. Artists author local poses without shear, the parts compress well, and each part interpolates on its own in local space.
* **Runtime hierarchies with non-uniform scale or shear:** use **VQM**. Local VQV poses convert to VQM with no loss. It keeps the shear from parent-child products, forms a group, and interpolates in object space without a decomposition. With the identity flag, rigid chains stay close to `vq_mul` speed.
* **Artist-authored scale orientation in DCCs:** **VQQV** fits tools such as OpenUSD where artists edit a scale along custom axes directly. Unlike a raw 3x3 matrix `M`, the scale and orientation map to a gizmo. For baked data or runtime hierarchies, use VQM or matrices instead.
* **Vertex transforms and shaders:** convert to a **3x4 affine matrix** at the end. It is the fastest format to apply to many points, and GPUs and physics engines expect it.
