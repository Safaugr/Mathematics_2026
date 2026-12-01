# Exercise 9. Ellipsoid and Its Cross-Sections

## Question

Consider

$$
\frac{x^2}{9}+\frac{y^2}{4}+\frac{z^2}{16}=1.
$$

Give the semiaxis lengths, describe the cross-section z=0,
and explain how the cross-sections z=c change for |c|<4.

## Solution

### 1. Identify the ellipsoid

The equation describes an ellipsoid centered at (0,0,0).
Its semiaxis lengths are the square roots
of the three denominators:

$$
a=3,\qquad b=2,\qquad c_z=4.
$$

Thus, the semiaxes along the x, y, and z directions
have lengths 3, 2, and 4, respectively.

The axis intercepts are

$$
(\pm3,0,0),\qquad (0,\pm2,0),\qquad (0,0,\pm4).
$$

### 2. Cross-section at z=0

Substituting z=0 gives

$$
\frac{x^2}{9}+\frac{y^2}{4}=1.
$$

This is an ellipse in the xy-plane,
centered at the origin.

Its semiaxes are 3 in the x-direction
and 2 in the y-direction.

### 3. Cross-sections at z=c

Substituting z=c gives

$$
\frac{x^2}{9}+\frac{y^2}{4}
=1-\frac{c^2}{16}.
$$

For |c|<4, define the positive number

$$
k=1-\frac{c^2}{16}.
$$

Dividing by k gives the ellipse equation

$$
\frac{x^2}{9k}+\frac{y^2}{4k}=1.
$$

The section lies in the plane z=c
and is centered at (0,0,c).

Its semiaxis lengths are

$$
a_c=3\sqrt{1-\frac{c^2}{16}},
\qquad
b_c=2\sqrt{1-\frac{c^2}{16}}.
$$

### 4. Describe how the sections change

The section at c=0 is the largest.

As |c| increases toward 4, both semiaxes shrink
by the same factor. Their ratio remains 3:2,
so all nondegenerate horizontal sections are similar ellipses.

Sections at c and -c have the same size
because their equations depend on c squared.

At |c|=4, the section reduces to a single point.
For |c|>4, there are no real points in the section.

### 5. Verification using one section

Take

$$
c=2\sqrt3.
$$

Then

$$
k=1-\frac{12}{16}=\frac14.
$$

The semiaxes are therefore 3/2 and 1.

The point

$$
P=\left(\frac32,0,2\sqrt3\right)
$$

lies on this section. Substitution into the original equation gives

$$
\frac{(3/2)^2}{9}+\frac{0^2}{4}
+\frac{(2\sqrt3)^2}{16}
=\frac14+0+\frac34
=1.
$$

This confirms the section formula.