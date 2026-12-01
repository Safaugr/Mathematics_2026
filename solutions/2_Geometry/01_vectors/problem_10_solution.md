# Exercise 10. Triangle Area from Vectors

## Question

The points A=(0,0,0), B=(2,1,0), and C=(1,3,2)
form a triangle.

Construct the vectors from A to B and from A to C.
Compute the area of the parallelogram using the cross product,
and then find the area of the triangle.
Explain the factor 1/2.

## Solution

### 1. Construct the side vectors

Subtract the coordinates of A from the other points:

$$
\overrightarrow{AB}=(2,1,0),
\qquad
\overrightarrow{AC}=(1,3,2).
$$

Both vectors start at A and describe adjacent sides
of the parallelogram.

### 2. Compute the cross product

$$
\overrightarrow{AB}\times\overrightarrow{AC}
=(1\cdot2-0\cdot3,\;
0\cdot1-2\cdot2,\;
2\cdot3-1\cdot1)
=(2,-4,5).
$$

### 3. Find the parallelogram area

The area is the length of the cross product:

$$
S_{\mathrm{parallelogram}}
=\sqrt{2^2+(-4)^2+5^2}
=\sqrt{45}
=3\sqrt5.
$$

### 4. Find the triangle area

A diagonal divides the parallelogram into two
congruent triangles. The triangle with vertices A, B, C
is one of these halves.

Therefore,

$$
S_{\mathrm{triangle}}
=\frac12 S_{\mathrm{parallelogram}}
=\frac{3\sqrt5}{2}.
$$

### 5. Verification

The cross product must be perpendicular to both side vectors:

$$
(2,-4,5)\cdot(2,1,0)=4-4=0,
$$

$$
(2,-4,5)\cdot(1,3,2)=2-12+10=0.
$$

An independent area check uses the identity

$$
\|u\times v\|^2
=\|u\|^2\|v\|^2-(u\cdot v)^2.
$$

Here,

$$
\|\overrightarrow{AB}\|^2=5,
\qquad
\|\overrightarrow{AC}\|^2=14,
\qquad
\overrightarrow{AB}\cdot\overrightarrow{AC}=5.
$$

Thus,

$$
\| \overrightarrow{AB}\times\overrightarrow{AC} \|^2
=5\cdot14-5^2
=45.
$$

This confirms the parallelogram area and hence
the triangle area.