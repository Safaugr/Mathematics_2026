# Exercise 10. Paraboloids

## Question

Compare the surfaces

$$
z=x^2+y^2
$$

and

$$
z=x^2-y^2.
$$

For each surface, describe the cross-sections
x=0, y=0, and z=c, then make a qualitative sketch.

## Solution

### 1. Surface z=x^2+y^2

This is an elliptic paraboloid with vertex (0,0,0).
It opens upward and is symmetric about the z-axis.

Since both squares are nonnegative, z is always nonnegative.

#### Section x=0

Substitution gives

$$
z=y^2.
$$

This is an upward-opening parabola in the yz-plane.

#### Section y=0

Substitution gives

$$
z=x^2.
$$

This is an upward-opening parabola in the xz-plane.

#### Horizontal sections z=c

The equation becomes

$$
x^2+y^2=c.
$$

- For c>0, the section is a circle of radius sqrt(c),
  centered at (0,0,c).
- For c=0, the section is the single point (0,0,0).
- For c<0, there are no real points.

The circular sections grow as the height increases,
producing a bowl-shaped surface.

#### Qualitative sketch

A schematic view of the upward-opening bowl is:

```text
                  z
                  ^
           .------|------.
         .'       |       '.
          \       |       /
           \      |      /
            \     |     /
             \    |    /
               \  |  /
                 \O/
                /   \
               y     x
```

The curved rim represents one positive-height circular section.
The origin is the lowest point. The sketch is not to scale.

### 2. Surface z=x^2-y^2

This is a hyperbolic paraboloid, or saddle surface.

The origin is not a minimum or maximum:
the height increases along the x-axis direction
and decreases along the y-axis direction.

#### Section x=0

Substitution gives

$$
z=-y^2.
$$

This is a downward-opening parabola in the yz-plane.

#### Section y=0

Substitution gives

$$
z=x^2.
$$

This is an upward-opening parabola in the xz-plane.

#### Horizontal sections z=c

The equation becomes

$$
x^2-y^2=c.
$$

For c>0, divide by c:

$$
\frac{x^2}{c}-\frac{y^2}{c}=1.
$$

The section is a hyperbola opening in the positive
and negative x-directions.

For c<0, write h=-c>0. Then

$$
\frac{y^2}{h}-\frac{x^2}{h}=1.
$$

The section is a hyperbola opening in the positive
and negative y-directions.

For c=0,

$$
x^2-y^2=0,
$$

so the section consists of the two intersecting lines

$$
y=x,\qquad y=-x,
$$

in the plane z=0.

#### Qualitative sketch using the two central profiles

The saddle is formed by combining these opposite curvatures:

```text
       Section y=0                 Section x=0

              z                           z
              ^                           ^
      *       |       *                   O
        *     |     *                 *   |   *
          *   |   *                 *     |     *
            * | *                 *       |       *
              O
    ----------+----------> x    ----------+----------> y

       Opens upward                 Opens downward
```

These are sections of one surface in perpendicular vertical planes.
Together they show the saddle shape: rising in the x-direction
and falling in the y-direction.

### 3. Comparison

| Feature | Elliptic paraboloid | Hyperbolic paraboloid |
|---|---|---|
| Equation | z=x^2+y^2 | z=x^2-y^2 |
| Section x=0 | Upward parabola | Downward parabola |
| Section y=0 | Upward parabola | Upward parabola |
| Positive horizontal sections | Circles | Hyperbolas |
| Section z=0 | One point | Two intersecting lines |
| Negative horizontal sections | No real points | Hyperbolas |
| Shape | Bowl | Saddle |

### 4. Verification with sample points

For z=x^2+y^2, both (1,0,1) and (0,1,1)
lie above the origin.

For z=x^2-y^2, the point (1,0,1) lies above the origin,
while (0,1,-1) lies below it.

This confirms the different vertical curvatures
and distinguishes the bowl from the saddle.