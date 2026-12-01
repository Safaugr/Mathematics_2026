# Exercise 14. Contrast: Intersection and Parallelism

## Question

From the point P=(0,0,1), two lines are drawn
with direction vectors

$$
v_1=(2,1,-1),
\qquad
v_2=(2,1,0).
$$

For each line, analyze its position relative to the plane z=0.

For the line that intersects the plane, find the intersection point.
For the other line, explain how to recognize parallelism
without solving an equation.

## Solution

### 1. Identify the plane normal

The plane z=0 has normal vector

$$
n=(0,0,1).
$$

A line's direction is parallel to the plane
exactly when its dot product with n is zero.

### 2. First line: one intersection point

The first line is

$$
L_1:(x,y,z)=(0,0,1)+t(2,1,-1).
$$

Its direction satisfies

$$
n\cdot v_1=-1.
$$

Since this is nonzero, the line is not parallel
to the plane and intersects it exactly once.

The coordinates are

$$
x=2t,\qquad y=t,\qquad z=1-t.
$$

At the intersection, z=0, so

$$
1-t=0,
\qquad
t=1.
$$

Therefore, the intersection point is

$$
Q=(2,1,0).
$$

### 3. Second line: parallel with no intersection

The second line is

$$
L_2:(x,y,z)=(0,0,1)+s(2,1,0).
$$

Its direction satisfies

$$
n\cdot v_2=0.
$$

Thus, its direction is parallel to the plane.

The direction vector has zero z-component,
so moving along the line never changes the z-coordinate.
Every point on the line has z=1.

Since the plane requires z=0, the line has no common points
with it. It is parallel to the plane and is not contained in it.

This can be recognized directly from the zero z-component
and the starting height, without solving for a parameter.

### 4. Verification

For the first line,

$$
P+v_1=(0,0,1)+(2,1,-1)=(2,1,0)=Q.
$$

The resulting point belongs to the line and satisfies z=0.

For the second line, a general point is

$$
(2s,s,1),
$$

whose third coordinate is always 1,
confirming that no intersection is possible.