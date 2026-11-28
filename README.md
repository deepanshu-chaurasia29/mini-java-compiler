# MiniJava Compiler

![Build](https://github.com/deepanshu-chaurasia29/mini-java-compiler/actions/workflows/build.yml/badge.svg)

A compiler for **MiniJava**, a small Java-like language, written from scratch in **Java 21**.
It reads a `.mj` file, checks it, translates it into instructions for a custom stack-based
virtual machine (**MiniVM**), and runs them.

Every stage is written by hand. There is no ANTLR, no ASM and no other compiler library.
The goal of the project is to understand how a compiler works inside.

## How it works

```text
Source (.mj) -> Lexer -> Parser -> AST -> Semantic Analyzer -> Code Generator -> MiniVM -> Output
```

| Stage | What it does |
|---|---|
| **Lexer** | Reads the text character by character and makes tokens, with line and column |
| **Parser** | A hand-written recursive-descent parser that builds an Abstract Syntax Tree (AST) |
| **Semantic Analyzer** | Checks that the program makes sense: declared variables, no duplicates, types |
| **Code Generator** | Turns the AST into readable instructions |
| **MiniVM** | A stack-based virtual machine that runs the instructions |

## Example

```java
// hello.mj
int age = 21;
int marks = 85;

print(age);
print(marks);
print(10 + 20 * 3);
```

```text
$ java -jar target/minijava-compiler.jar examples/hello.mj
21
85
70
```

See how the source code is translated with `--show-code`:

```text
$ java -jar target/minijava-compiler.jar --show-code examples/hello.mj
  0  PUSH 21
  1  STORE age
  2  PUSH 85
  3  STORE marks
  4  LOAD age
  5  PRINT
  6  LOAD marks
  7  PRINT
  8  PUSH 10
  9  PUSH 20
 10  PUSH 3
 11  MUL
 12  ADD
 13  PRINT
21
85
70
```

Errors show the stage, the line and the column:

```text
[Syntax Error] line 1, column 10: Expected ';' after the variable declaration, but found 'print'
[Semantic Error] line 2, column 11: Variable 'b' is not declared
[Runtime Error] instruction 2 (DIV): Division by zero
```

## Getting started

You need **JDK 21** and **Maven**.

```text
mvn clean package
java -jar target/minijava-compiler.jar examples/hello.mj
```

### Command line options

| Option | What it shows |
|---|---|
| `--tokens` | The tokens made by the lexer, then stops |
| `--ast` | The syntax tree, then stops |
| `--show-code` | The generated instructions, then runs the program |

Exit codes: `0` success, `1` error in the MiniJava program, `2` wrong usage.

## The MiniJava language (version 1)

```java
int x = 5;          // variable declaration (the only type is int, 32-bit)
x = x * 2 + 1;      // assignment
print(x);           // print a value
print(-(x + 3) / 2);
```

| Operators (strongest first) | Meaning |
|---|---|
| `( )` | Grouping |
| `-` (in front of a value) | Negative |
| `*` `/` | Multiply, divide (division cuts toward zero) |
| `+` `-` | Add, subtract |

Comments start with `//`. The words `if`, `else` and `while` are reserved for version 2.

## Project structure

```text
src/main/java/com/deepu/minijava/
  Main.java        command line entry point
  lexer/           Token, TokenType, Lexer
  parser/          Parser
  parser/ast/      AST nodes and AstPrinter
  semantic/        Type, Symbol, SymbolTable, SemanticAnalyzer
  codegen/         Instruction, CodeGenerator
  vm/              MiniVM
  diagnostics/     CompileException and the error types
```

## Testing

```text
mvn test
```

The project has 133 JUnit 5 tests: unit tests for every stage, and end-to-end tests that
run whole programs.

## Documentation

- [Software Requirements Specification](docs/SRS.md)
- [Design and Architecture](docs/design.md)

## Roadmap

| Version | Features | Status |
|---|---|---|
| 1 | Integer variables, arithmetic, print, comments, errors, MiniVM | Done |
| 2 | Booleans, comparisons, `if`, `else`, `while`, blocks, scopes | Planned |
| 3 | Functions, parameters, return values | Planned |
| 4 | Classes and objects | Optional |
| Advanced | Real JVM bytecode | Optional |

## License

MIT. See [LICENSE](LICENSE).