# Exercise 14. Cone and Cylinder

## Question

Compare

$$
x^2+y^2=z^2
$$

and

$$
x^2+y^2=4.
$$

For each surface, describe the cross-sections
z=c, x=0, and y=0, and make a sketch.

Explain why the radius of the horizontal cross-section
depends on z in the first case but is constant in the second.

## Solution

### 1. Cone: x^2+y^2=z^2

The surface is a circular double cone with vertex (0,0,0)
and axis along the z-axis.

#### Horizontal sections z=c

Substitution gives

$$
x^2+y^2=c^2.
$$

For c different from zero, this is a circle
centered at (0,0,c), with radius

$$
r=|c|.
$$

At c=0, the section is the single point (0,0,0).

Thus, the radius increases with the absolute height
above or below the vertex.

#### Section x=0

The equation becomes

$$
y^2=z^2.
$$

Therefore, the section consists of two intersecting lines:

$$
y=z,\qquad y=-z,
$$

in the yz-plane.

#### Section y=0

Similarly,

$$
x^2=z^2,
$$

giving the two intersecting lines

$$
x=z,\qquad x=-z,
$$

in the xz-plane.

### 2. Cylinder: x^2+y^2=4

The surface is a circular cylinder with radius 2
and axis along the z-axis.

#### Horizontal sections z=c

The equation remains

$$
x^2+y^2=4.
$$

For every real c, the section is a circle
centered at (0,0,c), with radius 2.

#### Section x=0

The equation becomes

$$
y^2=4,
\qquad y=\pm2.
$$

The section consists of two parallel lines
in the yz-plane. Their points are

$$
(0,2,z),\qquad (0,-2,z),
\qquad z\in\mathbb{R}.
$$

#### Section y=0

The equation becomes

$$
x^2=4,
\qquad x=\pm2.
$$

The section consists of two parallel lines
in the xz-plane:

$$
(2,0,z),\qquad (-2,0,z),
\qquad z\in\mathbb{R}.
$$

### 3. Qualitative sketches

The sketches show profiles in the plane y=0.
Rotating each profile around the z-axis produces
the corresponding surface.

```text
          Double cone                  Cylinder

               z                           z
               ^                           ^
      \        |        /           |      |      |
        \      |      /             |      |      |
          \    |    /               |      |      |
            \  |  /                |      |      |
-------------- O ------------> x --|------O------|----> x
            /  |  \                |      |      |
          /    |    \               |      |      |
        /      |      \             |      |      |
      /        |        \           |      |      |
```

The cone narrows to a vertex and widens in both z-directions.
The cylinder has the same width at every height.
The sketches are schematic and not drawn to scale.

### 4. Explain the difference in radius

For the cone, the equation directly relates
horizontal distance from the z-axis to height:

$$
\sqrt{x^2+y^2}=|z|.
$$

Therefore, changing the height changes the section radius.

The cylinder equation does not contain z:

$$
\sqrt{x^2+y^2}=2.
$$

Its horizontal distance from the z-axis is always 2,
regardless of height.

### 5. Verification

For the cone, at z=3 the section has radius 3.
The point (3,0,3) satisfies

$$
3^2+0^2=3^2.
$$

For the cylinder, (2,0,c) lies on the surface
for every real c, because

$$
2^2+0^2=4.
$$

These checks confirm the variable cone radius
and constant cylinder radius.