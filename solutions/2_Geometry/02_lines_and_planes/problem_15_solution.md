# Exercise 15. Complete Classification of a Line Relative to a Plane

## Question

Let

$$
L:p+tv,
\qquad
\Pi:n\cdot x=d.
$$

State the conditions distinguishing the three cases:

1. One intersection point.
2. Parallel with no common points.
3. The line contained in the plane.

Illustrate each case with your own simple numerical example.

## Solution

### 1. Derive the classification criterion

Assume v and n are nonzero, so they define
a line direction and a plane normal.

A point on the line belongs to the plane exactly when

$$
n\cdot(p+tv)=d.
$$

Expanding gives

$$
n\cdot p+t(n\cdot v)=d.
$$

The number of intersection points depends
on whether the coefficient of t is zero.

### 2. Exactly one intersection point

If

$$
n\cdot v\ne0,
$$

there is exactly one parameter value:

$$
t=\frac{d-n\cdot p}{n\cdot v}.
$$

Therefore, the line intersects the plane at exactly one point.

For example, take the plane z=0 and the line

$$
L_1:(x,y,z)=(0,0,1)+t(0,0,-1).
$$

Here,

$$
n=(0,0,1),
\qquad
n\cdot v=-1.
$$

The plane condition is 1-t=0, giving t=1.
The unique intersection point is (0,0,0).

### 3. Parallel with no common points

If

$$
n\cdot v=0,
\qquad
n\cdot p\ne d,
$$

the parameter disappears from the plane condition,
leaving a false equality.

Thus, the line is parallel to the plane
and has no common points with it.

For example, take the plane z=0 and the line

$$
L_2:(x,y,z)=(0,0,1)+t(1,0,0).
$$

The direction satisfies n dot v=0,
but the starting point has n dot p=1, while d=0.

Every point on the line is (t,0,1),
so no point satisfies z=0.

### 4. Line contained in the plane

If

$$
n\cdot v=0,
\qquad
n\cdot p=d,
$$

the plane condition holds for every real t.

Therefore, the entire line lies in the plane,
and there are infinitely many common points.

For example, take the plane z=0 and the line

$$
L_3:(x,y,z)=(0,0,0)+t(1,1,0).
$$

Here, both n dot v and n dot p are zero.
Every point is (t,t,0), which satisfies z=0.

### 5. Summary

| Condition | Position |
|---|---|
| The dot product of n and v is nonzero | One intersection point |
| The dot product is zero and p is outside the plane | Parallel with no common points |
| The dot product is zero and p lies in the plane | Entire line contained in the plane |

The direction test alone distinguishes a transverse line
from a direction parallel to the plane.
When the direction is parallel, checking one point
distinguishes containment from no intersection.