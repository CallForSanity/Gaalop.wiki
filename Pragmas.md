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
Following example will restrict output of p to the blades e1 and e2^e0. Although there are other components of p that are non-zero, they are not computed because the user is only interestd in multivector components e1 and e2^e0.

<code>
//#pragma output {p} e1 e2^e0<br>
?p = createPoint(1,2,3);
</code>

## Pragma onlyEvaluate
This pragma defines a variable as an intermediate variable, which is not in the output set. Therefore **only those** multivector components are computed, which are required for further computations. In contast, question mark "*?*" computes **all** multivector components (because the multivector is in the output set).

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
TODO

### Keep in mind
While choosing the right multivectors to be marked with question marks "*?*" is relatively simple (all multivectors that should be in the output set, must be marked with a question mark, and vice versa), choosing the right amount and positions of the exclamation marks "*!*" is non-trivial and will result in more or less optimized code.

Setting an exclamation mark on each line makes the right-hand sides of the assignments shorter and avoids duplicate computations, but also will avoid summarizing and precomputing mathematical expressions by optimization. In contrast, setting no exclamation marks allows summarizing and precomputing mathematical expressions by optimization, but will make the right-hand sides of the assignments longer.

In order to generate highly-optimized code, the user must develop an experience for choosing the right positions of exclamation marks "*!*". A good place to set the first exclamation marks are variables, which are used multiple times later in the GAALOPScript.

## Pragma in2out

### Syntax
<code>
TODO
</code>

This states, TODO

### Example
TODO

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
Draws line segments from 2 points given as multivectors. The color of each segment (spanned by the 2 multivectors Ax Bx) is equal to its first point, respectively.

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
Draws triangles from 3 points given as multivectors. The color of each triangle (spanned by the 3 multivectors Ax Bx Cx) is equal to its first point, respectively.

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
