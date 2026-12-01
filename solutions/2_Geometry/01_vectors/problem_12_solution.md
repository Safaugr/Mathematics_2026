# Exercise 12. A Normal Vector to a Plane

## Question

Given A=(1,0,2), B=(2,1,0), and C=(0,3,1),
construct two vectors lying in the plane.

Find a vector perpendicular to both and check
the perpendicularity using dot products.

## Solution

### 1. Construct two vectors in the plane

Use the displacement vectors from A to B and from A to C:

$$
\overrightarrow{AB}
=(2-1,1-0,0-2)
=(1,1,-2),
$$

$$
\overrightarrow{AC}
=(0-1,3-0,1-2)
=(-1,3,-1).
$$

Both connect points of the plane, so they lie in it.

### 2. Find a normal vector

The cross product is perpendicular to both input vectors:

$$
n=\overrightarrow{AB}\times\overrightarrow{AC}.
$$

Compute its coordinates:

$$
n=
(1(-1)-(-2)3,\;
(-2)(-1)-1(-1),\;
1\cdot3-1(-1))
=(5,3,4).
$$

Since the cross product is nonzero, the two side vectors
are not parallel. They determine the plane,
and n is a normal vector to it.

### 3. Check perpendicularity to AB

$$
n\cdot\overrightarrow{AB}
=(5,3,4)\cdot(1,1,-2)
=5+3-8
=0.
$$

### 4. Check perpendicularity to AC

$$
n\cdot\overrightarrow{AC}
=(5,3,4)\cdot(-1,3,-1)
=-5+9-4
=0.
$$

Both dot products are zero, confirming that

$$
n=(5,3,4)
$$

is perpendicular to both vectors and therefore normal
to the plane through A, B, and C.

Any nonzero scalar multiple of n is also a valid normal vector.