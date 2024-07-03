`isl` has a way to build an AST which represents a loop nest that performs some computations. This document briefly describes how it works and how to use it. For a practical example, see the `alpha.codegen.isl.LoopGenerator` class.


# The `isl` AST

We'll start with an overview of what AST nodes `isl` has. You can find similar information in the `alpha.codegen.isl.ASTConverter` class.

`ForNode`: represents a `for` loop. It contains the following parts, all of which are returned as generic AST nodes:

- `iterator` the name of the loop variable.
- `init`: the initial value of the loop variable.
- `cond`: the conditional expression of the `for` loop to determine if another loop iteration should be executed.
- `inc`: the amount to increment the loop variable by (via a `+=` operator).
- `body`: the body of the loop. This is only a single AST node.

`BlockNode`: this is a block containing other statements, used to allow a loop body to contain multiple statements.

`UserNode`: typically, this is a function call that appears inside a loop.

`IfNode`: used for creating an `if` statement. It contains the following:

- `cond`: the condition for the `if` statement.
- `then`: the AST node for what to execute if the condition returns `true`. This is only a single AST node.
- `hasElse`: if `true`, then the `else` is populated. Otherwise, it's not.
- `else`: the AST node for what to execute if the condition returns `false`. This is only a single AST node. There is no `else if`. That would be implemented by having another `IfNode` as the `else`.

There are a few other types, but I'm not sure what they are/do. If you know, please add it here!


# The `isl` AST Builder

There is an `ISLASTBuild` class which can be used to generate an AST. At a minimum, it requires two elements:

1. An `ISLSet` for the "context" of the loop. We use this to specify the domain of the parameters of the loop body.
1. An `ISLUnionMap` describing the loops to generate.

An `ISLUnionMap` is, as the name suggests, a union of `ISLMap` objects. With respect to generating loops, an `ISLMap` is defined as follows:

1. A domain, as an `ISLSet`, which indicate the points that need to be looped over.
1. An expression (e.g., an `ISLMultiAff`) which maps points of that domain to the (multi-dimensional) timestamp at which the point should be executed at.
1. A label (applied to the input to the timestamp expression) that indicates the function to call to evaluate the point in the loop domain.


# An Example

Let's say you have the following parameter domain:

```
[N] -> {: N > 10}
```

And let's say you have the following union map (with newlines and indentation added for easy reading). Note that `k < 0`.

```
[N] -> {
    S0[i,j]   -> [i,j,0]:   0<=i,j<=N;
    S1[i,j,k] -> [i,j,k+1]: 0<=i,j<=N and 0<k<=N;
}
```

Giving these to `isl` produces the AST for the following loops (with explicit curly braces and changed loop variable names for easy reading):

```c
for (int i = 0; i <= N; i += 1) {
    for (int j = 0; j <= N; j += 1) {
        S0(i, j);
        for (int k = 1; k <= N; k += 1) {
            S1(i,j,k);
        }
    }
}
```
