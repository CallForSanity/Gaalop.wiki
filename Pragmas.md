# Code generator pragmas

## Pragma output
This pragma defines the set of multivector components, that should be computed in output.
Restricting the components of an output multivector may lead to good optimizations because of the fact, that computations can be omitted.

### Syntax
<code>
//#pragma output {m} {blade 1} {blade 2} ... {blade n} 
</code>

This states, that from output multivector m, only the blades {blade 1}, ... ,{blade n} will be computed, the other blades are omitted (in some programming language they are 0).

### Example
Following example will restrict output of p to the blades e1 and e2^e0. Although there are other components of p that are non-zero, they are not computed because the user is only interested in multivector components e1 and e2^e0.

<code>
//#pragma output {p} e1 e2^e0<br>
?p = createPoint(1,2,3);
</code>

## Pragma onlyEvaluate
This pragma defines a variable as an intermediate variable, which is not in the output set. Therefore **only those** multivector components are computed, which are required for further computations. In contrast, question mark "*?*" computes **all** multivector components (because the multivector is in the output set).

The pragma can also be abbreviated with the exclamation mark "*!*" before destination variable in an assignment instead of using the pragma *onlyEvaluate*.

The purpose of this pragma is to enhance optimization of generated code.  

### Syntax
<code>
//#pragma onlyEvaluate {c}<br>
c = a + b;
</code>

or more simple and shorter 

`!c = a + b`

This states the multivector c as an intermediate variable, for which **only those** multivector components are computed that are required for further computations.

### Example
Let us compute in algebra *cra* the centre of a circle, which is given by three points:

<code>
P1 = createPoint(x1,y1);<br>
P2 = createPoint(x2,y2);<br>
P3 = createPoint(x3,y3);<br>
?c = *(P1^P2^P3);<br>
?m = c*einf*c;<br>
</code>

Optimizing this code using GAALOP with Maxima yields (Code is abbreviated):
<code>
void CircleOfThreePoints(float x1, float x2, float x3, float y1, float y2, float y3, float c[16], float m[16]) {
	c[1] = ...; // e1<br>
	c[2] = ...; // e2<br>
	c[3] = (x1 / 2.0 * y2 - x2 / 2.0 * y1) * y3 * y3 + ((-(x1 / 2.0 * y2 * y2)) + x2 / 2.0 * y1 * y1 - x1 / 2.0 * x2 * x2 + (x1 * x1) / 2.0 * x2) * y3 + x3 / 2.0 * y1 * y2 * y2 + ((-(x3 / 2.0 * y1 * y1)) + x1 / 2.0 * x3 * x3 - (x1 * x1) / 2.0 * x3) * y2 + ((x2 * x2) / 2.0 * x3 - x2 / 2.0 * x3 * x3) * y1; // einf<br>
	c[4] = ...; // e0<br>
	m[1] = (-(2.0 * c[1] * c[4])); // e1<br>
	m[2] = (-(2.0 * c[2] * c[4])); // e2<br>
	m[3] = (-(c[2] * c[2])) - c[1] * c[1]; // einf<br>
	m[4] = (-(2.0 * c[4] * c[4])); // e0<br>
}
</code>

We can see that 4 components of c and 4 components of m are computed. But we also see, that c[3] is not used to compute *m*, our main interesting centre point. c[3] is a relatively long equation, and we compute it, but we do not need it.

We now exchange the question marks on line 4 with an exclamation mark:

<code>
P1 = createPoint(x1,y1);<br>
P2 = createPoint(x2,y2);<br>
P3 = createPoint(x3,y3);<br>
!c = *(P1^P2^P3);<br>
?m = c*einf*c;<br>
</code>

Optimizing this code using GAALOP with Maxima yields (Code is abbreviated again):

<code>
void CircleOfThreePoints(float x1, float x2, float x3, float y1, float y2, float y3, float m[16]) {
	float c[16] = { 0.0 };
	c[1] = ...; // e1<br>
	c[2] = ...; // e2<br>
	c[4] = ...; // e0<br>
	m[1] = (-(2.0 * c[1] * c[4])); // e1<br>
	m[2] = (-(2.0 * c[2] * c[4])); // e2<br>
	m[3] = (-(c[2] * c[2])) - c[1] * c[1]; // einf<br>
	m[4] = (-(2.0 * c[4] * c[4])); // e0<br>
}
</code>

The c[3] component disappears and the code is optimized, by simply exchanging a question mark with an exclamation mark. This minimalistic example already shows the big potential of the exclamation marks in order to get performant code.

### Keep in mind
While choosing the right multivectors to be marked with question marks "*?*" is relatively simple (all multivectors that should be in the output set, must be marked with a question mark, and vice versa), choosing the right amount and positions of the exclamation marks "*!*" is non-trivial and will result in more or less optimized code.

