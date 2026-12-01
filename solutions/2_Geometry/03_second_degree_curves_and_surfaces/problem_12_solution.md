# Exercise 12. Recognizing a Surface from Cross-Sections

## Question

A certain surface has the following properties:

- The cross-section z=0 is a point.
- For z>0, the horizontal cross-sections are circles
  with increasing radius.
- Vertical cross-sections through the z-axis are parabolas.

Propose a simple equation for such a surface
and justify your choice.

## Solution

### 1. Propose an equation

A simple choice is

$$
z=x^2+y^2.
$$

This is an upward-opening elliptic paraboloid.
We check each required property.

### 2. Cross-section at z=0

Substituting z=0 gives

$$
x^2+y^2=0.
$$

For real coordinates, both squares are nonnegative.
Their sum is zero only when x=0 and y=0.

Therefore, the section consists of exactly one point:

$$
(0,0,0).
$$

### 3. Horizontal cross-sections above the origin

At a fixed height z=c>0, the equation becomes

$$
x^2+y^2=c.
$$

This is a circle centered at (0,0,c), with radius

$$
r=\sqrt c.
$$

The radius increases as c increases,
matching the second requirement.

### 4. Vertical cross-sections through the z-axis

Any vertical plane through the z-axis can be parametrized by

$$
x=s\cos\theta,
\qquad
y=s\sin\theta,
$$

where theta is fixed and s measures signed distance
along a horizontal direction in that plane.

Substitute into the surface equation:

$$
z=s^2\cos^2\theta+s^2\sin^2\theta
=s^2.
$$

Thus, every such vertical section is an upward-opening
parabola with vertex at the origin.

For example, the planes y=0 and x=0 give
z=x^2 and z=y^2, respectively.

### 5. Conclusion

The equation z=x^2+y^2 satisfies all three properties:

- A single point at height zero.
- Expanding circular sections at positive heights.
- Parabolic sections in every vertical plane through the z-axis.

The description does not specify a unique scale.
For example,

$$
z=k(x^2+y^2),
\qquad k>0,
$$

also has these qualitative properties.
Choosing k=1 gives the simplest example.