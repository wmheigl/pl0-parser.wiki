# PL/0 Compiler Construction Tutorial

Welcome to the PL/0 compiler construction project! This tutorial will walk you through building a compiler for PL/0, a simplified programming language designed for educational purposes. The project demonstrates fundamental compiler construction concepts while remaining manageable in scope.

## What is PL/0?

PL/0 is a simplified version of the Pascal programming language, created by Niklaus Wirth for teaching compiler construction and described in his 1986 book *Compilerbau*. It includes basic programming constructs like:
- Constants and variables
- Procedures
- Basic arithmetic operations
- Control structures (if/while)
- Input/output operations

## Project Structure

Our compiler is organized into several key components:

```
.
├── CMakeLists.txt           # Build configuration
├── src/                     # Source code
│   ├── scanner.l           # Lexical analyzer (Flex)
│   ├── parser.y            # Parser (Bison)
│   ├── ast.h/c             # Abstract Syntax Tree
│   ├── semantic.h/c        # Semantic analysis
│   └── type_check.h/c      # Type checking
└── tests/                  # Test suite
```

## Core Components

### 1. Lexical Analysis (scanner.l)

The lexical analyzer, implemented using Flex, breaks down the source code into tokens. It recognizes:
- Keywords (CONST, VAR, PROCEDURE, etc.)
- Identifiers
- Numbers
- Operators and punctuation

Example token definitions:
```lex
"CONST"                 { return TOK_CONST; }
"VAR"                   { return TOK_VAR; }
[0-9]+                  { yylval.value = atoi(yytext); return TOK_NUM; }
[a-zA-Z][a-zA-Z0-9]*    { yylval.name = strdup(yytext); return TOK_IDENT; }
```

### 2. Parsing (parser.y)

The parser, implemented using Bison, recognizes the PL/0 grammar and builds an Abstract Syntax Tree (AST). Key grammar rules include:

```yacc
program : block DOT
        ;

block   : constants variables procedures statement
        ;

statement
    : IDENT ASSIGN expression
    | CALL IDENT
    | READ IDENT
    | WRITE expression
    | BEGIN statement statement_list END
    | IF condition THEN statement
    | WHILE condition DO statement
    ;
```

### 3. Abstract Syntax Tree (ast.h/c)

The AST represents the program's structure in memory. Each node represents a language construct:

```c
typedef enum {
    NODE_PROGRAM,
    NODE_BLOCK,
    NODE_CONST_DECL,
    NODE_VAR_DECL,
    NODE_PROC,
    // ... other node types
} NodeType;

typedef struct Node {
    NodeType type;
    struct Node *left;
    struct Node *right;
    struct Node *next;
    union {
        int value;      // For numbers
        char *name;     // For identifiers
        OpType op;      // For operators
    };
} Node;
```

### 4. Type Checking (type_check.h/c)

The type checker ensures operations are performed on compatible types. In PL/0, this mainly involves:
- Ensuring arithmetic operations use numeric operands
- Validating condition expressions
- Checking assignment compatibility

### 5. Semantic Analysis (semantic.h/c)

The semantic analyzer performs various checks:
- Symbol declaration and usage
- Scope rules
- Constant assignment validation
- Procedure calls

## Example Program

Here's a sample PL/0 program that computes a factorial:

```
VAR n, f;
PROCEDURE fact;
BEGIN
    IF n > 1 THEN
    BEGIN
        f := n * f;
        n := n - 1;
        CALL fact
    END
END;

BEGIN
    READ n;
    f := 1;
    CALL fact;
    WRITE f
END.
```

## Testing

The project includes comprehensive tests using Google Test:
- Lexer tests (test-lexer.cpp)
- Parser tests (test-parser.cpp)
- AST tests (test-ast.cpp)
- Semantic analysis tests (test-analysis.cpp)

To run the tests, first build the executable:
```bash
mkdir build && cd build
cmake ..
make
```
Now, you have two options, [CTest](https://cmake.org/cmake/help/book/mastering-cmake/chapter/Testing%20With%20CMake%20and%20CTest.html), which comes with CMake, and [GTest](https://google.github.io/googletest/):
- ```make test``` (uses CTest)
- ```./tests/run_test``` (uses GTest:)

Both have a number of command line options that can be listed with the ```--help``` flag.

Individual tests can be run be specifying the test class and test name like so:
- ```ctest -R --output-on-failure SemanticAnalysisTest.ComplexProgram```
- ```./tests/run_test --gtest_filter=SemanticAnalysisTest.ComplexProgram```

To rerun failed tests: ```ctest --rerun-failed --output-on-failure```

Both work together: GTest provides the detailed testing framework for C++ code, while CTest provides the higher-level test management and execution environment. Think of it this way:
- GTest is like writing the individual exam questions and grading criteria
- CTest is like the exam administrator who hands out the tests, manages time, collects results, and produces the final report

## Building the Project

The project uses CMake for build configuration. Main build steps:

1. Generate build files:
```bash
cmake -B build
```

2. Build the project:
```bash
cmake --build build
```

## Next Steps

Future enhancements could include:
1. Code generation
2. Optimization passes
3. Runtime environment
4. Extended language features

This compiler serves as a foundation for understanding more complex compiler concepts and can be extended to support additional features or target different platforms.