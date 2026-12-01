# Exercise 6. Shifted Ellipse

## Question

Reduce

$$
4x^2+9y^2-16x+18y-11=0
$$

to canonical form.

Give the center and semiaxis lengths.
Check that substituting the coordinates of the center
into the left-hand side gives a value consistent
with the form you obtained.

## Solution

### 1. Group terms and complete the squares

Group the x and y terms:

$$
4(x^2-4x)+9(y^2+2y)-11=0.
$$

Use the identities

$$
x^2-4x=(x-2)^2-4,
$$

$$
y^2+2y=(y+1)^2-1.
$$

Substitution gives

$$
4(x-2)^2-16+9(y+1)^2-9-11=0.
$$

Collecting constants,

$$
4(x-2)^2+9(y+1)^2=36.
$$

Divide by 36 to obtain the canonical form:

$$
\frac{(x-2)^2}{9}+\frac{(y+1)^2}{4}=1.
$$

### 2. Identify the center and semiaxes

Comparing with the standard ellipse equation gives

$$
C=(2,-1).
$$

The semiaxis lengths are

$$
a=\sqrt9=3,
\qquad
b=\sqrt4=2.
$$

Thus, the horizontal semiaxis is 3
and the vertical semiaxis is 2.

### 3. Check the original expression at the center

Substitute x=2 and y=-1 into the original left-hand side:

$$
4(2)^2+9(-1)^2-16(2)+18(-1)-11
=16+9-32-18-11
=-36.
$$

The completed-square expression for that same left-hand side is

$$
4(x-2)^2+9(y+1)^2-36.
$$

At the center, it also gives

$$
4(0)^2+9(0)^2-36=-36.
$$

The values agree, confirming the constant term
and the location of the center.

The center is inside the ellipse, not on its boundary,
so it is not expected to satisfy the original equation.

### 4. Additional verification

Move one horizontal semiaxis to the right of the center.
This gives the point P=(5,-1).

In canonical form,

$$
\frac{(5-2)^2}{9}+\frac{(-1+1)^2}{4}=1.
$$

In the original equation,

$$
4(5)^2+9(-1)^2-16(5)+18(-1)-11
=100+9-80-18-11
=0.
$$

Both forms describe the same ellipse.