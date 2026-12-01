# Exercise 6. Projection and Perpendicular Component

## Question

Find the projection of u=(4,2) onto the direction v=(1,1).

Then compute

$$
r=u-\mathrm{proj}_v\,u
$$

and verify that

$$
r\cdot v=0.
$$

Explain this result geometrically.

## Solution

### 1. Compute the projection

For a nonzero vector v, the vector projection is

$$
\mathrm{proj}_v\,u
=\frac{u\cdot v}{v\cdot v}v.
$$

Here,

$$
u\cdot v=4\cdot1+2\cdot1=6,
$$

$$
v\cdot v=1^2+1^2=2.
$$

Therefore,

$$
\mathrm{proj}_v\,u
=\frac62(1,1)
=3(1,1)
=(3,3).
$$

### 2. Compute the remaining component

Subtract the projection from u:

$$
r=(4,2)-(3,3)=(1,-1).
$$

### 3. Verify perpendicularity

$$
r\cdot v
=1\cdot1+(-1)\cdot1
=0.
$$

Thus, r is perpendicular to v.

The components also reconstruct the original vector:

$$
(3,3)+(1,-1)=(4,2)=u.
$$

### 4. Geometric interpretation

The projection (3,3) is the component of u parallel to v.
The remaining component (1,-1) is perpendicular to v.

Therefore, the calculation decomposes u into
a parallel component and a perpendicular component.

If u and v start at the origin, the projection is
the point on the line in direction v reached by
dropping a perpendicular from the endpoint of u.