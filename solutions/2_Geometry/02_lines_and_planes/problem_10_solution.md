# Exercise 10. Projection of a Point onto a Plane

## Question

Find the orthogonal projection of P=(2,1,3)
onto the plane

$$
x+y+z=3,
$$

and then find the reflection of P across this plane.

Check that the midpoint of the segment joining the point
and its reflection lies on the plane.

## Solution

### 1. Identify the normal vector

The plane has normal vector

$$
n=(1,1,1).
$$

The orthogonal projection H is reached by moving from P
along the normal direction. Write

$$
H=P-\lambda n
=(2-\lambda,1-\lambda,3-\lambda).
$$

### 2. Require H to lie on the plane

Substitute these coordinates into the plane equation:

$$
(2-\lambda)+(1-\lambda)+(3-\lambda)=3.
$$

Therefore,

$$
6-3\lambda=3,
\qquad
\lambda=1.
$$

The orthogonal projection is

$$
H=(1,0,2).
$$

### 3. Verify the projection

First, H lies on the plane:

$$
1+0+2=3.
$$

Second, the displacement from H to P is

$$
P-H=(1,1,1)=n.
$$

It is parallel to the normal and therefore perpendicular
to the plane. These two conditions confirm the projection.

### 4. Find the reflected point

The projection H is the midpoint between P
and its reflection P'.

Thus,

$$
P'=2H-P.
$$

Substituting gives

$$
P'=2(1,0,2)-(2,1,3)
=(0,-1,1).
$$

### 5. Check the midpoint

The midpoint of P and P' is

$$
M=\frac{P+P'}{2}
=\left(\frac{2+0}{2},\frac{1-1}{2},\frac{3+1}{2}\right)
=(1,0,2).
$$

Since

$$
1+0+2=3,
$$

the midpoint lies on the plane and equals H.

### 6. Confirm the reflection geometry

The displacements from H are

$$
P-H=(1,1,1),
\qquad
P'-H=(-1,-1,-1).
$$

They are opposite vectors of equal length,
both perpendicular to the plane.

Therefore, the reflection is

$$
P'=(0,-1,1).
$$