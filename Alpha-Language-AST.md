_This page needs more information. Please add some!_

This document describes the abstract syntax tree (AST) of the Alpha language.
For the Xcore file that represents the AST, see the link below.

https://github.com/CSU-CS-Melange/alpha-language/blob/main/bundles/alpha.model/model/alpha.xcore

## Top-Level AST Nodes
At the very top level of our AST, we have `AlphaRoot`.
This holds everything else, and generally refers to an entire Alpha file.
Typically, each `AlphaRoot` has a single `AlphaSystem`.

Going down the hierarchy, we have the `AlphaSystem`.
Each system defines a set of input variables, output variables, local variables, and system bodies.
Typically, each `AlphaSystem` has a single `SystemBody`.

A `Variable` is defined just by a name and an expression for its domain.
The domain is an `ISLSet` indicating the points at which the variable is defined.

A `SystemBody` contains the `Equations` needed to define the local and output variables.
Typically, there is one equation per output and local variable,
and these equations are of the `StandardEquation` type.

A `StandardEquation` is where you define how local and output variables are populated.
They contain a `Variable`, which is the variable being populated.
If the Alpha file used array notation, the names of the indices used are populated as the `indexNames`.
Finally, there is an `AlphaExpression` describing what to populate into the variable.

### Use Equations
Use equations allow one system to define some variables as the outputs of another system (called a _subsystem_).
Since systems can have multiple outputs, use equations may populate multiple variables.

A use equation is written as:

- (Optional): a domain of points where a new instance of the subsystem is created at each point. If this is left out, then only one instance of the subsystem is created.
  - The `over` keyword is used before this domain.
  - There is another form that uses array notation similar to variable domains, where you specify the size of each dimension in square brackets, then the names of the indices in another set of square brackets (with the `as` keyword in between).
  - For example, `{[i,j]: 0<=i,j<N}` would be the same as `[N,N] as [i,j]`.
