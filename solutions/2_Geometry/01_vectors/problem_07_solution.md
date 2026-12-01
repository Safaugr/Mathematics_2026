# Exercise 7. Linear Dependence Without Heavy Computation

## Question

Given

$$
u=(1,2,3),\qquad v=(2,4,6),\qquad w=(0,1,1),
$$

identify a specific relation between u and v,
decide whether the three vectors can be linearly independent,
and explain why no long calculation is needed.

## Solution

### 1. Identify the relation

Each coordinate of v is twice the corresponding coordinate of u:

$$
v=2u.
$$

Thus, u and v point in the same direction,
and v has twice the length of u.

### 2. Determine linear dependence

Rearranging the relation gives

$$
2u-v+0w=0.
$$

The coefficients 2, -1, and 0 are not all zero.
This is a nontrivial linear relation among the three vectors.

Therefore, u, v, and w are linearly dependent.
They cannot be linearly independent.

### 3. Why no long calculation is needed

The dependence between u and v is visible directly
from their coordinates.

Adding a third vector cannot remove an existing
nontrivial relation: its coefficient can simply be zero.
Therefore, no determinant calculation or elimination
is needed.

### 4. Verification

$$
2(1,2,3)-(2,4,6)+0(0,1,1)
=(2,4,6)-(2,4,6)
=(0,0,0).
$$

This confirms the nontrivial relation.