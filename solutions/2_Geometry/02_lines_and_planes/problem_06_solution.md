# Exercise 6. Angle Between Planes

## Question

Given

$$
\Pi_1:x+y+z=1,
\qquad
\Pi_2:x-y=2,
$$

first use the normal vectors to decide whether
the planes are parallel.

If not, compute the angle between them and explain
why the normal vectors alone are enough
for this calculation.

## Solution

### 1. Identify the normal vectors

The coefficients of x, y, and z give the normals:

$$
n_1=(1,1,1),
\qquad
n_2=(1,-1,0).
$$

The normal vectors are not scalar multiples,
so the planes are not parallel.

For example, the third coordinate of n_2 is zero,
while its first coordinate is nonzero.
No scalar multiple of n_1 has this property.

### 2. Compute the angle

The angle between two planes is taken to be
the smaller angle between their normal directions.

Therefore,

$$
\cos\theta
=\frac{|n_1\cdot n_2|}{\|n_1\|\|n_2\|}.
$$

The dot product is

$$
n_1\cdot n_2
=1\cdot1+1(-1)+1\cdot0
=0.
$$

The lengths are

$$
\|n_1\|=\sqrt3,
\qquad
\|n_2\|=\sqrt2.
$$

Thus,

$$
\cos\theta=\frac{0}{\sqrt3\sqrt2}=0,
$$

so

$$
\theta=\frac{\pi}{2}=90^\circ.
$$

The planes are perpendicular.

### 3. Why the normals are sufficient

A normal vector determines the orientation of a plane.
Changing the constant on the right-hand side
moves the plane without changing its orientation.

Consequently, the angle depends only on the normal directions,
not on the positions of the planes.

The absolute value in the formula makes the answer
independent of which orientation is chosen for each normal.

### 4. Verification

The cross product of the normals is

$$
n_1\times n_2=(1,1,-2).
$$

It is nonzero, confirming that the normals are not parallel.
Also, their zero dot product confirms perpendicularity.

Therefore, the angle between the planes is 90 degrees.