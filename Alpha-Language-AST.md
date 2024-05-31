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

## Alpha Expressions
There are a variety of different `AlphaExpression` sub-classes.

TODO: Discuss them.

## Visitors

TODO: discuss the node interfaces and the visitor classes.

## Miscellaneous

TODO: discuss things like calculator expressions, packages, and the "Use..." or "External..." nodes.

## Context and Expression Domains

TODO: discuss these. Also, this section should probably be higher up in the document.