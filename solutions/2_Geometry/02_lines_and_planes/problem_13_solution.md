# Exercise 13. Closest Point on a Plane

## Question

Find the point on the plane

$$
x+2y+2z=4
$$

closest to P=(3,0,0).

Give the distance and check that the segment joining
the two points is perpendicular to the plane.

## Solution

### 1. Use the normal direction

The plane has normal vector

$$
n=(1,2,2).
$$

The closest point Q lies on the perpendicular line
through P. Therefore, write

$$
Q=P+tn=(3+t,2t,2t).
$$

### 2. Require Q to lie on the plane

Substitute these coordinates into the plane equation:

$$
(3+t)+2(2t)+2(2t)=4.
$$

Simplifying gives

$$
3+9t=4,
\qquad
t=\frac19.
$$

Thus, the closest point is

$$
Q=\left(\frac{28}{9},\frac29,\frac29\right).
$$

### 3. Compute the distance

The displacement from P to Q is

$$
Q-P=\left(\frac19,\frac29,\frac29\right).
$$

Its length is

$$
d=\|Q-P\|
=\sqrt{\frac{1}{81}+\frac{4}{81}+\frac{4}{81}}
=\sqrt{\frac19}
=\frac13.
$$

### 4. Check membership and perpendicularity

Substituting Q into the plane equation gives

$$
\frac{28}{9}+2\cdot\frac29+2\cdot\frac29
=\frac{36}{9}
=4.
$$

Therefore, Q lies on the plane.

Also,

$$
Q-P=\frac19(1,2,2)=\frac19n.
$$

The displacement is parallel to the normal,
so the segment joining P and Q is perpendicular
to the plane.

### 5. Explain why Q is the closest point

For any other point R on the plane, the vector R-Q
lies in the plane and is perpendicular to P-Q.

By the Pythagorean theorem,

$$
\|P-R\|^2=\|P-Q\|^2+\|Q-R\|^2.
$$

The second term is nonnegative and is zero only when R=Q.
Thus, Q is the unique closest point.

### 6. Independent distance check

The point-to-plane distance formula gives

$$
d=\frac{|3+2\cdot0+2\cdot0-4|}{\sqrt{1^2+2^2+2^2}}
=\frac13.
$$

This agrees with the length calculated above.