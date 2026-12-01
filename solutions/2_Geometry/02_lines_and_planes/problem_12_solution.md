# Exercise 12. Intersection Line of Two Planes

## Question

Find a parametric equation of the line that is
the intersection of the planes

$$
x+y+z=3,\qquad x-y+z=1.
$$

Find its direction vector in two ways:
from the system of equations and from the cross product
of the normal vectors. Compare the results.

## Solution

### 1. Solve the plane equations together

Subtract the second equation from the first:

$$
(x+y+z)-(x-y+z)=3-1.
$$

This gives

$$
2y=2,
\qquad y=1.
$$

Substituting into either equation gives

$$
x+z=2.
$$

Choose z=t as a free parameter. Then

$$
x=2-t,\qquad y=1,\qquad z=t.
$$

Therefore, the intersection line is

$$
(x,y,z)=(2,1,0)+t(-1,0,1),
\qquad t\in\mathbb{R}.
$$

### 2. Read the direction from the parametrization

Increasing t by one changes the coordinates by

$$
d=(-1,0,1).
$$

Thus, d is a direction vector of the intersection line.

### 3. Use the cross product of the normals

The plane normals are

$$
n_1=(1,1,1),
\qquad
n_2=(1,-1,1).
$$

A direction along both planes must be perpendicular
to both normals. Their cross product gives

$$
n_1\times n_2
=(1\cdot1-1(-1),\;
1\cdot1-1\cdot1,\;
1(-1)-1\cdot1)
=(2,0,-2).
$$

The result is nonzero, confirming that the normals
are not parallel.

### 4. Compare the directions

The two direction vectors satisfy

$$
(2,0,-2)=-2(-1,0,1).
$$

They are nonzero scalar multiples, so they describe
the same line direction with opposite orientations.

Both methods therefore agree.

### 5. Verify the entire line

For a general point (2-t,1,t), the first plane equation gives

$$
(2-t)+1+t=3.
$$

The second gives

$$
(2-t)-1+t=1.
$$

Both hold for every real t.

Conversely, solving the two plane equations forced
y=1 and x+z=2, so every common point is included
in the parametrization.

The direction also satisfies

$$
n_1\cdot d=-1+0+1=0,
$$

$$
n_2\cdot d=-1+0+1=0.
$$

This confirms that the line lies in both planes.