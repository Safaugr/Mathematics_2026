# Exercise 2. Distance as the Length of a Vector

## Question

The points are A=(1,2,3) and B=(4,-2,6).

1. Construct the vector from A to B.
2. Compute its length.
3. Compute the distance between the points using
   the coordinate formula.
4. Explain why both calculations give the same result.

## Solution

### 1. Construct the displacement vector

Subtract the coordinates of A from those of B:

$$
\overrightarrow{AB}
=(4-1,-2-2,6-3)
=(3,-4,3).
$$

### 2. Compute the vector length

The length of a vector (x,y,z) is the square root
of the sum of the squares of its coordinates.

Therefore,

$$
\|\overrightarrow{AB}\|
=\sqrt{3^2+(-4)^2+3^2}
=\sqrt{9+16+9}
=\sqrt{34}.
$$

### 3. Use the coordinate distance formula

The distance between A and B is

$$
d(A,B)
=\sqrt{(4-1)^2+(-2-2)^2+(6-3)^2}
=\sqrt{9+16+9}
=\sqrt{34}.
$$

### 4. Explain why the results agree

The vector from A to B records the displacement
between the two points.

Its coordinates are exactly the coordinate differences
used in the distance formula. Consequently, the distance
between the points is the length of their displacement vector:

$$
d(A,B)=\|\overrightarrow{AB}\|=\sqrt{34}.
$$

### 5. Verification

Adding the displacement to A recovers B:

$$
(1,2,3)+(3,-4,3)=(4,-2,6).
$$

Reversing the direction gives

$$
\overrightarrow{BA}=(-3,4,-3).
$$

Its length is also sqrt(34), confirming that
distance is independent of the direction of travel.