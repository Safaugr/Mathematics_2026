# Exercise 9. Distances

## Question

Compute:

1. The distance from P=(2,3) to the line 3x+4y-10=0.
2. The distance from Q=(2,-1,3) to the plane 2x-2y+z-4=0.

Compare the two formulas and explain their common connection
with the normal direction.

## Solution

### 1. Distance from P to the line

For a line ax+by+c=0, the distance from (x_0,y_0) is

$$
d=\frac{|ax_0+by_0+c|}{\sqrt{a^2+b^2}}.
$$

Substituting the given point and coefficients gives

$$
d_P
=\frac{|3\cdot2+4\cdot3-10|}{\sqrt{3^2+4^2}}
=\frac{|8|}{5}
=\frac85.
$$

### 2. Distance from Q to the plane

For a plane ax+by+cz+d=0, the distance from
(x_0,y_0,z_0) is

$$
d=\frac{|ax_0+by_0+cz_0+d|}{\sqrt{a^2+b^2+c^2}}.
$$

Therefore,

$$
d_Q
=\frac{|2\cdot2-2(-1)+3-4|}{\sqrt{2^2+(-2)^2+1^2}}
=\frac{|5|}{3}
=\frac53.
$$

### 3. Compare the formulas

Both formulas measure the displacement perpendicular
to the line or plane.

The normal vectors are

$$
n_P=(3,4),
\qquad
n_Q=(2,-2,1).
$$

The numerator measures the point's signed deviation
from the equation. Dividing by the normal's length
converts this into perpendicular distance.

The absolute value makes the distance nonnegative,
regardless of which side contains the point.

Thus, the formulas express the same projection principle
in two and three dimensions.

### 4. Verify the distance to the line

The perpendicular foot is found by moving from P
along the normal direction:

$$
H=P-\frac{8}{25}(3,4)
=\left(\frac{26}{25},\frac{43}{25}\right).
$$

It lies on the line because

$$
3\cdot\frac{26}{25}
+4\cdot\frac{43}{25}-10
=0.
$$

Also,

$$
\|P-H\|
=\left\|\frac{8}{25}(3,4)\right\|
=\frac{8}{25}\cdot5
=\frac85.
$$

### 5. Verify the distance to the plane

The perpendicular foot is

$$
K=Q-\frac59(2,-2,1)
=\left(\frac89,\frac19,\frac{22}{9}\right).
$$

It satisfies the plane equation:

$$
2\cdot\frac89-2\cdot\frac19+\frac{22}{9}-4
=0.
$$

The displacement is parallel to the normal, and its length is

$$
\|Q-K\|
=\left\|\frac59(2,-2,1)\right\|
=\frac59\cdot3
=\frac53.
$$

Both checks agree with the distance formulas.