# Exercise 5. Hyperbola and Asymptotes

## Question

For

$$
\frac{x^2}{16}-\frac{y^2}{9}=1,
$$

find the intercepts with the x-axis, the asymptotes,
and make a sketch.

Explain why the asymptotes describe the behavior
of the curve far from the center.

## Solution

### 1. Identify the curve

The equation has the canonical form

$$
\frac{x^2}{a^2}-\frac{y^2}{b^2}=1,
$$

with

$$
a=4,\qquad b=3.
$$

It is a hyperbola centered at (0,0).
The positive x-squared term means that the branches
open to the left and right.

### 2. Find the x-axis intercepts

Set y=0:

$$
\frac{x^2}{16}=1,
\qquad
x^2=16,
\qquad
x=\pm4.
$$

Therefore, the x-axis intercepts are

$$
(-4,0),\qquad (4,0).
$$

These are also the vertices.

Setting x=0 would give a negative square equal to 1,
so there are no y-axis intercepts.

### 3. Find the asymptotes

For a hyperbola in this form, the asymptotes are

$$
y=\pm\frac{b}{a}x.
$$

Thus,

$$
y=\frac34x,
\qquad
y=-\frac34x.
$$

These lines pass through the center.

### 4. Explain the behavior far from the center

Rearranging the equation gives

$$
y^2=\frac{9}{16}x^2-9.
$$

For large absolute values of x, the constant term
is small compared with the quadratic term.
The branches therefore approach the two asymptote directions.

To check that the separation actually tends to zero,
write the upper branch as

$$
y=\frac34\sqrt{x^2-16},
\qquad |x|\ge4.
$$

Its vertical difference from the appropriate asymptote is

$$
y-\frac34|x|
=\frac34\left(\sqrt{x^2-16}-|x|\right)
=-\frac{12}{\sqrt{x^2-16}+|x|}.
$$

This tends to zero as the absolute value of x grows.
The lower branch behaves symmetrically.

### 5. Sketch

The following sketch is schematic and not drawn to scale.
Stars indicate the branches; the diagonal lines
indicate the asymptotes.

```text
                  y
                  ^
 *     \          |          /     *
    *     \       |       /     *
       *     \    |    /     *
         *      \ | /      *
----------V-------O-------V----------> x
         *      / | \      *
       *     /    |    \     *
    *     /       |       \     *
 *     /          |          \     *
```

The vertices V are (-4,0) and (4,0).
The branches are symmetric about both coordinate axes
and approach the asymptotes away from the center.

### 6. Verification

For either vertex,

$$
\frac{(\pm4)^2}{16}-\frac{0^2}{9}=1.
$$

Also, points on either asymptote satisfy

$$
\frac{x^2}{16}-\frac{y^2}{9}=0.
$$

Thus, the asymptotes are not part of the hyperbola itself,
whose equation has right-hand side 1.