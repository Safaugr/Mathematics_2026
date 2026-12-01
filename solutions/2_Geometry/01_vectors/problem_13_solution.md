# Exercise 13. Do Four Points Lie in One Plane?

## Question

Given

$$
A=(0,0,0),\qquad B=(1,2,0),\qquad
C=(0,1,1),\qquad D=(2,5,1),
$$

1. Construct the vectors from A to B and from A to C.
2. Find their cross product n.
3. Construct the vector from A to D and check
   whether its dot product with n is zero.
4. Decide whether D lies in the plane determined
   by A, B, C, and justify the criterion.

## Solution

### 1. Construct two vectors in the plane

Subtract the coordinates of A:

$$
\overrightarrow{AB}=(1,2,0),
\qquad
\overrightarrow{AC}=(0,1,1).
$$

### 2. Find a normal vector

Compute the cross product:

$$
n=\overrightarrow{AB}\times\overrightarrow{AC}
=(2\cdot1-0\cdot1,\;
0\cdot0-1\cdot1,\;
1\cdot1-2\cdot0)
=(2,-1,1).
$$

Since n is nonzero, the two vectors are not parallel,
so A, B, and C determine a unique plane.

The cross product is perpendicular to both vectors,
making n a normal vector to that plane.

### 3. Test the fourth point

The displacement from A to D is

$$
\overrightarrow{AD}=(2,5,1).
$$

Its dot product with the normal is

$$
\overrightarrow{AD}\cdot n
=2\cdot2+5(-1)+1\cdot1
=4-5+1
=0.
$$

Therefore, D lies in the plane through A, B, and C.
All four points are coplanar.

### 4. Explain the criterion

The plane through A with nonzero normal n consists
of exactly the points P satisfying

$$
(P-A)\cdot n=0.
$$

This condition means that the displacement from A to P
is perpendicular to the normal and therefore lies
in a direction parallel to the plane.

Since the plane passes through A, the condition
places P in the plane itself.

### 5. Independent verification

The displacement to D is a linear combination
of the two vectors in the plane:

$$
2\overrightarrow{AB}+\overrightarrow{AC}
=2(1,2,0)+(0,1,1)
=(2,5,1)
=\overrightarrow{AD}.
$$

This independently confirms that D lies in the same plane.