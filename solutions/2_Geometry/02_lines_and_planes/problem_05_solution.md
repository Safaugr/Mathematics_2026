# Exercise 5. Relative Position of Two Lines

## Question

Analyze the position of

$$
L_1:(x,y,z)=(1,1,0)+t(1,2,1),
$$

$$
L_2:(x,y,z)=(2,0,1)+s(0,1,-1).
$$

If they intersect, give the intersection point.
If not, determine whether they are parallel or skew.
Justify the classification.

## Solution

### 1. Compare the direction vectors

The direction vectors are

$$
v_1=(1,2,1),
\qquad
v_2=(0,1,-1).
$$

They are not scalar multiples.

Indeed, if v_2=k v_1, the first coordinate would require
k=0, but the second coordinate would then incorrectly give 1=0.

Therefore, the lines are not parallel.

### 2. Test whether the lines intersect

An intersection requires one pair of parameters t and s
to satisfy all three coordinate equations:

$$
\begin{cases}
1+t=2, \\
1+2t=s, \\
t=1-s. \\
\end{cases}
$$

The first equation gives t=1.
The second then gives s=3.

However, the third equation would require

$$
1=1-3=-2,
$$

which is impossible.

Thus, there is no intersection point.

### 3. Classify the lines

The lines are not parallel and do not intersect.

In three-dimensional space, such lines are skew.
Therefore, L_1 and L_2 are skew lines.

### 4. Independent verification

Take the points

$$
P_1=(1,1,0),
\qquad
P_2=(2,0,1).
$$

Their displacement is

$$
P_2-P_1=(1,-1,1).
$$

A normal to the two line directions is

$$
v_1\times v_2
=(2(-1)-1\cdot1,\;
1\cdot0-1(-1),\;
1\cdot1-2\cdot0)
=(-3,1,1).
$$

Now compute

$$
(P_2-P_1)\cdot(v_1\times v_2)
=(1,-1,1)\cdot(-3,1,1)
=-3-1+1
=-3.
$$

This is nonzero, so the two lines are not coplanar,
independently confirming that they are skew.