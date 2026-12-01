# Exercise 5. Angle Between Vectors

## Question

Given u=(1,1,0) and v=(1,0,1):

1. Use the sign of the dot product to predict the type of angle.
2. Compute the angle.
3. Compare the result with the prediction.

## Solution

### 1. Predict the type of angle

Compute the dot product:

$$
u\cdot v
=1\cdot1+1\cdot0+0\cdot1
=1.
$$

For nonzero vectors, a positive dot product means
the angle between them is acute.

Therefore, we predict an angle smaller than 90 degrees.

### 2. Compute the angle

The vector lengths are

$$
\|u\|=\sqrt{1^2+1^2+0^2}=\sqrt2,
$$

$$
\|v\|=\sqrt{1^2+0^2+1^2}=\sqrt2.
$$

Use the dot-product formula:

$$
\cos\theta
=\frac{u\cdot v}{\|u\|\|v\|}
=\frac{1}{\sqrt2\sqrt2}
=\frac12.
$$

The angle between two nonzero vectors lies between
0 and 180 degrees. Hence,

$$
\theta=\frac{\pi}{3}=60^\circ.
$$

### 3. Compare with the prediction

The calculated angle is 60 degrees, which is acute.
This agrees with the prediction from the positive dot product.

### 4. Verification

Substituting the angle into the dot-product identity gives

$$
\|u\|\|v\|\cos60^\circ
=\sqrt2\sqrt2\cdot\frac12
=1
=u\cdot v.
$$

This confirms the result.