# Exercise 1. Line Through Two Points

## Question

Find the equation of the line through A=(1,2) and B=(4,-1)
in parametric and general form.

Identify a direction vector and an example of a normal vector.
Check that both points satisfy the equation you obtain.

## Solution

### 1. Find a direction vector

Subtract the coordinates of A from those of B:

$$
\overrightarrow{AB}
=(4-1,-1-2)
=(3,-3).
$$

Dividing by 3 gives a simpler direction vector:

$$
d=(1,-1).
$$

This nonzero scalar multiple describes the same line direction.

### 2. Parametric form

Using point A and direction d, the line is

$$
(x,y)=(1,2)+t(1,-1),
\qquad t\in\mathbb{R}.
$$

Equivalently,

$$
\begin{cases}
x=1+t, \\
y=2-t. \\
\end{cases}
$$

### 3. Find a normal vector

A normal vector must be perpendicular to d.
Choose

$$
n=(1,1).
$$

Indeed,

$$
n\cdot d=1\cdot1+1(-1)=0.
$$

### 4. General form

Using the normal vector and point A gives

$$
n\cdot\bigl((x,y)-(1,2)\bigr)=0.
$$

Therefore,

$$
(x-1)+(y-2)=0,
$$

so the general equation is

$$
x+y-3=0.
$$

### 5. Verification

For A=(1,2),

$$
1+2-3=0.
$$

For B=(4,-1),

$$
4+(-1)-3=0.
$$

Both points satisfy the general equation.

In the parametric form, t=0 gives A.
Taking t=3 gives

$$
(x,y)=(1+3,2-3)=(4,-1)=B.
$$

Both forms therefore describe the line through A and B.