---
layout: post
title: "Affine matrices"
tags: [math]
description: "An affine matrix holds rotation, scale, shear, and translation. This post shows where each part goes, then explains drift and why a matrix does not interpolate."
image: /public/transforms/affine_properties_poster.jpg
twitter:
  card: summary_large_image
---
Affine matrices are the backbone of 3D virtual worlds. Every game engine, math library, and 3D piece of software includes support for them in one form or another. The primary reason for this is their flexibility: a single matrix can represent any combination of rotation, translation, scale, shear, and reflection. We combine them with a matrix product, and we undo them with the matrix inverse. However, that flexibility has a cost: one format cannot be optimal for each part, and it is difficult to separate the parts again.

This post is part of the [Representing Affine Transforms series]({% post_url 2026-11-07-transforms_toc %}).

## What an affine matrix looks like

An affine transform keeps straight lines straight and parallel lines parallel. Some affine transforms also preserve the lengths of segments and the angles between them (e.g. a rotation, a translation, or a reflection). A uniform scale keeps only the angles, and the other affine transforms preserve neither.

<video width="1280" height="720" autoplay loop muted playsinline poster="/public/transforms/affine_properties_poster.jpg" aria-label="An affine transform changes a square into a parallelogram">
  <source src="/public/transforms/affine_properties.mp4" type="video/mp4">
  <a href="/public/transforms/affine_properties.mp4">An affine transform changes a square into a parallelogram</a>
</video>

*An affine transform changes the grid and a square with sides of length 2. The lines of the grid stay straight and parallel, but the lengths of the sides and the angle between them change.*

In 3D, an affine transform is represented by a 3x3 linear part `A` and a translation `t`:

```
p' = p * A + t
```

To write this as one matrix product, we add a fourth component `w` to each 3D point. A 3D point has `w = 1` and a 3D direction has `w = 0`. This fourth dimension allows us to store the transform as a 4x4 matrix with the translation in the last row:

```
              | a00 a01 a02 0 |
[x y z w]  *  | a10 a11 a12 0 |
              | a20 a21 a22 0 |
              | t0  t1  t2  1 |
```

The last column is always `[0, 0, 0, 1]`. Thus RTM stores only the first three columns, and calls the type `matrix3x4f`. Each row of the 3x3 part is the image of one axis: the first row is where the X axis goes. The 4x4 type (`matrix4x4f`) is for projections, which are not affine.

## The parts of an affine matrix

Before we look at a matrix that holds everything, we look at each part alone. Each video below applies one part to a shape in 2D, usually a square with sides of length 2. In 2D, the matrix is 3x3: a 2x2 linear part, and the translation in the last row. The blue row is the image of the X axis, and the orange row is the image of the Y axis. A 3D matrix has the same form, with one more row and one more column.

### Scale

A scale multiplies each axis by one value. The scale values are on the diagonal:

```
| sx 0  0  0 |
| 0  sy 0  0 |
| 0  0  sz 0 |
| 0  0  0  1 |
```

<video width="1280" height="720" autoplay loop muted playsinline poster="/public/transforms/matrix_scale_poster.jpg" aria-label="A scale matrix changes the length of each axis">
  <source src="/public/transforms/matrix_scale.mp4" type="video/mp4">
  <a href="/public/transforms/matrix_scale.mp4">A scale matrix changes the length of each axis</a>
</video>

*A scale of `[1.5, 0.75]` multiplies the length of the X axis by 1.5 and the length of the Y axis by 0.75. Only the diagonal of the matrix changes, and the axes stay orthogonal.*

When `sx`, `sy`, and `sz` are equal, the scale is uniform, and it preserves every angle. A negative value is a reflection along that axis. The determinant `sx * sy * sz` is the signed change in volume.

### Reflection

A reflection mirrors the space across a plane (in 2D, across a line). The simplest reflection is a scale with one negative value. A scale of -1 on the X axis mirrors each point across the YZ plane:

```
| -1 0 0 0 |
|  0 1 0 0 |
|  0 0 1 0 |
|  0 0 0 1 |
```

<video width="1280" height="720" autoplay loop muted playsinline poster="/public/transforms/matrix_reflection_poster.jpg" aria-label="A reflection matrix flips the X axis to the other side of the mirror">
  <source src="/public/transforms/matrix_reflection.mp4" type="video/mp4">
  <a href="/public/transforms/matrix_reflection.mp4">A reflection matrix flips the X axis to the other side of the mirror</a>
