# Exercise 15. Comparing Directions Using the Cosine of the Angle

## Question

Given

$$
a=(1,2,1),\qquad b=(2,4,2),\qquad c=(2,0,3),
$$

for each pair, compute

$$
\frac{u\cdot v}{\|u\|\|v\|}.
$$

Order the pairs by increasing angle between the vectors.
Explain why for a and b the value is 1,
even though the vectors have different lengths.

## Solution

### 1. Compute the vector lengths

$$
\|a\|=\sqrt{1^2+2^2+1^2}=\sqrt6,
$$

$$
\|b\|=\sqrt{2^2+4^2+2^2}=\sqrt{24}=2\sqrt6,
$$

$$
\|c\|=\sqrt{2^2+0^2+3^2}=\sqrt{13}.
$$

All three vectors are nonzero, so the angle formula applies.

### 2. Pair a and b

The dot product is

$$
a\cdot b=1\cdot2+2\cdot4+1\cdot2=12.
$$

Therefore,

$$
\cos\theta_{ab}
=\frac{12}{\sqrt6\cdot2\sqrt6}
=\frac{12}{12}
=1.
$$

Thus,

$$
\theta_{ab}=0.
$$

### 3. Pair a and c

The dot product is

$$
a\cdot c=1\cdot2+2\cdot0+1\cdot3=5.
$$

Therefore,

$$
\cos\theta_{ac}
=\frac{5}{\sqrt6\sqrt{13}}
=\frac{5}{\sqrt{78}}.
$$

### 4. Pair b and c

The dot product is

$$
b\cdot c=2\cdot2+4\cdot0+2\cdot3=10.
$$

Therefore,

$$
\cos\theta_{bc}
=\frac{10}{2\sqrt6\sqrt{13}}
=\frac{5}{\sqrt{78}}.
$$

### 5. Order the angles

The cosine function is strictly decreasing
for angles between 0 and pi.

Since

$$
1>\frac{5}{\sqrt{78}}>0,
$$

the angles satisfy

$$
\theta_{ab}=0
<
\theta_{ac}=\theta_{bc}
=\arccos\left(\frac{5}{\sqrt{78}}\right).
$$

Thus, the pair (a,b) has the smallest angle.
The pairs (a,c) and (b,c) have equal acute angles.

### 6. Why different lengths still give cosine 1

The vector b is a positive multiple of a:

$$
b=2a.
$$

Therefore, they have the same direction and orientation,
although b has twice the length.

The denominator in the cosine formula removes
the effect of their lengths, leaving a value of 1.

### 7. Verification using normalization

Their normalized vectors are identical:

$$
\frac{b}{\|b\|}
=\frac{2a}{2\|a\|}
=\frac{a}{\|a\|}.
$$

This confirms the zero angle between a and b.
It also explains why both vectors make the same angle with c.