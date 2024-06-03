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
Compilers (including this one) make heavy use of the "visitor" design pattern.
In short, a visitor is a class which walks through an AST (or a part of it) to accomplish some task.
There are individual methods for each type of node that could be in the AST so the behavior can be tailored to that type of node.
For general information on the visitor pattern, seethe links below, or read the associated chapter of the ["Design Patterns book"](https://books.google.com/books/about/Design_Patterns.html?id=6oHuKQe3TjQC.).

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

## Context and Expression Domains

TODO: discuss these. Also, this section should probably be higher up in the document.