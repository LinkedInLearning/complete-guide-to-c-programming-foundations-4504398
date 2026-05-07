# Ch01

### The compiler
Creates an object code file based on the source code file. Object code file names end with the `.o` extension.

### C Preprocessor
- Prepares a source code file for compiling. `#include <stdio.h>`
- Uses preprocessor directives and is not C code
- Traditionally are listed in the program first
- Affected by comments: /**/ and //

#### defined preprocessor

`#define` and `#include` are the most commonly used directives.

| preprocessor | explain                                                                         | note                                                       |
|--------------|---------------------------------------------------------------------------------|------------------------------------------------------------|
| #define      | Used to define macros, which are often used as constants.                       | A `macro` replaces text in your code before compilation.   |
| #include     | Used to include the contents of another file, usually header files.             | Typically used to include standard or custom header files. |

*Predefined directives:*
`#define` `#error` `#include` `#elif` `#if` `#line`  
`#else` `#ifdef` `#pragma` `#endif` `#ifndef` `#undef`

### Header and Library

A header file provides declarations and interfaces, while a library provides the actual compiled implementations.

| Component                     | Role                                  |
|-------------------------------|---------------------------------------|
| Header (`.h`)                 | Declarations / interface              |
| Library (`.a`, `.so`, `.dll`) | Actual implementation / compiled code |

Compilation flow:

> A **linker** is a tool that combines compiled object files and libraries into a final executable program.

1. `#include <stdio.h>` → compiler learns about `printf`
2. Compile source code into object code
3. Linker connects `printf` calls to the real library implementation

ex)
```C
printf("Hello");
```
- The compiler translates your code into object code.
- The linker finds the actual implementation of `printf` in the C library and connects it to your program.
- Without the linker, the compiler would know `printf` exists, but your program could not actually call it.

#### Header files
- Contain function prototypes, definitions, macros, etc.
- The man page(documentation) describes which header file to include.
- A missing header file generates a compiler warning.

#### libraries
- Support the power of common C language functions
- C library functions reside in a library
- Missing libraries generate linker errors.
- A function's man page explains which library to use.