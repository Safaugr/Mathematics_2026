# Exercise 15. Recognition and Sketch Without a Given Name

## Question

Consider the two equations:

$$
4x^2+9y^2-8x+36y+4=0,
$$

$$
4x^2+y^2=z^2.
$$

For the first equation, reduce it to canonical form,
recognize the curve, give its most important features,
and make a sketch.

For the second equation, do not begin by using
a ready-made name for the surface.

First describe the sections z=c and the sections
by the planes x=0 and y=0, paying attention
to the different scales along the axes.
Only then identify the surface and make a sketch.

## Solution

### 1. Reduce the first equation to canonical form

Group terms and complete the squares:

$$
4(x^2-2x)+9(y^2+4y)+4=0.
$$

Using

$$
x^2-2x=(x-1)^2-1,
$$

$$
y^2+4y=(y+2)^2-4,
$$

gives

$$
4(x-1)^2-4+9(y+2)^2-36+4=0.
$$

Therefore,

$$
4(x-1)^2+9(y+2)^2=36,
$$

or, in canonical form,

$$
\frac{(x-1)^2}{9}+\frac{(y+2)^2}{4}=1.
$$

### 2. Identify the first curve and its features

This is an ellipse with:

- Center C=(1,-2).
- Horizontal semiaxis 3.
- Vertical semiaxis 2.
- Horizontal endpoints (-2,-2) and (4,-2).
- Vertical endpoints (1,0) and (1,-4).
- Symmetry axes x=1 and y=-2.

Its major axis is horizontal and has length 6.
Its minor axis has length 4.

A schematic sketch, not drawn to scale, is:

```text
                    (1,0)
                 .----*----.
             .-'      |      '-.
  (-2,-2)   *---------C---------*   (4,-2)
             '-.      |      .-'
                 '----*----'
                    (1,-4)
```

### 3. Horizontal sections of the second surface

For z=c, the second equation becomes

$$
4x^2+y^2=c^2.
$$

If c is nonzero, divide by c squared:

$$
\frac{x^2}{c^2/4}+\frac{y^2}{c^2}=1.
$$

Thus, the section is an ellipse centered at (0,0,c),
with semiaxis lengths

$$
a_x=\frac{|c|}{2},
\qquad
a_y=|c|.
$$

The y-semiaxis is twice the x-semiaxis.
Both grow proportionally to the absolute height.

At c=0, the equation forces x=y=0,
so the section is the single point (0,0,0).

### 4. Section x=0

The equation becomes

$$
y^2=z^2.
$$

Therefore, the section consists of the two lines

$$
y=z,\qquad y=-z,
$$

in the yz-plane.

### 5. Section y=0

The equation becomes

$$
4x^2=z^2.
$$

Therefore, the section consists of the two lines

$$
z=2x,\qquad z=-2x,
$$

in the xz-plane.

At the same absolute height, the horizontal extent
in the y-direction is twice that in the x-direction.

### 6. Identify and sketch the second surface

The horizontal sections are ellipses that shrink
to one point at z=0. The central vertical sections
are pairs of intersecting straight lines.

Therefore, the surface is an elliptic double cone,
with vertex (0,0,0) and axis along z.

The profiles below are schematic:

```text
    Profile in y=0                 Profile in x=0

           z                             z
           ^                             ^
       \   |   /                  \      |      /
        \  |  /                     \    |    /
         \ | /                        \  |  /
---------- O ----------> x   ---------- O ----------> y
         / | \                        /  |  \
        /  |  \                     /    |    \
       /   |   \                  /      |      \

        z = ±2x                       z = ±y
```

The cone is narrower in the x-direction.
Unlike a circular cone, its horizontal sections
have unequal semiaxes.

### 7. Verification

For the ellipse, the endpoint (4,-2) satisfies
the original equation:

$$
4(4)^2+9(-2)^2-8(4)+36(-2)+4
=64+36-32-72+4
=0.
$$

For the second surface, at height z=2,
the predicted semiaxes are 1 and 2.

The points (1,0,2) and (0,2,2) satisfy

$$
4(1)^2+0^2=2^2,
$$

$$
4(0)^2+2^2=2^2.
$$

This confirms the different horizontal scales.