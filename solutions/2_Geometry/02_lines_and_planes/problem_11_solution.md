# Exercise 11. Plane Containing a Line and a Point

## Question

Find the equation of the plane containing the line

$$
(x,y,z)=(1,0,2)+t(1,1,-1)
$$

and the point P=(0,2,1).

Check that both the entire line and the point
lie in the plane you obtain.

## Solution

### 1. Construct two directions in the plane

A point on the given line is

$$
A=(1,0,2),
$$

and its direction vector is

$$
v=(1,1,-1).
$$

A second vector in the required plane connects A to P:

$$
w=P-A=(0-1,2-0,1-2)=(-1,2,-1).
$$

### 2. Find a normal vector

Take the cross product:

$$
n=v\times w
=(1(-1)-(-1)2,\;
(-1)(-1)-1(-1),\;
1\cdot2-1(-1))
=(1,2,3).
$$

The cross product is nonzero, so v and w
are linearly independent. Therefore, the line
and the point determine a unique plane.

### 3. Write the plane equation

Using point A and normal n gives

$$
(1,2,3)\cdot(x-1,y,z-2)=0.
$$

Expanding,

$$
x-1+2y+3z-6=0.
$$

Thus, the required plane is

$$
x+2y+3z=7.
$$

### 4. Check the entire line

A general point on the line has coordinates

$$
x=1+t,\qquad y=t,\qquad z=2-t.
$$

Substituting into the plane equation gives

$$
(1+t)+2t+3(2-t)=7.
$$

This holds for every real t,
so the entire line lies in the plane.

### 5. Check the point P

For P=(0,2,1),

$$
0+2\cdot2+3\cdot1=7.
$$

Therefore, P also lies in the plane.

### 6. Verify the normal vector

The dot products with the two plane directions are

$$
n\cdot v=1+2-3=0,
$$

$$
n\cdot w=-1+4-3=0.
$$

Both are zero, confirming the normal direction
and the plane construction.