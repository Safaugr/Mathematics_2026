# Exercise 3. Vector Normalization

## Question

For v=(3,4), find a unit vector e with the same direction
and orientation.

Check that its length is 1, reconstruct v in the form

$$
v=\|v\|e,
$$

and explain what changes during normalization
and what remains unchanged.

## Solution

### 1. Find the length of v

$$
\|v\|=\sqrt{3^2+4^2}=\sqrt{25}=5.
$$

### 2. Normalize the vector

Divide each coordinate by the vector's length:

$$
e=\frac{v}{\|v\|}
=\left(\frac35,\frac45\right).
$$

Since the scaling factor 1/5 is positive,
e has the same direction and orientation as v.

### 3. Verify that e is a unit vector

$$
\|e\|
=\sqrt{\left(\frac35\right)^2+\left(\frac45\right)^2}
=\sqrt{\frac9{25}+\frac{16}{25}}
=\sqrt{1}
=1.
$$

Therefore, e is a unit vector.

### 4. Reconstruct the original vector

Multiply e by the original length:

$$
\|v\|e
=5\left(\frac35,\frac45\right)
=(3,4)
=v.
$$

This recovers the original vector.

### 5. Geometric interpretation

Normalization changes the length from 5 to 1.
The coordinates are scaled by the same positive factor,
so the direction and orientation remain unchanged.

Thus, normalization separates the vector's direction
from its original length.