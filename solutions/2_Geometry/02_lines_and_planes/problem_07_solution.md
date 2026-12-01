# Exercise 7. A Line Relative to a Plane

## Question

For

$$
L:(x,y,z)=(1,1,0)+t(1,-1,0),
$$

and

$$
\Pi:x+y+z=2,
$$

determine whether the line intersects the plane at one point,
is parallel to it, or lies in it.

Explain the role of the dot product of the direction vector
and the normal vector.

## Solution

### 1. Identify the direction and normal vectors

The direction vector of the line is

$$
v=(1,-1,0).
$$

The normal vector of the plane is

$$
n=(1,1,1).
$$

Their dot product is

$$
n\cdot v=1\cdot1+1(-1)+1\cdot0=0.
$$

Thus, the line's direction is parallel to the plane.
The line either lies entirely in the plane
or is parallel with no common points.

### 2. Check a point on the line

The point P=(1,1,0) belongs to L.

Substituting it into the plane equation gives

$$
1+1+0=2.
$$

Therefore, P also lies in the plane.

Since the line starts in the plane and its direction
is parallel to the plane, the entire line lies in the plane.

### 3. Verify for every parameter value

The coordinates of a general point on L are

$$
x=1+t,\qquad y=1-t,\qquad z=0.
$$

Substitution gives

$$
x+y+z=(1+t)+(1-t)+0=2.
$$

This holds for every real t.
Hence, every point of L belongs to the plane.

### 4. Explain the general criterion

For a line written as P+tv and a plane n dot X=d,
substitution gives

$$
n\cdot P+t(n\cdot v)=d.
$$

If the dot product of n and v is nonzero,
there is exactly one value of t and one intersection point.

If the dot product is zero, the parameter term disappears.
The line then lies in the plane when n dot P=d;
otherwise, it is parallel with no common points.

Here, both conditions for containment hold:

$$
n\cdot v=0,
\qquad
n\cdot P=2.
$$

Therefore, L lies entirely in the plane.