</video>

*The X axis flips to the other side of the mirror. On the way, the square becomes flat: the determinant goes from 1 to 0, and then to -1.*

A scale can reflect only across the XY, XZ, or YZ plane. A reflection across any other plane through the origin has values off the diagonal. For example, the mirror that contains the Z axis and the line `y = x` swaps X and Y. For a plane through the origin with a unit normal `n` (a row vector), the reflection is `I - 2 * n^T * n`. Here `n^T * n` is the outer product, which creates a 3x3 matrix. This matrix is symmetric, thus it is the same with row vectors and with column vectors. It is orthogonal, as a rotation is: it preserves the lengths of segments and the angles between them. It is also its own inverse: two reflections across the same plane give the identity.

The difference with a rotation is the handedness. A reflection changes a right-handed frame into a left-handed frame (and vice versa). The sign of the determinant tells us which one we have, because each reflected axis multiplies the determinant by -1:

* An odd number of reflected axes gives a negative determinant. The matrix has a reflection.
* An even number of reflected axes gives a positive determinant. The matrix has no reflection, because two reflections cancel.

Thus a uniform scale of -1 is a reflection in 3D (three axes), but it is a rotation of 180 degrees in 2D (two axes).

Two reflections form a rotation. A scale of `[-1, -1, 1]` is a rotation of 180 degrees about Z. More generally, two reflections across two planes that meet at an angle `a` are a rotation by `2 * a` about the line where the planes meet. In 3D, each rotation is a product of two reflections, and each orthogonal matrix is a product of at most three reflections (the Cartan-Dieudonne theorem).

<video width="1280" height="720" autoplay loop muted playsinline poster="/public/transforms/two_reflections_poster.jpg" aria-label="Two reflections are a rotation by twice the angle between the mirrors">
  <source src="/public/transforms/two_reflections.mp4" type="video/mp4">
  <a href="/public/transforms/two_reflections.mp4">Two reflections are a rotation by twice the angle between the mirrors</a>
</video>

*The first mirror is at 45 degrees, and the second mirror is the Y axis. The angle between them is 45 degrees, thus the two reflections are a rotation by 90 degrees. The determinant is -1 after the first reflection, and 1 after the second. At the end, a rotation brings the rectangle back with no flat step, and the determinant stays 1.*

As a result, a matrix with a reflection has many equivalent forms. A reflection of the X axis is the same as a reflection of the Y axis followed by a rotation of 180 degrees about Z. A decomposition cannot know which axis an artist reflected. It can only find the sign of the determinant.

A reflection has other consequences:

* **It does not interpolate to a rotation.** The determinant is continuous. To go from a positive determinant to a negative determinant, a path must go through 0, and there the object is flat. The videos above show this step. An animation must either snap to the reflection or flatten the object.
* **A quaternion cannot hold it.** A quaternion holds only a rotation, and a rotation has a determinant of 1. A type with a quaternion must keep the reflection somewhere else, for example as a negative scale value.
* **It reverses the winding order.** A triangle with its vertices in counterclockwise order becomes clockwise. A renderer uses that order to find the front faces of a mesh. When the determinant of a model matrix is negative, the renderer must swap its cull mode, or it shows the back faces.
* **It flips the cross product.** For a reflection `M`, `cross(a * M, b * M) = -cross(a, b) * M`. A normal or a tangent frame that the code computes with a cross product after the transform points the wrong way.

The winding order and the cross product are linked through the handedness of the frame. The normal of a triangle is `cross(v1 - v0, v2 - v0)`. In a right-handed frame, this normal points toward a viewer who sees the vertices in counterclockwise order: this is the right-hand rule. In a left-handed frame, it points toward a viewer who sees them in clockwise order: this is the left-hand rule. For example, OpenGL uses counterclockwise front faces by default. Direct3D, which traditionally uses a left-handed frame, uses clockwise front faces by default.

A conversion between a right-handed tool and a left-handed engine is a reflection, for example a negation of the Z axis. Thus when an importer negates an axis, it must also reverse the order of the vertices of each triangle. If it does not, the normals point into the mesh.

### Rotation

A rotation preserves the lengths of segments and the angles between them. The rows of a rotation matrix are orthogonal to each other, and each row has a length of 1. A rotation by an angle `a` about the Z axis is:

```
|  cos(a) sin(a) 0 0 |
| -sin(a) cos(a) 0 0 |
|  0      0      1 0 |
|  0      0      0 1 |
```

