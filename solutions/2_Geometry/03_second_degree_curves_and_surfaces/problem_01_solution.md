# Exercise 1. Recognizing Curves from Canonical Form

## Question

Recognize the curves

$$
x^2+y^2=9,
$$

$$
\frac{x^2}{16}+\frac{y^2}{9}=1,
$$

$$
y^2=8x,
$$

$$
\frac{x^2}{9}-\frac{y^2}{4}=1.
$$

For each one, identify the most important features
and make a sketch. Explain which parts of the equation
let you recognize the type of curve.

## Solution

The sketches below are schematic and not drawn to scale.

### 1. Circle

The equation

$$
x^2+y^2=9
$$

has the standard form of a circle centered at the origin.

Both squared coordinates have the same coefficient,
and the squared radius is 9. Therefore:

- Center: (0,0).
- Radius: 3.
- Axis intercepts: (3,0), (-3,0), (0,3), and (0,-3).

A schematic sketch is:

```text
             y
             ^
          .--*--.
        .'   |   '.
       *-----O-----*----> x
        '.   |   .'
          '--*--'
```

The four marked points are the axis intercepts.
The curve is symmetric about both coordinate axes.

### 2. Ellipse

The equation

$$
\frac{x^2}{16}+\frac{y^2}{9}=1
$$

is an ellipse centered at the origin.

The squared terms are added, but their denominators differ.
The semiaxis lengths are

$$
a=\sqrt{16}=4,
\qquad
b=\sqrt9=3.
$$

Therefore:

- Center: (0,0).
- Horizontal semiaxis: 4.
- Vertical semiaxis: 3.
- Axis intercepts: (4,0), (-4,0), (0,3), and (0,-3).

The ellipse is wider horizontally because 16 is
the larger denominator.

```text
                 y
                 ^
            .----*----.
         .'      |      '.
        *--------O--------*----> x
         '.      |      .'
            '----*----'
```

The marked points are the four axis intercepts.

### 3. Parabola

The equation

$$
y^2=8x
$$

has one squared coordinate and one linear coordinate.
It is a parabola opening to the right.

Its features are:

- Vertex: (0,0).
- Axis of symmetry: y=0.
- Opening direction: positive x.
- The only axis-intersection point is the origin.

Solving for x gives

$$
x=\frac{y^2}{8}.
$$

Thus, x is nonnegative, and opposite values of y
give the same x-coordinate.

For example, (2,4) and (2,-4) lie on the curve.

```text
       y
       ^
       |               *
       |      *
       | *
       O--------------------> x
       | *
       |      *
       |               *
```

The two branches meet at the vertex and are symmetric
about the x-axis.

### 4. Hyperbola

The equation

$$
\frac{x^2}{9}-\frac{y^2}{4}=1
$$

is a hyperbola centered at the origin.

The squared terms have opposite signs.
The positive x-squared term shows that the branches
open to the left and right.

Its features are:

- Center: (0,0).
- Vertices: (-3,0) and (3,0).
- No y-axis intercepts.
- Symmetry about both coordinate axes.

The asymptotes are

$$
y=\pm\frac23x.
$$

These follow from the corresponding homogeneous equation:

$$
\frac{x^2}{9}-\frac{y^2}{4}=0.
$$

A schematic sketch of the branches is:

```text
             y
             ^
   *         |         *
     *       |       *
       *     |     *
        *----O----*----------> x
       *     |     *
     *       |       *
   *         |         *
```

The points closest to the origin are the vertices
(-3,0) and (3,0). Far from the center, the branches
approach the lines y=2x/3 and y=-2x/3.

### 5. Checks using characteristic points

For the circle, (3,0) gives

$$
3^2+0^2=9.
$$

For the ellipse, (4,0) gives

$$
\frac{4^2}{16}+\frac{0^2}{9}=1.
$$

For the parabola, (2,4) gives

$$
4^2=8\cdot2.
$$

For the hyperbola, (3,0) gives

$$
\frac{3^2}{9}-\frac{0^2}{4}=1.
$$

These checks agree with the identified features.