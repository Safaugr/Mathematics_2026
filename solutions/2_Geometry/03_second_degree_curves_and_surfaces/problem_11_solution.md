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

The following sketches show vertical profiles in the plane y=0.
Rotating each profile around the z-axis produces
the corresponding surface. They are schematic, not to scale.

First surface: one connected sheet with a waist.

```text
                  z
                  ^
      *           |           *
         *        |        *
           *      |      *
            *     |     *
-------------*----O----*------------> x
            *     |     *
           *      |      *
         *        |        *
      *           |           *
```

At z=0, the profile meets the x-axis at x=-1 and x=1.
Rotation gives the waist circle of radius 1.

Second surface: two separate sheets.

```text
                  z
                  ^
       *          |          *
          *       |       *
             *    |    *
                * | *
                  *  z=1
                  |
------------------O----------------> x
                  |
                  *  z=-1
                * | *
             *    |    *
          *       |       *
       *          |          *
```

The gap between z=-1 and z=1 contains no surface points.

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