# Exercise 2. A Line in Space

## Question

Given

$$
L:(x,y,z)=(2,-1,3)+t(1,2,-2),
\qquad t\in\mathbb{R},
$$

state a point on the line and its direction vector,
check whether P=(4,3,-1) lies on L,
and find the point corresponding to t=-1.

## Solution

### 1. Identify a point and the direction vector

The parametric equation has the form
a fixed point plus a scalar multiple of a direction vector.

Taking t=0 gives the point

$$
A=(2,-1,3).
$$

The direction vector is

$$
v=(1,2,-2).
$$

In coordinate form, the line is

$$
\begin{cases}
x=2+t, \\
y=-1+2t, \\
z=3-2t. \\
\end{cases}
$$

### 2. Check whether P lies on the line

A point lies on L if one common value of t
satisfies all three coordinate equations.

From the x-coordinate of P,

$$
4=2+t,
\qquad t=2.
$$

Check the remaining coordinates with the same value:

$$
y=-1+2\cdot2=3,
$$

$$
z=3-2\cdot2=-1.
$$

All three coordinates agree with P.
Therefore, P lies on L.

### 3. Find the point for t=-1

Substitute t=-1 into the parametric equation:

$$
(x,y,z)
=(2,-1,3)-(1,2,-2)
=(1,-3,5).
$$

Thus, the required point is

$$
Q=(1,-3,5).
$$

### 4. Verification using displacement vectors

For P,

$$
P-A=(4-2,3-(-1),-1-3)
=(2,4,-4)
=2v.
$$

For Q,

$$
Q-A=(1-2,-3-(-1),5-3)
=(-1,-2,2)
=-v.
$$

Both displacements are multiples of the direction vector,
confirming the parameter values and line membership.