<video width="1280" height="720" autoplay loop muted playsinline poster="/public/transforms/matrix_rotation_poster.jpg" aria-label="A rotation matrix turns the two axes together">
  <source src="/public/transforms/matrix_rotation.mp4" type="video/mp4">
  <a href="/public/transforms/matrix_rotation.mp4">A rotation matrix turns the two axes together</a>
</video>

*A rotation by 30 degrees turns the two axes together and keeps the angle between them. The four values of the 2x2 part change, but the rows stay orthogonal, and their length stays 1.*

A rotation about the X axis or the Y axis has the same form, in the two other rows and columns (with the signs of `sin(a)` swapped for the Y axis). A general rotation uses all 9 values of the 3x3 part, but it has only 3 degrees of freedom. Its determinant is 1, and its inverse is its transpose.

### Shear

A shear moves each point parallel to one axis, by a distance that is proportional to its coordinate on another axis. In 2D, a shear along X by a factor `k` is:

```
         | 1 0 |
p' = p * | k 1 |      ->      x' = x + k * y,   y' = y
```

A unit square becomes a parallelogram. The bottom edge (y = 0) does not move, and the top edge (y = 1) moves by `k`. The area does not change (the determinant of a shear matrix is 1).

<video width="1280" height="720" autoplay loop muted playsinline poster="/public/transforms/matrix_shear_poster.jpg" aria-label="A shear matrix moves the Y axis parallel to the X axis">
  <source src="/public/transforms/matrix_shear.mp4" type="video/mp4">
  <a href="/public/transforms/matrix_shear.mp4">A shear matrix moves the Y axis parallel to the X axis</a>
</video>

*A shear along X by 0.75 moves each point by 0.75 times its Y coordinate. The X axis does not move, and the Y axis leans to the right. The rows of the matrix are not orthogonal, but the area of the square does not change.*

In 3D, a simple shear matrix is the identity with one value off the diagonal (or off-diagonal values in one row or column, or in one triangle). A general 3x3 matrix has 9 degrees of freedom: 3 for the rotation, 3 for the scale, and 3 for the shear. The rows of a matrix that has no shear are orthogonal to each other. The rows of a matrix with shear are not. This is a key point: **shear is the part of a matrix that makes its axes not orthogonal.**

### Translation

The translation is in the last row:

```
| 1  0  0  0 |
| 0  1  0  0 |
| 0  0  1  0 |
| t0 t1 t2 1 |
```

<video width="1280" height="720" autoplay loop muted playsinline poster="/public/transforms/matrix_translation_poster.jpg" aria-label="A translation matrix moves the square, and the axes do not change">
  <source src="/public/transforms/matrix_translation.mp4" type="video/mp4">
  <a href="/public/transforms/matrix_translation.mp4">A translation matrix moves the square, and the axes do not change</a>
</video>

*A translation by `[1.5, 1]` moves the square, but the axes keep their length and their direction. Only the last row of the matrix changes.*

A 3D point has `w = 1`, thus it moves by `t`. A 3D direction has `w = 0`, thus the translation does not change it (the product multiplies the last row of the matrix by zero, which removes its contribution). The inverse of a translation is a simple negation: `-t`.

### All the parts together

A matrix that has all the parts is the product of these matrices. With row vectors, a product applies the transforms from left to right. Thus `S * R * T` applies the scale first, then the rotation, and then the translation. The translation stays alone in the last row, but the 3x3 part mixes the scale, the rotation, and the shear.

Of all these parts, shear causes the most problems. The next sections show where it comes from, and why it matters.

## Rotation as a series of shears

A shear and a rotation appear to be very different, but a rotation is a product of shears. In 2D, three shears give a rotation by an angle `a` (Alan Paeth, *A Fast Algorithm for General Raster Rotation*, 1986). With column vectors, as in the paper:

```
X(k) = | 1 k |      Y(k) = | 1 0 |
       | 0 1 |             | k 1 |

R(a) = X(-tan(a/2)) * Y(sin(a)) * X(-tan(a/2))
```

The product of the three matrices is exactly `[cos(a), -sin(a); sin(a), cos(a)]`. Paeth used this to rotate images: a shear moves each row (or column) of pixels by an offset, and each pass needs no interpolation in two dimensions. Note that `tan(a/2)` goes to infinity at 180 degrees. For a large angle, rotate by 180 degrees first (a negation of the two axes) and then by the remainder.

