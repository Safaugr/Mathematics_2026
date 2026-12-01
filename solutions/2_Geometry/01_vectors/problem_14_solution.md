# Exercise 14. Closest Point on a Line

## Question

Given a point P=(4,1) and a line through the origin
with direction v=(1,2), use projection to find:

1. The closest point on the line.
2. The distance from P to the line.
3. Verify that the vector joining the closest point
   to P is perpendicular to the direction of the line.

## Solution

### 1. Find the closest point using projection

Since the line passes through the origin,
the position vector of the closest point Q
is the projection of P onto v:

$$
Q=\frac{P\cdot v}{v\cdot v}v.
$$

Compute the dot products:

$$
P\cdot v=4\cdot1+1\cdot2=6,
\qquad
v\cdot v=1^2+2^2=5.
$$

Therefore,

$$
Q=\frac65(1,2)
=\left(\frac65,\frac{12}{5}\right).
$$

This point lies on the line because its position vector
is a scalar multiple of v.

### 2. Compute the distance

The vector from Q to P is

$$
P-Q
=\left(4-\frac65,1-\frac{12}{5}\right)
=\left(\frac{14}{5},-\frac75\right).
$$

The distance is its length:

$$
d=\|P-Q\|
=\sqrt{\left(\frac{14}{5}\right)^2
+\left(-\frac75\right)^2}
=\frac{\sqrt{245}}5
=\frac{7\sqrt5}{5}.
$$

### 3. Verify perpendicularity

$$
(P-Q)\cdot v
=\frac{14}{5}\cdot1-\frac75\cdot2
=0.
$$

Thus, the segment joining Q to P
is perpendicular to the line.

### 4. Explain why Q is the closest point

For any other point R on the line, Q-R is parallel to v
and therefore perpendicular to P-Q.

By the Pythagorean theorem,

$$
\|P-R\|^2=\|P-Q\|^2+\|Q-R\|^2.
$$

The second term is nonnegative and equals zero only when R=Q.
Therefore, Q uniquely minimizes the distance to P.

### Conclusion

The closest point is

$$
Q=\left(\frac65,\frac{12}{5}\right),
$$

and the distance is

$$
d=\frac{7\sqrt5}{5}.
$$