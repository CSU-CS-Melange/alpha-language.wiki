The WriteC code generator is used to produce "demand-driven" C code that represents a given Alpha system. Being "demand-driven", we will compute answers only when they are needed. Thus, you don't need to provide a schedule for when each data point is being scheduled. This wiki page provides an overview of how the code generator works, a short example on its usage, and a discussion on the architecture and design of the generator.

# WriteC Code Generator Usage

The WriteC code generator works as a small set of steps, each of which can be accessed by a single class:

1. The `alpha.loader.AlphaLoader` class parses an Alpha file and produces an abstract syntax tree (AST) representing the code.
   - This isn't technically part of the code generator, but it's worth noting anyways.
   - There is an Xcore file describing the Alpha AST in the `alpha.model` package.
1. The `alpha.codegen.demandDriven.WriteC` class converts the Alpha AST into a custom, simplified C AST.
   - The simplified C AST is also described using Xcore, and is found in the `alpha.codegen` package.
1. The `alpha.codegen.ProgramPrinter` class takes in the simplified C AST and prints it to a string.
1. Java has many built-in classes for writing strings to files, such as the `FileWriter` class.
   - Again, this is certainly not part of the code generator, but it's worth noting.

The following Xtend code shows a function which glues these pieces together in a convenient way. The equivalent Java code is found below.

```xtend
package example.codegen

import alpha.codegen.BaseDataType
import alpha.codegen.ProgramPrinter
import alpha.codegen.demandDriven.WriteC
import alpha.loader.AlphaLoader
import java.io.FileWriter

class CodeGenExample {
    def static void generateCode(String alphaFile, String systemName, String outputFile) {
        val root = AlphaLoader.loadAlpha(alphaFile)
        val system = root.getSystem(systemName)

        // Data types are floats, and compatibility with the older AlphaZ wrappers is required.
        val program = WriteC.convert(system, BaseDataType.FLOAT, true)
        val code = ProgramPrinter.print(program).toString

        val writer = new FileWriter(outputFile)
        writer.write(code)
        writer.close
    }
}
```

<details>
<summary>Example code in Java</summary>

```java
package example.codegen;

import alpha.codegen.BaseDataType;
import alpha.codegen.Program;
import alpha.codegen.ProgramPrinter;
import alpha.codegen.demandDriven.WriteC
import alpha.loader.AlphaLoader;
import alpha.model.AlphaRoot;
import alpha.model.AlphaSystem;
import java.io.FileWriter;

public class CodeGenExample {
    public static void generateCode(String alphaFile, String systemName, String outputFile) throws IOException {
        AlphaRoot root = AlphaLoader.loadAlpha(alphaFile);
        AlphaSystem system = root.getSystem(systemName);

        // Data types are floats, and compatibility with the older AlphaZ wrappers is required.
        Program program = WriteC.convert(system);
        String code = ProgramPrinter.print(program).toString();

        FileWriter writer = new FileWriter(outputFile);
        writer.write(code);
        writer.close();
    }
}
```

</details>


# Implementation Details

The demand-driven code generator is implemented as three parts:

1. `WriteCTypeGenerator`: implements the `TypeGeneratorBase` and gets the data type for Alpha variables.
1. `WriteCExprConverter`: extends the `ExpressionConverter` to support `ReduceExpressions`.
1. `WriteC`: implements the `CodeGeneratorBase` to specify the final details of the demand-driven code.


## The `WriteCTypeGenerator` Class

This class generates data types in one of two ways. If compatibility with the older AlphaZ system is not required, then all variables will be _linearized_. This means that a linear array of memory is allocated, and the memory macro uses the variable's indices to determine where the data is stored. Because of this, all variables are simply a 1D array.

If compatibility is required, then inputs and outputs are assumed to be generated via the bounding box approach of the older AlphaZ system. This means that, if the Alpha variable has $n$ indices, the C variable is an $n$-dimensional array. The only exception to this is for scalars, which are treated as if they're 1D (just with a single data point).


## The `WriteCExprConverter` Class

This adds support for converting `ReduceExpressions` into C AST nodes. This is done in two steps:

1. Create a function that evaluates a single output of the reduction, then add it to the program.
1. Emit a call to this function where the `ReduceExpression` was found.

At a high level, the function that computes the reduction is created as follows:

1. The new function declares a "reduction variable" and initializes it to the identity of the reduction operator.
    - E.g., for a summation, it'll initialize to 0.
1. A macro statement is added, which accumulates a single point in the reduction body into the reduction variable.
1. We construct the set of points that need to be reduced to produce the desired answer.
    1. We start with a copy of the reduction body's domain.
    1. Add a parameter to the domain for each index in the context domain outside the reduce expression.
    1. Add constraints to this set according to the projection function to limit the domain to only the points needed for the desired output.
1. This set is provided to the `alpha.codegen.isl.LoopGenerator` to create a loop nest that calls the macro for all points in the reduction body.
    1. Since this is demand-driven code, there is no schedule, so the order of points visited is arbitrary.
    1. Since `isl` needs a schedule though, we just use the identity function, which results in visiting the points in lexicographic order.
1. Finally, the reduction variable is returned.


## The `WriteC` Class

This class finishes the implementation details needed by the `CodeGeneratorBase` class. Most of this has to do with generating the following:

1. Memory macros for reading/writing the global variables.
1. The functions that evaluate a local or output Alpha variable, including cycle detection.
1. The statements in the entry point function that call `malloc` for local Alpha variables and the flags variables used for cycle detection.
1. The statements that evaluate all points in all output Alpha variables.
    1. This is done by adding a loop for each output variable that calls the evaluation function for that variable at all points in the loop.
    1. `isl` is used to generate these loop nests. Points are visited in the default lexicographic order, as there is no schedule.