In 3D, the same idea applies. A 3D rotation is a product of three rotations about the axes, and each one is three shears, as in 2D: nine shears in total. Two neighbor shears can merge into one, which gives eight. Baoquan Chen and Arie Kaufman show that four shears are sufficient for any 3D rotation (*3D Volume Rotation Using Shear Transformations*, 2000). Each of their shears is a 2D beam shear: it moves one coordinate by an amount that depends on the two other coordinates, for example `x' = x + a * y + b * z`. Its matrix is the identity with two values off the diagonal. More generally, the shear matrices generate all the matrices with a determinant of 1.

Why does this matter? Because it shows that a rotation and a shear are not separate in a matrix. A matrix does not know which parts are rotation and which parts are shear. The values are only 9 numbers.

## A rotation and a non-uniform scale create shear

A rotation has no shear, and a scale has no shear. But combined together, they can induce shear.

Let `S = diag(sx, sy, sz)` be a scale and `R` a rotation. With row vectors, `S * R` applies the scale first, then the rotation. Each row of `S * R` is one row of `R` multiplied by one scale value: `sx * row0(R)`, `sy * row1(R)`, and `sz * row2(R)`. The rows of `R` are orthogonal, thus the rows of `S * R` are also orthogonal. This matrix has no shear: it is a box with a rotation.

`R * S` applies the rotation first, then the scale along the fixed X, Y, and Z axes. Now each value of the scale multiplies one column of `R`, not one row. In general, the rows of the result are not orthogonal, thus the matrix has shear.

A 2D example makes this concrete. Take a rotation of 45 degrees and a scale of `[1, 2]`. The rows of `R * S` are `[0.7071, 1.4142]` and `[-0.7071, 1.4142]`. Their dot product is 1.5, not 0, and the angle between them is 53 degrees, not 90 degrees. A square becomes a rhombus:

<video width="1280" height="720" autoplay loop muted playsinline poster="/public/transforms/non_uniform_scale_shear_poster.jpg" aria-label="A non-uniform scale after a rotation creates shear">
  <source src="/public/transforms/non_uniform_scale_shear.mp4" type="video/mp4">
  <a href="/public/transforms/non_uniform_scale_shear.mp4">A non-uniform scale after a rotation creates shear</a>
</video>

*The left side scales a square by `[1, 2]` and then rotates it by 45 degrees: the result is a rectangle with a rotation, and its corner stays at 90 degrees. The right side rotates the square first and then scales it: the result is a rhombus, and its corner becomes 53 degrees.*

We can also write the product with the rotation at the end:

```
R * S = (R * S * R^T) * R
```

The matrix `R * S * R^T` is the scale `S` along the axes of the rotation. It is symmetric, but it is not diagonal: it holds a scale and a shear. In the example above, it is `[1.5, 0.5; 0.5, 1.5]`.

With a uniform scale, the order does not matter, because a scalar commutes with a rotation. The [VQ and VQS post]({% post_url 2026-11-14-transforms_vq_vqs %}) uses this property.

This case is common in a hierarchy: a child with a rotation, under a parent with a non-uniform scale. The product of the two transforms applies the rotation of the child first, then the scale of the parent, which creates shear. A matrix holds that shear with no problem. The [post about VQV]({% post_url 2026-11-21-transforms_vqv %}) shows a type that cannot.

## Translation as a shear in a higher dimension

This choice to add a fourth dimension to represent a 3D transformation may seem odd. Where does it come from, and why? The answer is simple: a translation in N dimensions can be represented as a shear in N+1 dimensions.