- (Optional): a list of additional index names to use. These won't create additional instances of the subsystem, but may be helpful (or necessary) for complex usage of subsystems.
- A parenthesized list of variables to populate (one per output of the subsystem).
- An equals sign
- The name of the system to use as the subsystem.
- The values of the subsystem's parameters in square brackets.
  - Each parameter can be defined as an affine expression (including the indices of the `over` domain if you're using that).
- A parenthesized list of expressions to use as the inputs to the subsystem (one per input).

Here's an example which is somewhat useless.
The parent system, `UseEquationExample`, basically just creates a single instance of the `MaxAndSum` subsystem.

```
affine UseEquationExample1 [N]->{:N>0}
    inputs  A: [N]
    outputs maxA, sumA: {}
    let
        (maxA, sumA) = MaxAndSum[N](A);
.
affine MaxAndSum [N]->{:N>0}
    inputs  A: [N]
    outputs maxA, sumA: {}
    let
        maxA = reduce(max, (i->), A);
        sumA = reduce( +,  (i->), A);
.
```

Here's a slightly more complex example that creates `N` copies of `MaxAndSum` and uses it to compute a prefix max and a prefix sum of our input.

```
affine UseEquationExample2 [N]->{:N>0}
    inputs  A: [N]
    outputs prefixMax, prefixSum: [N]
    let
        over {[i]:0<=i<N}: (prefixMax[i], prefixSum[i]) = MaxAndSum[i+1](A);
.
```

And here's a third example.
The subsystem here computes the dot product of two vectors.[
The main system computes square matrix multiplication as a set of `N^2` dot products.
It also uses the array notation for the `over` domain.
For the DotProduct subsystem instance at point `(i,j)` (of the `over` domain), when it reads its input `X[p]`, the use equation will map that to the point `A[i,p]`.
Likewise, when that same subsystem instance reads `Y[p]`, it gets mapped to `B[p,j]`.

```
affine SquareMatMult [N]->{:N>0}
    inputs  A, B: [N,N]
    outputs C: [N,N]
    let
        over [N,N] as [i,j] with [k] : (C[i,j]) = DotProduct[N](A[i,k], B[k,j]);
.

affine DotProduct [N]->{:N>0}
    inputs  X, Y: [N]
    outputs Z: {}
    let     Z = reduce(+, (p->), X[p] * Y[p]);
.
```


## Alpha Expressions
There are a variety of different `AlphaExpression` sub-classes.
The most common ones are listed here.

### Constant Expressions
There are 3 kinds of constant expressions: boolean, integer, and real.
They represent exactly what you'd expect: boolean, integer, and real-valued (floating point) constants.
For convenience, there is a base `ConstantExpression` interface (extending `AlphaExpression`) which all three types of constants extend.
The actual classes are `BooleanExpression`, `IntegerExpression`, and `RealExpression`.

Here is an example of each kind of constant expression.

```
affine constantExpressions [N]->{:N>0}
    outputs myBoolean, myInteger, myReal: {}
    let myBoolean = true;
        myInteger = 7;
        myReal = 0.3;
.
```

All constants are considered to be 0-dimensional.
Sometimes, you can just use the constant and Alpha will figure out how to access it.
For example, the equation `X = 7` is considered valid.
However, in some cases, you will need to add an explicit dependence function around the constant.
For example, the equation `X[i] = 7` is not valid, but writing it as `X[i] = (i->)@7` works.


### Index Expressions
In Alpha, we keep values and indexes separate.
However, sometimes we want to use an index as if it were a value.
In this case, we use an `IndexExpression`.
These are affine functions with a 1D output which evaluate to the value of that expression.

Index expressions will use the `val` keyword, as you are getting the "value" of the expression.
In function notation, you write the affine function in parentheses after the keyword.
In array notation, you write the output expression in square brackets.

Here are examples of index expressions in both function and array notations.
Both examples assign the value of `N-i` to the variable at index `i`.

```
affine indexExpressions [N]->{:N>0}
    outputs myIndexFuncNotation, myIndexArrayNotation: [N]
    let myIndexFuncNotation  = val(i->N-i);
        myIndexArrayNotation = val[N-i];
.
```


### Variable Expressions
A `VariableExpression` is used to access the value of a variable at some point in the domain.
Most often, you will see it combined with a dependence function.
However, there are some cases where you can skip that.
In these cases, the variable is implicitly accessed by the identity function.

Here is an example of a variable expression (i.e., the use of `X`) with an implicit identity function.
Notice that the domain of `X` is actually larger than the domain of `Y`.
This is OK, and is equivalent to writing `Y[i] = X[i]`.

```
affine variableExpressionExample [N]->{:N>0}
    inputs  X: [100]
    outputs Y: [5]
    let     Y = X;
.
```

Here is another, more common kind of example you might see.
This uses a dependence function to access our variable `X`.
Note that the variable expression is ONLY the use of `X`.
The array notation for how `X` is accessed (i.e., `[i+5]`) is a dependence function.

```
affine variableExpressionExample2 [N]->{:N>0}
    inputs  X: [100]
    outputs Y: [5]
    let     Y[i] = X[i+5];
```


### Unary, Binary, and Multi-Arg Expressions
Unary and binary expressions are the same as in pretty much every other language: unary expressions apply an operator to a single operand, and binary expressions apply an operator to two operands.
Multi-arg expressions are an extension of this, applying an operator to any number of operands (at least one).

There are some semi-non-standard operators.
For example, you can use `min`, `max`, `and`, etc. as an infix binary operator (e.g., `X max Y`).
Additionally, the operator to check if two values are equal is a single `=` character (instead of the standard `==`).

Here are some examples of each kind of expression.
Note: the multi-arg example of `sum(X)` does NOT compute the sum of all elements in `X`.
Instead, at index `i`, it would simply return `X[i]` since there are no other expressions to add.
That example could simply have been written as `multiArgExample1 = X`.

```
affine operatorExpressionExamples [N]->{:N>0}
    inputs  X, Y, Z: [N]
    outputs unaryExample: [N]
            binaryExample1, binaryExample2: [N]
            multiArgExample1, multiArgExample2: [N]
    let
        unaryExample = -X;
        binaryExample1 = X + Y;
        binaryExample2 = X max Y;
        multiArgExample1 = sum(X);
        multiArgExample2 = min(X, Y, Z);
.
```


### Dependence Expressions
A dependence expression is defined as an affine function mapping points in the context domain of the dependence expression's parent to points in the context domain of the dependence expression's child.
This is commonly used to access the value of a variable at a particular index, as in the examples below.
For `Y1`, we use array notation, and the dependence expression can be thought of as the `[2i]` part.
For `Y2`, we use function notation, with the dependence expression being the `(i->2i)@` part.
Both of these notations specify the exact same thing.

```
affine dependenceExpressionExample1 [N]->{:N>0}
    inputs  X: [2N]
    outputs Y1, Y2: [N]
    let     Y1[i] = X[2i];
            Y2 = (i->2i)@X;
.
```

A slightly more complex use case is when the child of a dependence function is not a variable expression.
In these cases, you can think of it as applying a change of basis from the context of the dependence's parent to the context of the dependence's child.
However, this isn't often how we like to write things.
An important feature of the `Normalization` transformation (which puts an arbitrary Alpha program into a standardized normal form) will actually "push" dependence functions down so their child is a leaf node (i.e., variable, index, or constant expression).

Here is an example where a dependence function is used as a change of basis.
The equation for `Z1` uses it in this way.
The equation for `Z2` is exactly equivalent to the equation for `Z1`, but with the dependence function "pushed down" like it would be if you applied `Normalization` to `Z1`.
However, both are perfectly legal ways of writing the exact same thing.

```
affine dependenceExpressionExample2 [N]->{:N>0}
    inputs  X, Y: [2N]
    outputs Z1, Z2: [N]
    let     Z1 = (i->2i)@(X+Y);
            Z2 = X[2i] + Y[2i];
.
```


### Case Expressions
Case expressions are used to implement piecewise functions.
It has one or more child nodes, each of which have disjoint expression domains (the union of which forms the case expression's expression domain).
When evaluating the case expression at some point, it will evaluate to whichever child expression is defined for that point.
That is, the child expression whose expression domain contains the point.

Here is an example of a case expression.
Notice that the inputs all are defined over distinct subsets of the same space that `Y` is defined over.
This effectively concatenates `A`, `B`, and `C` to produce our variable `Y`.

```
affine caseExpressionExample [N]->{:N>0}
    inputs
        A: {[i]:  0<=i<N}
        B: {[i]:  N<=i<2N}
        C: {[i]: 2N<=i<3N}
    outputs
        Y: {[i]: 0<=i<3N}
    let
        Y = case { A; B; C; };
.
```


### Reduce Expressions
In technical terms: a reduce expression computes some set of result points by applying an associative (and often commutative) operator to some collection of input points.
This is what you'd use to specify a sum, product, min, max, etc.
In mathematics, we'd call any such operation a "reduction".

Inside our reduction, we have a set of input values specified by some expression.
The reduction also produces some set of output values.
Each output value is computed by combining one or more input values with the _reduction operator_ (sum, product, min, etc.).
Reductions use a _projection function_ to figure out which input values to combine to produce each output value.
The projection function is an affine function mapping points in the input expression's expression domain to points in the reduction output's expression domain.
This function is allowed to be one-to-one (each output exactly equals some intput), many-to-one (each output combines a partition of the input), or many-to-many (the set of points combined for each output may overlap).
All points of the input expression which are mapped to the same point of the output expression will be combined via the reduction operator.

Here is a simple example of a reduction.
We have a scalar output `Y`, which is computed as the sum of all values of `A`.
The projection function, `(i->)` has a 1D domain and a 0-dimensional (scalar) output.
This effectively maps all points in the expression domain of `A` to the empty set, meaning all the points in `A` will be combined together.

```
affine reduceExample1 [N]->{:N>0}
    inputs  A: [N]
    outputs Y: {}
    let     Y = reduce(+, (i->), A);
.
```

Here is an example of a reduction that implements matrix multiplication.
Notice that our inputs and output are all 2D matrices.
The projection function `(i,j,k->i,j)` has a 3D input over indices `i`, `j`, and `k`.
This defines a 3D _reduction body_: the set of points at which the reduction can be evaluated (i.e., the expression domain of the expression inside the reduction).
Each point `(i,j,k)` in our reduction body will compute `A[i,k] * B[k,j]`, and all points with the same `i` and `j` will be combined together (with the `+` operator) to produce the answer `Y[i,j]`.

```
affine reduceExample2 [N]->{:N>0}
    inputs  A, B: [N,N]
    outputs Y: [N]
    let Y = reduce(+, (i,j,k->i,j), A[i,k] * B[k,j]);
.
```

Here's an example with a more complicated projection function.
Each point `Y[k]` is computed as the sum of all points `A[i,j]` where `i+j=k`.
That is, `Y[k]` is the sum of all points on the `k`'th diagonal of `A`.
For example, `Y[2] = A[2,0] + A[1,1] + A[0,2]`.

```
affine reduceExample3 [N]->{:N>0}
    inputs  A: [N,N]
    outputs Y: [2N]
    let     Y = reduce(+, (i,j->i+j), A[i,j]);
.
```


### Restrict and Auto-Restrict Expressions
Restrict expressions are used to shrink the expression domain of the child expression.
This is mostly just used for case expressions and reduce expressions.
These are defined by an `ISLSet`, where the expression domain is restricted to the intersection of the child's expression domain and the restrict domain (expression domains are computed bottom-up).

When used inside a case expression, the case only evaluates to the restrict's child expression if the case is being evaluated at some point in the restrict domain.
Additionally, you may use a single `AutoRestrictExpression` within a case expression.
This is done by using the `auto` keyword instead of supplying a specific set of points to restrict to.
Effectively, this case will act as the default case, evaluating to the child of the auto-restrict expression at any point which is not in the expression domain of any other case.

Here is an example of using both a restrict and an auto-restrict inside a case expression.

```
affine restrictCaseExample [N]->{:N>10}
    inputs  A, B, C: [N]
    outputs Y: [N]
    let Y[i] = case{
        {:i<5}: A[i];
        {:5<=i and 2i<N}: B[i];
        auto: C[i];
    };
.
```

When used inside a reduce expression, it ensures that only the desired points are reduced.
Note that you cannot have an output of the reduction where no points are being reduced (at least one point is needed).

Here is an example of a restriction inside a reduce expression which implements a prefix sum.
That is, a point `Y[i]` is the sum of all points `X[0]` through `X[i]` inclusive.
If we did not have the restriction here, then `j` has no upper bound.
The result of this is that all values of `Y[i]` would be the same: the sum of all values in `X`.

```
affine restrictReduceExample [N]->{:N>0}
    inputs  X: [N]
    outputs Y: [N]
    let     Y[i] = reduce(+, (i,j->i), {: 0<=j<=i}: X[j]);
.
```


## Context Domains and Expression Domains
Every Alpha expression contains two important domains (which are `ISLSet` objects): a _context domain_ and an _expression domain_.
These are intended to be computed by the `alpha.model.AlphaInternalStateConstructor` class, which in turn uses the `alpha.model.ContextDomainCalculator` and `alpha.model.ExpressionDomainCalculator` classes.

An expression's _expression domain_ is the set of points at which it's possible to evaluate the expression.
This is computed in a bottom-up fashion for the entire AST.
The table below roughly describes how this is calculated for each type of node.
Note: leaf nodes of the AST will always be constant, index, and variable expressions.

| Expression Type   | Expression Domain                                                               |
| ----------------- | ------------------------------------------------------------------------------- |
| Constant          | The 0-dimensional universe.                                                     |
| Index             | The universe for the index function's domain.                                   |
| Variable          | The domain of the variable itself.                                              |
| Case              | The union of the expression domains of the children.                            |
| Binary, Multi-Arg | The intersection of the expression domains of the children.                     |
| Restrict          | The intersection of the child's expression domain and the restrict domain.      |
| Dependence        | The pre-image of the child's expression domain by the dependence function.      |
| Reduce            | The image of the reduction body's expression domain by the projection function. |

An expression's _context domain_ is the set of points where the expression needs to be evaluated at.
Unlike the expression domain, it's computed top-down from the system outputs.
For most nodes, this is simply the intersection of its expression domain and its parent's context domain.
However, sometimes the parent's context domain must be transformed.
These cases are listed in the table below.

| Expression Type | Transform of Parent's Context Domain                                     |
| --------------- | ------------------------------------------------------------------------ |
| Dependence      | The image of the parent's context domain by the dependence function.     |
| Reduce          | The pre-image of the parent's context domain by the projection function. |


## Visitors
Compilers (including this one) make heavy use of the "visitor" design pattern.
In short, a visitor is a class which walks through an AST (or a part of it) to accomplish some task.
There are individual methods for each type of node that could be in the AST so the behavior can be tailored to that type of node.
For general information on the visitor pattern, seethe links below, or read the associated chapter of the ["Design Patterns book"](https://books.google.com/books/about/Design_Patterns.html?id=6oHuKQe3TjQC).

- https://refactoring.guru/design-patterns/visitor
- https://en.wikipedia.org/wiki/Visitor_pattern

There are a few different visitors for the Alpha AST, but they all have very similar structures.
For each type of node they work with, the visitor has three methods: `visitX`, `inX`, and `outX` (where `X` is a type of AST node).

Typically, an actual visitor (e.g., `Normalize`) will inherit from one of three abstract classes:

1. `AbstractAlphaVisitor`: visits the [top-level AST nodes](#top-level-ast-nodes) such as `AlphaRoot` or `StandardEquation`.
2. `AbstractAlphaExpressionVisitor`: visits the [expression nodes](#alpha-expressions) such as `CaseExpression` or `ReduceExpression`.
3. `AbstractAlphaCompleteVisitor`: this is effectively the union of the previous two.

The first two of these classes are instances of the `DefaultAlphaVisitor` and `DefaultAlphaExpressionVisitor` interfaces, and the complete visitor is an instance of both.
These interfaces have implement all of the `visitX` classes that handle navigating the tree and calling the `inX` and `outX` methods appropriately.
The `inX` method is called when a node is first visited (i.e., when descending the tree from root to leaves), and the `outX` method is called when all children have finished being visited (i.e., when ascending the tree from leaves to root).
This makes implementing a visitor easier, as you can just override the `inX` and `outX` methods you need for your functionality.

When writing your own visitor, you will want to inherit from one of the three abstract visitors.
Typically, visitors are written to make use of the `outX` methods, that way all children have been handled first.
Furthermore, if there is more than one way to handle a node (typically based on what the children of that node are), it's common to see a set of [dispatch methods](https://eclipse.dev/Xtext/xtend/documentation/202_xtend_classes_members.html#polymorphic-dispatch) called `XRules` which accept both the current node type (`X`) and the child node type.

### Uncommon Visitor Information
There is actually a fourth abstract visitor: `AbstractCalculatorExpressionVisitor`.
This goes along with the `DefaultCalculatorExpressionVisitor` interface.
The intent is to visit "calculator expressions" and `isl` objects.
However, this type of visitor isn't commonly used.

The `Default` visitor interfaces all extend another interface which is defined in the `alpha.xcore` file.
These are the `AlphaVisitor`, `AlphaExpressionVisitor`, and `CalculatorExpressionVisitor` interfaces.
These just define what the methods are and have no implementation details.

### The `Visitable` Interfaces
Inside the `alpha.xcore` file, there are some interfaces called `AlphaVisitable`, `AlphaExpressionVisitable`, `AlphaCompleteVisitable`, and `CalculatorExpressionVisitable`.
The `AlphaVisitable` and `AlphaExpressionVisitable` interfaces both extend the `AlphaCompleteVisitable`.
Each AST node is an instance of one of these types and allows a visitor of that type to correctly handle it.

### Inheritance Diagram
The below diagram shows the various visitor classes and interfaces.
An arrow from box A to box B means that B is an instance of A.

<img width="315" alt="Visitor Inheritance Diagram" src="https://github.com/CSU-CS-Melange/alpha-language/assets/11052946/a3027f4d-d0aa-4440-a58e-a317710b2082">

## Miscellaneous

TODO: discuss things like calculator expressions, packages, and the "Use..." or "External..." nodes.
