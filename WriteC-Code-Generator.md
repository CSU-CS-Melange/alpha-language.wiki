The WriteC code generator is used to produce "demand-driven" C code that represents a given Alpha system. Being "demand-driven", we will compute answers only when they are needed. Thus, you don't need to provide a schedule for when each data point is being scheduled. This wiki page provides an overview of how the code generator works, a short example on its usage, and a discussion on the architecture and design of the generator.

# WriteC Code Generator Usage

The WriteC code generator works as a small set of steps, each of which can be accessed by a single class:

1. The `alpha.loader.AlphaLoader` class parses an Alpha file and produces an abstract syntax tree (AST) representing the code.
   1. This isn't technically part of the code generator, but it's worth noting anyways.
   2. There is an Xcore file describing the Alpha AST in the `alpha.model` package.
2. The `alpha.codegen.writeC.SystemConverter` class converts the Alpha AST into a custom, simplified C AST.
   1. The simplified C AST is also described using Xcore, and is found in the `alpha.codegen` package.
3. The `alpha.codegen.ProgramPrinter` class takes in the simplified C AST and prints it to a string.
4. Java has many built-in classes for writing strings to files, such as the `FileWriter` class.
   1. Again, this is certainly not part of the code generator, but it's worth noting.

The following Xtend code shows a function which glues these pieces together in a convenient way. The equivalent Java code is found [below](#example-code-in-java).

```xtend
package example.codegen

import alpha.codegen.ProgramPrinter
import alpha.codegen.writeC.SystemConverter
import alpha.loader.AlphaLoader
import java.io.FileWriter

class CodeGenExample {
    def static void generateCode(String alphaFile, String systemName, String outputFile) {
        val root = AlphaLoader.loadAlpha(alphaFile)
        val system = root.getSystem(systemName)
        val program = SystemConverter.convert(system)
        val code = ProgramPrinter.print(program).toString

        val writer = new FileWriter(outputFile)
        writer.write(code)
        writer.close
    }
}
```

# Code Generator Architecture and Design

TODO

# Example Code in Java

This is the same example as [above](#writec-code-generator-usage), but in Java instead of Xtend.

```java
package example.codegen;

import alpha.codegen.Program;
import alpha.codegen.ProgramPrinter;
import alpha.codegen.writeC.SystemConverter;
import alpha.loader.AlphaLoader;
import alpha.model.AlphaRoot;
import alpha.model.AlphaSystem;
import java.io.FileWriter;

public class CodeGenExample {
    public static void generateCode(String alphaFile, String systemName, String outputFile) throws IOException {
        AlphaRoot root = AlphaLoader.loadAlpha(alphaFile);
        AlphaSystem system = root.getSystem(systemName);
        Program program = SystemConverter.convert(system);
        String code = ProgramPrinter.print(program).toString();

        FileWriter writer = new FileWriter(outputFile);
        writer.write(code);
        writer.close();
    }
}
```