Setting an exclamation mark on each line makes the right-hand sides of the assignments shorter and avoids duplicate computations, but also will avoid summarizing and precomputing mathematical expressions by optimization. In contrast, setting no exclamation marks allows summarizing and precomputing mathematical expressions by optimization, but will make the right-hand sides of the assignments longer. Remove for example the exclamation mark from last code example and you will see the long expressions.

In order to generate highly-optimized code, the user must develop an experience for choosing the right positions of exclamation marks "*!*". A good place to set the first exclamation marks are variables, which are used multiple times later in the GAALOPScript.

## Pragma in2out
This pragma allows the fixation of the order of the input variables and output variables. GAALOP's default ordering of the input and output variables is the lexicographical order.

### Syntax
`//#pragma in2out {in 1} {in 2} {in m} -> {out 1} {out 2} {out n}` 

### Example
Consider the following code to compute a circle from a centre point and radius in algebra cga:

<code>
?P = createPoint(x,y,z);<br>
?S = P - 0.5*r*r*einf;<br>
</code>

Optimized C/C++ Code by GAALOP:

<code>
void order(float r, float x, float y, float z, float P[32], float S[32]) {<br>
	P[1] = x; // e1<br>
	P[2] = y; // e2<br>
	P[3] = z; // e3<br>
	P[4] = (z * z) / 2.0 + (y * y) / 2.0 + (x * x) / 2.0; // einf<br>
	P[5] = 1.0; // e0<br>
	S[1] = P[1]; // e1<br>
	S[2] = P[2]; // e2<br>
	S[3] = P[3]; // e3<br>
	S[4] = P[4] - (r * r) / 2.0; // einf<br>
	S[5] = 1.0; // e0<br>
}
</code>

Now we want to define the centre point coordinates before radius in calling the function. Also we want to have the output array S before P. We use the pragma in2out:

<code>
//#pragma in2out x,y,z,r -> S,P<br>
?P = createPoint(x,y,z);<br>
?S = P - 0.5*r*r*einf;<br>
</code>

Now the optimized C/C++ Code by GAALOP is:

<code>
void order(float x, float y, float z, float r, float S[32], float P[32]) {<br>
	P[1] = x; // e1<br>
	P[2] = y; // e2<br>
	P[3] = z; // e3<br>
	P[4] = (z * z) / 2.0 + (y * y) / 2.0 + (x * x) / 2.0; // einf<br>
	P[5] = 1.0; // e0<br>
	S[1] = P[1]; // e1<br>
	S[2] = P[2]; // e2<br>
	S[3] = P[3]; // e3<br>
	S[4] = P[4] - (r * r) / 2.0; // einf<br>
	S[5] = 1.0; // e0<br>
}
</code>

# Graphical output pragmas

## Pragma Range
Defines the range of a input scalar variable. This range is used to set the slider interval in Ganja.js visualization.

### Syntax
`//#pragma {min} <= {t} <= {max}`

This defines, that the scalar variable *t* lives in interval [min,max].

### Example
Following code example in *cga* algebra draws a blue point *p1*, which can be moved three units in x-direction, and 1 unit in y-direction.

<code>
?p1 = createPoint(x,y,0);<br>
:Blue;<br>
:p1;<br>
//#pragma 0 <= x <= 3<br>
//#pragma 1 <= y <= 2<br>
</code>

### Note
This pragma only works when using Ganja Code Generator.

## Pragma segments
Draws line segments from 2 points given as multivectors. The colour of each segment (spanned by the 2 multivectors Ax Bx) is equal to its first point, respectively.

### Syntax
`//#pragma segments A1 B1, A2 B2, ... , An Bn`

### Example
Following code example in *cga* algebra draws two line segments: *p1-p2* and *p2-p3*

<code>
?p1 = createPoint(0,0,0);<br>
?p2 = createPoint(1,1,0);<br>
?p3 = createPoint(0.5,0.5,1.5);<br>
<br>
:Blue;<br>
:p1;<br>
:p2;<br>
:Green;<br>
:p3;<br>
<br>
//#pragma segments p1 p2, p2 p3
</code>

### Notes
This pragma only works when using Ganja Code Generator.

## Pragma triangles
Draws triangles from 3 points given as multivectors. The colour of each triangle (spanned by the 3 multivectors Ax Bx Cx) is equal to its first point, respectively.

### Syntax
`//#pragma triangles A1 B1 C1, A2 B2 C2, ... , An Bn Cn`

### Example
Following code example in *cga* algebra draws a tetrahedron.

<code>
?p1 = createPoint(0,0,0);<br>
?p2 = createPoint(1,0,0);<br>
?p3 = createPoint(0.5,1,0);<br>
?p4 = createPoint(0.5,0.5,1.5);<br>
<br>
:Blue;<br>
:p1;<br>
:p2;<br>
:p3;<br>

:Green;<br>
:p4;<br>
<br>
//#pragma triangles p1 p2 p3, p4 p1 p2, p4 p1 p3, p4 p2 p3
</code>

### Notes
This pragma only works when using Ganja Code Generator.

