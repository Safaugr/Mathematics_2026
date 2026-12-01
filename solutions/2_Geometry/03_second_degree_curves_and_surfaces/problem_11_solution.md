# Exercise 11. Two Similar Surfaces

## Question

Compare

$$
x^2+y^2-z^2=1
$$

and

$$
x^2+y^2-z^2=-1.
$$

For several values z=c, check whether the cross-section
exists and what its radius is.

Based on this, describe qualitatively the difference
between the surfaces and make sketches.

## Solution

### 1. First surface

Substitute z=c into

$$
x^2+y^2-z^2=1.
$$

This gives

$$
x^2+y^2=1+c^2.
$$

Since 1+c^2 is always positive, every horizontal plane
cuts the surface in a circle.

The circle is centered at (0,0,c), with radius

$$
r_1(c)=\sqrt{1+c^2}.
$$

The smallest radius is 1, occurring at z=0.
The radius grows as the absolute value of z increases.

Thus, the surface has a circular waist and remains connected.
It is a hyperboloid of one sheet with axis along z.

### 2. Second surface

Substitute z=c into

$$
x^2+y^2-z^2=-1.
$$

This gives

$$
x^2+y^2=c^2-1.
$$

Therefore:

- For |c|>1, the section is a circle with radius
  sqrt(c^2-1), centered at (0,0,c).
- For |c|=1, the section is a single point.
- For |c|<1, there are no real points.

The surface has two separate parts:
one with z at least 1 and one with z at most -1.

It is a hyperboloid of two sheets with axis along z.
Its two vertices are (0,0,1) and (0,0,-1).

### 3. Compare several sections

| Height c | First surface | Second surface |
|---|---|---|
| 0 | Circle, radius 1 | No real section |
| 1 or -1 | Circle, radius sqrt(2) | Single point, radius 0 |
| 2 or -2 | Circle, radius sqrt(5) | Circle, radius sqrt(3) |

### 4. Qualitative sketches

![One-sheet and two-sheet hyperboloids in three dimensions](images/exercise_11_hyperboloids.png)

The left graph is connected and has a waist circle of radius 1 at z=0. The right graph has two separate sheets with vertices at z=1 and z=-1 and no points between them. Both panels use the same coordinate limits.

### 5. Verification

For the first surface, the point (1,0,0) satisfies

$$
1^2+0^2-0^2=1.
$$

For the second surface, the points (0,0,1) and (0,0,-1)
both satisfy

$$
0^2+0^2-(\pm1)^2=-1.
$$

These checks confirm the waist of the first surface
and the two vertices of the second.
