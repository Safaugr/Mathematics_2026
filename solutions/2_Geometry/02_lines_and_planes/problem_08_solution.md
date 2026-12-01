# Exercise 8. Intersection Point of a Line and a Plane

## Question

Find the intersection point of

$$
(x,y,z)=(1,0,2)+t(1,2,-1)
$$

with the plane

$$
x+y+z=4.
$$

Check the result by substituting it into both descriptions.

## Solution

### 1. Write the line in coordinate form

The parametric equation gives

$$
x=1+t,\qquad y=2t,\qquad z=2-t.
$$

At the intersection, these coordinates must also
satisfy the plane equation.

### 2. Substitute into the plane equation

$$
(1+t)+2t+(2-t)=4.
$$

Collecting terms gives

$$
3+2t=4,
\qquad
t=\frac12.
$$

There is exactly one parameter value,
so the intersection is a single point.

### 3. Find the intersection coordinates

Substitute t=1/2 into the line:

$$
x=1+\frac12=\frac32,
$$

$$
y=2\cdot\frac12=1,
$$

$$
z=2-\frac12=\frac32.
$$

Therefore, the intersection point is

$$
P=\left(\frac32,1,\frac32\right).
$$

### 4. Check membership in the plane

$$
\frac32+1+\frac32=4.
$$

Thus, P satisfies the plane equation.

### 5. Check membership in the line

The displacement from the line's given point to P is

$$
P-(1,0,2)
=\left(\frac12,1,-\frac12\right)
=\frac12(1,2,-1).
$$

This is the direction vector multiplied by t=1/2,
so P also belongs to the line.

### 6. Confirm uniqueness geometrically

The plane has normal n=(1,1,1),
and the line has direction v=(1,2,-1).

Their dot product is

$$
n\cdot v=1+2-1=2.
$$

Since it is nonzero, the line is not parallel to the plane
and has exactly one intersection point.