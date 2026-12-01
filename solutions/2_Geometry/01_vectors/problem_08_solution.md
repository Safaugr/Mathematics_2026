# Exercise 8. Linear Combination and Checking the Result

## Question

Check whether w=(5,1) can be written as

$$
w=au+bv,
$$

where u=(1,1) and v=(2,-1).

If so, find a and b, reconstruct w from them,
and explain the geometric meaning of the existence
of such coefficients.

## Solution

### 1. Form a system for the coefficients

Substitute the vectors into the required equation:

$$
(5,1)=a(1,1)+b(2,-1).
$$

Comparing corresponding coordinates gives

$$
\begin{cases}
a+2b=5, \\
a-b=1. \\
\end{cases}
$$

### 2. Solve the system

Subtract the second equation from the first:

$$
3b=4,
\qquad
b=\frac43.
$$

From a-b=1,

$$
a=1+b=1+\frac43=\frac73.
$$

Therefore,

$$
w=\frac73u+\frac43v.
$$

### 3. Reconstruct w

Using the calculated coefficients,

$$
\frac73(1,1)+\frac43(2,-1)
=\left(\frac73,\frac73\right)
+\left(\frac83,-\frac43\right)
=(5,1)
=w.
$$

This verifies both coordinates.

### 4. Geometric interpretation

The vector w can be reached by adding
a scaled copy of u to a scaled copy of v.
Thus, w lies in the span of u and v.

The vectors u and v are not parallel.
Indeed, the determinant of the matrix with these columns is

$$
\det\begin{pmatrix}
1 & 2 \\
1 & -1 \\
\end{pmatrix}
=-1-2=-3.
$$

Since the determinant is nonzero, the two vectors
span the whole plane, and the coefficients representing
any vector in the plane are unique.