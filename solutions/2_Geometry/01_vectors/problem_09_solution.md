# Exercise 9. Cross Product as a Perpendicular Direction

## Question

For u=(1,2,0) and v=(0,1,3), compute the cross product u times v.

Use dot products to check perpendicularity to both vectors,
compute the cross product in the reverse order,
and compare the results.

## Solution

### 1. Compute the cross product

For vectors in three dimensions, use

$$
u\times v=
(u_2v_3-u_3v_2,\;
u_3v_1-u_1v_3,\;
u_1v_2-u_2v_1).
$$

Substituting the coordinates gives

$$
u\times v
=(2\cdot3-0\cdot1,\;
0\cdot0-1\cdot3,\;
1\cdot1-2\cdot0)
=(6,-3,1).
$$

### 2. Check perpendicularity to u

$$
(6,-3,1)\cdot(1,2,0)
=6-6+0
=0.
$$

Thus, the cross product is perpendicular to u.

### 3. Check perpendicularity to v

$$
(6,-3,1)\cdot(0,1,3)
=0-3+3
=0.
$$

Thus, the cross product is also perpendicular to v.
Since it is nonzero, it provides a normal direction
to the plane spanned by u and v.

### 4. Reverse the order

Compute directly:

$$
v\times u
=(1\cdot0-3\cdot2,\;
3\cdot1-0\cdot0,\;
0\cdot2-1\cdot1)
=(-6,3,-1).
$$

Therefore,

$$
v\times u=-(u\times v).
$$

The results have the same length and opposite orientations.
Both are perpendicular to the same plane.

This demonstrates that the cross product is anticommutative:
reversing the order changes its sign.