Look again at the 4x4 matrix of a pure translation, in the [Translation](#translation) section above. This matrix is the identity with three values off the diagonal: it is a 4D shear. It moves each point parallel to the XYZ space, by a distance that is proportional to its `w` coordinate. A point has `w = 1`, thus it moves by `t`. A direction has `w = 0`, thus it does not move. The 3D space of points is the slice `w = 1` of the 4D space, and the shear slides that slice without a change in its shape.

We cannot draw a 4D space, but the same idea works one dimension lower. A 2D translation is a shear of the 3D space with the coordinates `x`, `y`, and `w`:

```
| 1  0  0 |
| 0  1  0 |
| t0 t1 1 |
```

<video width="1280" height="720" autoplay loop muted playsinline poster="/public/transforms/translation_shear_poster.jpg" aria-label="A 2D translation as a shear of the 3D space">
  <source src="/public/transforms/translation_shear.mp4" type="video/mp4">
  <a href="/public/transforms/translation_shear.mp4">A 2D translation as a shear of the 3D space</a>
</video>

*The shear moves each point by `w * t`. The plane `w = 0` and the directions in it do not move. The plane `w = 1` slides by `t`: for the 2D points in that plane, the shear is a translation. The slice `w = 0.5` moves by `t / 2`.*

This is the reason for the fourth component `w` (which is also called the homogeneous coordinate). A linear transform always maps the origin to the origin, thus a 3x3 matrix cannot move a point (through a translation). In 4D, the translation is linear: it is a shear. Thus a 4x4 matrix can hold the linear part and the translation together, and one matrix product applies both.

## Surface normals

A 3D direction transforms with `d' = d * A` (`w = 0`), but a surface normal does not. A normal `n` must stay perpendicular to every tangent vector `t` on the surface: `t * n^T = 0`. A non-uniform scale or a shear changes the angles between vectors, thus `t * A` and `n * A` are no longer perpendicular.

Take a 2D line along `t = [1, 1]` with the normal `n = [-1, 1]`, and apply a scale of `[2, 1]`. The tangent becomes `t' = [2, 1]`. If we scale the normal the same way, we get `[-2, 1]`, and its dot product with `t'` is -3, not 0. The normal tilts away from the perpendicular.

What matrix `N` keeps `n' = n * N` perpendicular to `t' = t * A`? We need:

```
t' * n'^T = (t * A) * (n * N)^T = t * (A * N^T) * n^T = 0
```

This holds for every tangent when `A * N^T = I`, thus:

```
N = (A^-1)^T
```

We multiply the normal by the inverse transpose of `A`, and then we normalize it. In our 2D example, `(S^-1)^T = diag(0.5, 1)` gives `n' = [-0.5, 1]`, and its dot product with `[2, 1]` is 0.

When `A` is a pure rotation, `A^-1 = A^T`, thus `(A^-1)^T = A`: we use `A` directly. The same is true for a positive uniform scale after normalization: `((s * R)^-1)^T = (1 / s) * R`, which points in the same direction as `R`.

To avoid a full matrix inverse and a division by `det(A)`, shaders often use the cofactor matrix `cof(A)` instead. Because `A^-1 = cof(A)^T / det(A)`, we have `(A^-1)^T = cof(A) / det(A)`. Each row of `cof(A)` is a cross product of the two other rows of `A`:

```
row0(cof(A)) = cross(row1(A), row2(A))
row1(cof(A)) = cross(row2(A), row0(A))
row2(cof(A)) = cross(row0(A), row1(A))
```

When `det(A) > 0`, `cof(A)` points in the same direction as `(A^-1)^T`, and normalization removes the factor `det(A)`. It also stays defined when one scale value is zero (`det(A) = 0`), where `A^-1` does not exist. When `det(A) < 0` (a reflection), `cof(A)` flips the normal to the opposite side unless we multiply by the sign of `det(A)`.

## Numerical drift

With floating point arithmetic, each multiplication of two matrices incurs rounding for each value. In a long chain of products, the errors accumulate. For a pure rotation, the result must have orthogonal rows of unit length. After many products, it does not.

As a test, I multiplied a small rotation with itself 1,000,000 times with `float32`, as a matrix and as a quaternion:

| After 1,000,000 products | Length of X axis | Length of Y axis | dot(X, Y) |
| ------------------------ | ---------------- | ---------------- | --------- |
| `matrix3x4f`             | 1.002211         | 1.006470         | 0.006936  |

The test is a loop of products with RTM. The rotation of each step is about 0.1 degree:

```c++
const quatf step = quat_from_euler(0.001F, 0.0013F, 0.0007F);
const matrix3x4f step_mtx = matrix_from_quat(step);

matrix3x4f mtx = matrix_identity();
quatf quat = quat_identity();

for (int i = 0; i < 1000000; ++i)
{
    mtx = matrix_mul(mtx, step_mtx);
    quat = quat_mul(quat, step);
}
```

This represents an object that turns a small amount each frame, when the code accumulates its transform frame after frame. At 60 frames per second, 1,000,000 frames is about **4.6 hours**. The error grows with the number of products:

![The error of a matrix and of a quaternion as a function of the number of products](/public/transforms/drift.png){: width="720" height="432"}

*Matrix scale: the largest difference between the length of an axis (X, Y, or Z) and 1. Matrix shear: the largest dot product of any two axes (the Z axis has the largest errors). Quaternion length: the difference between the length of the quaternion and 1. The two axes of the chart use a log scale.*

After about 10,000 products, each error grows in proportion to the number of products: 100 times more products give about 100 times more error.

The quaternion also drifts, and its error is larger: its length is **0.975255** after the same products. But the form of the error is different, and this is what matters. A quaternion has only 4 values. Any quaternion that is not zero maps to exactly one rotation when we normalize it, and a normalization is cheap. The quaternion cannot represent shear.

The matrix has 9 values, and its error is a mix of scale (the lengths are not 1) and shear (the dot product is not 0). To correct it, we must make the rows orthogonal again, for example with the Gram-Schmidt process. That process is more expensive than a normalization, and it is not symmetric: it keeps the direction of the first axis and moves the two others. A different order of the axes gives a different result.

## A matrix does not interpolate

Animation needs interpolation between two keys. A linear interpolation of two matrices interpolates each of the 12 values. For the translation, this is correct. For the 3x3 part, it is not.

Take the identity and a rotation of 90 degrees about Z. What happens halfway? The X axis is the average of `[1, 0, 0]` and `[0, 1, 0]`: `[0.5, 0.5, 0]`. Its length is 0.7071, not 1. The result points in the correct direction, but it also has a scale of 0.7071. For a rotation of 180 degrees about Z, the X and Y axes of the halfway matrix have a length of zero, and the matrix collapses the object onto the Z axis.

To interpolate a matrix correctly, we must decompose it into parts that interpolate (a rotation, a scale, a translation), interpolate each part, and then build a new matrix from them. Ken Shoemake and Tom Duff describe such a decomposition (*Matrix Animation and Polar Decomposition*, 1992). But a decomposition has two problems:

* It is expensive. The polar decomposition needs an iterative algorithm.
* It is not unique. A matrix with a negative determinant has a reflection, but we cannot know which axis it was on: a reflection of two axes is the same as a rotation of 180 degrees. If two keys decompose in a different way, the interpolation between them is wrong.

## Strengths and drawbacks

### Strengths

* **It holds everything.** Rotation, uniform and non-uniform scale, shear, reflection, and translation all fit in the same 12 values.
* **It forms a group.** The product of two affine matrices is an affine matrix, the product is associative, and each matrix with a determinant that is not zero has an exact inverse. Nothing is lost when we multiply a hierarchy of transforms.
* **It is fast to apply.** A point transform is 3 multiplications and 3 additions per component. With SIMD, it is 3 broadcasts and 3 FMA instructions for the full point. This is why skinning code typically converts the joint transforms to matrices before it transforms vertices.
* **The hardware and the APIs expect it.** Shaders, physics engines, and file formats exchange matrices.

### Drawbacks

* **It is large.** 12 floats (48 bytes) for 3x4, and 16 floats (64 bytes) for 4x4. A rotation has 3 degrees of freedom, but the matrix uses 9 values for it (upper 3x3 part).
* **It mixes the parts.** The 3x3 part holds the rotation, the scale, and the shear together. To find them again, we must decompose the matrix, and the result is not unique.
* **It drifts.** Rounding errors move the 3x3 part away from a pure rotation, and the error takes the form of scale and shear. A series of pure rotations can induce shear through rounding error.
* **It does not interpolate.** A linear interpolation of two rotation matrices is not a rotation matrix.

As the sections above show, the last three drawbacks are all about shear.

## Conclusion

The affine matrix is the general solution. It loses nothing when we multiply or invert it, and it is the most hardware-friendly format. But it does not interpolate, it drifts into shear, and its parts are difficult to find again. For this reason, it is generally best to keep the parts apart, and build a matrix only at the end, to transform the vertices.

In the next posts, we look at the types that keep the parts apart. The [next post]({% post_url 2026-11-14-transforms_vq_vqs %}) starts with the simplest: a quaternion and a translation.

## References

* Alan W. Paeth, *A Fast Algorithm for General Raster Rotation*, Graphics Interface 1986
* Baoquan Chen and Arie Kaufman, *3D Volume Rotation Using Shear Transformations*, Graphical Models 62(4), 2000, pages 308-322, [doi:10.1006/gmod.2000.0525](https://doi.org/10.1006/gmod.2000.0525)
* Ken Shoemake and Tom Duff, *Matrix Animation and Polar Decomposition*, Graphics Interface 1992
* [RTM: types supported](https://github.com/nfrechette/rtm/blob/develop/docs/types_supported.md)
