# Exercise 3. Plane Through a Point with a Given Normal Vector

## Question

Find the equation of the plane through P=(1,-2,3)
and perpendicular to n=(2,1,-1).

Check the result by substituting the point P
and explain the role of the normal vector.

## Solution

### 1. Use the point-normal form

A plane through P with nonzero normal vector n
consists of the points X=(x,y,z) satisfying

$$
n\cdot(X-P)=0.
$$

The displacement from P to X is

$$
X-P=(x-1,y+2,z-3).
$$

Substituting the given normal gives

$$
2(x-1)+(y+2)-(z-3)=0.
$$

### 2. Simplify the equation

Expanding and collecting terms gives

$$
2x-2+y+2-z+3=0.
$$

Therefore, the required plane is

$$
2x+y-z+3=0.
$$

### 3. Verify that P lies on the plane

Substitute P=(1,-2,3):

$$
2\cdot1+(-2)-3+3=0.
$$

Thus, P satisfies the plane equation.

### 4. Explain the normal vector

The normal vector is perpendicular to every direction
lying in the plane.

The coefficients of x, y, and z in the plane equation
form the vector

$$
(2,1,-1)=n.
$$

For any two points X and Y in this plane,
subtracting their equations gives

$$
n\cdot(X-Y)=0.
$$

Thus, every displacement within the plane
is perpendicular to n.

### 5. Additional direction check

For example, the vector d=(1,-2,0) satisfies

$$
n\cdot d=2\cdot1+1(-2)+(-1)\cdot0=0.
$$

Moving from P in this direction gives Q=(2,-4,3).
Substitution confirms that Q also lies in the plane:

$$
2\cdot2-4-3+3=0.
$$