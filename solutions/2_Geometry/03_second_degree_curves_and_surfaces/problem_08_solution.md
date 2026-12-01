# Exercise 8. Sphere

## Question

Reduce

$$
x^2+y^2+z^2-4x+2y-6z-2=0
$$

to canonical form.

Find the center and radius.
Give two points on the sphere and check them in the equation.

## Solution

### 1. Complete the squares

Group the terms by coordinate:

$$
(x^2-4x)+(y^2+2y)+(z^2-6z)=2.
$$

Use the identities

$$
x^2-4x=(x-2)^2-4,
$$

$$
y^2+2y=(y+1)^2-1,
$$

$$
z^2-6z=(z-3)^2-9.
$$

Substitution gives

$$
(x-2)^2-4+(y+1)^2-1+(z-3)^2-9=2.
$$

Therefore, the canonical form is

$$
(x-2)^2+(y+1)^2+(z-3)^2=16.
$$

### 2. Identify the center and radius

Compare with the standard sphere equation

$$
(x-a)^2+(y-b)^2+(z-c)^2=r^2.
$$

The center and radius are

$$
C=(2,-1,3),
\qquad
r=\sqrt{16}=4.
$$

### 3. Choose two points on the sphere

Moving four units from the center in the positive
x-direction gives

$$
P=(6,-1,3).
$$

Moving four units in the positive y-direction gives

$$
Q=(2,3,3).
$$

Both points are at distance 4 from the center.

### 4. Verify P

In canonical form,

$$
(6-2)^2+(-1+1)^2+(3-3)^2=16.
$$

In the original equation,

$$
6^2+(-1)^2+3^2-4\cdot6+2(-1)-6\cdot3-2
=36+1+9-24-2-18-2
=0.
$$

### 5. Verify Q

In canonical form,

$$
(2-2)^2+(3+1)^2+(3-3)^2=16.
$$

In the original equation,

$$
2^2+3^2+3^2-4\cdot2+2\cdot3-6\cdot3-2
=4+9+9-8+6-18-2
=0.
$$

Thus, both points satisfy both forms of the sphere equation.