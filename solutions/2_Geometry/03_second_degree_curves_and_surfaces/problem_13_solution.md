# Exercise 13. Intersection of a Sphere and a Plane

## Question

Given the sphere

$$
x^2+y^2+z^2=25
$$

and the plane z=3, find the equation of the intersection
curve and its radius.

Then describe what happens for z=c depending on c.

## Solution

### 1. Identify the sphere

The sphere is centered at (0,0,0) and has radius 5.

To find its intersection with z=3,
substitute this value into the sphere equation:

$$
x^2+y^2+3^2=25.
$$

Therefore,

$$
x^2+y^2=16.
$$

### 2. Describe the intersection curve

The intersection is the circle described by

$$
\begin{cases}
x^2+y^2=16, \\
z=3. \\
\end{cases}
$$

Its center and radius are

$$
C=(0,0,3),
\qquad
r=4.
$$

Both equations are needed to describe the circle in space:
the first determines its shape, while the second
specifies the plane containing it.

### 3. General horizontal section z=c

Substitution gives

$$
x^2+y^2=25-c^2.
$$

The type of intersection depends on the sign
of the right-hand side.

#### Case 1: |c|<5

The right-hand side is positive.
The section is a circle centered at (0,0,c), with radius

$$
r(c)=\sqrt{25-c^2}.
$$

The largest circle occurs at c=0 and has radius 5.
The circles shrink as |c| increases toward 5.

Sections at c and -c have the same radius.

#### Case 2: |c|=5

The right-hand side is zero, forcing x=y=0.

The intersection is a single point:
(0,0,5) for c=5, or (0,0,-5) for c=-5.

These planes are tangent to the sphere.

#### Case 3: |c|>5

The right-hand side is negative.
Since x squared plus y squared cannot be negative,
there are no real intersection points.

### 4. Verification

For the section z=3, take P=(4,0,3).

It satisfies the plane equation and the sphere equation:

$$
4^2+0^2+3^2=16+9=25.
$$

Its distance from the circle center is

$$
\|P-C\|=\|(4,0,0)\|=4,
$$

confirming the radius.

Geometrically, the sphere radius, section radius,
and distance from the origin to the section plane satisfy

$$
r(c)^2+c^2=25,
$$

which also gives the stated radius formula.