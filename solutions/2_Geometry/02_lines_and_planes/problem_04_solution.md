# Exercise 4. Plane Through Three Points

## Question

Find the equation of the plane through

$$
A=(1,0,0),\qquad B=(0,1,0),\qquad C=(0,0,1).
$$

First construct two vectors lying in the plane,
and then use the cross product.
Check the resulting equation on all three points.

## Solution

### 1. Construct two vectors in the plane

Subtract the coordinates of A from B and C:

$$
\overrightarrow{AB}=(-1,1,0),
\qquad
\overrightarrow{AC}=(-1,0,1).
$$

### 2. Compute a normal vector

The cross product is perpendicular to both vectors:

$$
n=\overrightarrow{AB}\times\overrightarrow{AC}
=(1\cdot1-0\cdot0,\;
0(-1)-(-1)\cdot1,\;
(-1)\cdot0-1(-1))
=(1,1,1).
$$

Since the cross product is nonzero,
the vectors are not parallel.
Thus, the three points determine a unique plane.

### 3. Write the plane equation

Using point A and normal n, the point-normal equation is

$$
(1,1,1)\cdot(x-1,y,z)=0.
$$

Expanding gives

$$
x-1+y+z=0.
$$

Therefore, the plane equation is

$$
x+y+z=1.
$$

### 4. Verify all three points

For A=(1,0,0),

$$
1+0+0=1.
$$

For B=(0,1,0),

$$
0+1+0=1.
$$

For C=(0,0,1),

$$
0+0+1=1.
$$

All three points satisfy the plane equation.

### 5. Check the normal direction

The dot products with the two plane directions are

$$
n\cdot\overrightarrow{AB}=-1+1+0=0,
$$

$$
n\cdot\overrightarrow{AC}=-1+0+1=0.
$$

This confirms that n is perpendicular to the plane.