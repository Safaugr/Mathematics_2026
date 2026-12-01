# Exercise 11. Decomposition into Parallel and Perpendicular Components

## Question

Decompose u=(3,4) into components parallel
and perpendicular to v=(1,2).

Check that

$$
u=u_{\parallel}+u_{\perp},
\qquad
u_{\perp}\cdot v=0.
$$

Explain why these are two independent checks of correctness.

## Solution

### 1. Find the parallel component

The parallel component is the projection onto v:

$$
u_{\parallel}=\frac{u\cdot v}{v\cdot v}v.
$$

Compute the dot products:

$$
u\cdot v=3\cdot1+4\cdot2=11,
\qquad
v\cdot v=1^2+2^2=5.
$$

Therefore,

$$
u_{\parallel}
=\frac{11}{5}(1,2)
=\left(\frac{11}{5},\frac{22}{5}\right).
$$

This is a scalar multiple of v, so it is parallel to v.

### 2. Find the perpendicular component

Subtract the parallel component from u:

$$
u_{\perp}
=(3,4)-\left(\frac{11}{5},\frac{22}{5}\right)
=\left(\frac45,-\frac25\right).
$$

### 3. Check reconstruction

Add the components:

$$
u_{\parallel}+u_{\perp}
=\left(\frac{11}{5}+\frac45,\frac{22}{5}-\frac25\right)
=(3,4)
=u.
$$

Thus, the components reconstruct the original vector.

### 4. Check perpendicularity

$$
u_{\perp}\cdot v
=\frac45\cdot1+\left(-\frac25\right)\cdot2
=0.
$$

Therefore, the remaining component is perpendicular to v.

### 5. Why both checks are needed

The reconstruction check verifies that no part
of the original vector has been lost or added.

The perpendicularity check verifies the direction
of the remaining component.

A pair of vectors can add to u without forming
the required parallel-perpendicular decomposition.
Likewise, a vector can be perpendicular to v
without being the correct remainder of u.

Together with the fact that the parallel component
is a multiple of v, these checks confirm the decomposition.