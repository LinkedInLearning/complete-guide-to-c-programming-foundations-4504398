# Variables

### Data Types

The four basic primitive types in C:

| Type     | Format specifier | Description                        | Example literal |
|----------|------------------|------------------------------------|-----------------|
| `char`   | `%c`             | Single character (1 byte)          | `'A'`           |
| `int`    | `%d`             | Integer                            | `25`            |
| `float`  | `%f`             | Single-precision floating point    | `0.25`          |
| `double` | `%f` / `%lg`     | Double-precision floating point    | `2500000.0`     |

```c++
char a = 'A';
int b = 2;
float c = 0.25;
double d = 2500000.0;
```

### Variable Naming Rules

- Must start with a letter or underscore
- Can include letters, digits, and underscores — no spaces
- Case-sensitive
- Cannot use C keywords (`return`, `int`, etc.) or standard function names (`puts`, `printf`, etc.)

```c++
int i123456789;        // valid: starts with a letter
int looping_value;     // valid: underscores allowed
int modemOnlineDetect; // valid: camelCase
char return;           // invalid: 'return' is a keyword
int puts;              // invalid: 'puts' is a function name
```

### Variable Declaration and Initialization

Variables can be declared first and assigned later, or declared and initialized in one line.

```c++
// declare then assign
int a;
a = 25;

// declare and initialize
int b = 25;
```

An uninitialized variable holds an undefined (garbage) value.

### String Literals

- Character arrays are used as strings
- Contained within double quotes
- Everything between the double quotes is part of the string
- A double quote within a string must be escaped: `\"`
- Strings terminate with the null character, `\0`
- The null character is added automatically to a string literal
- When manipulating strings in your code, use the null character terminator

```c++
char string[] = "I'm literally a string.\n";
puts(string);

// char array initialized manually — must include '\0'
char greetings[4] = { 'H', 'i', '\x21', '\0' };
puts(greetings);
```

### Output Functions

| Function         | Description                                        |
|------------------|----------------------------------------------------|
| `printf(fmt, …)` | Formatted output to stdout                         |
| `puts(str)`      | Prints a string followed by a newline              |
| `putchar(ch)`    | Prints a single character                          |

```c++
puts("Greetings, programmer!");   // adds '\n' automatically
putchar('H'); putchar('\n');
printf("Value: %d\n", 42);
```

### Conversion Specifiers (Format Specifiers)

| Specifier  | Description                                           |
|------------|-------------------------------------------------------|
| `%d`, `%i` | Integer as a decimal                                  |
| `%u`       | Unsigned integer                                      |
| `%f`       | Floating point (float, double)                        |
| `%e`, `%E` | Scientific notation (lowercase e, uppercase E)        |
| `%g`, `%G` | Floating-point or scientific output for large numbers |
| `%c`       | Single character                                      |
| `%s`       | String                                                |
| `%x`, `%X` | Hexadecimal (lowercase, uppercase)                    |
| `%o`       | Octal                                                 |
| `%p`       | Memory address in hexadecimal                         |
| `%zu`      | Memory size (of `size_t` value)                       |
| `%%`       | Outputs the `%` character                             |

#### Precision and Width

Use `%.Nf` to control decimal places, and `%Nd` for minimum field width.

```c++
float pi = 3.14159;
printf("%.2f\n", pi);   // 3.14
printf("%3d\n", 7);     // "  7" (right-aligned, width 3)
```

### Constants

Two ways to define a constant:

```c++
// const keyword — type-safe, respects scope
const int count = 4;
const float ratio = 3.0 / 4.0;

// #define macro — replaced by preprocessor before compilation
#define MAX 20
```

Prefer `const` when a type matters; use `#define` for values shared across functions or files.

### Numeric Literals

#### Type suffixes

```c++
long x    = 100L;   // L suffix → long
unsigned y = 17U;   // U suffix → unsigned
float z   = 3.0F;   // F suffix → float
```

#### Hexadecimal and Octal

```c++
// hexadecimal: prefix 0x
printf("0x%X = %d\n", 0x1F, 0x1F);   // 0x1F = 31

// octal: prefix 0
printf("0%o = %d\n", 017, 017);       // 017 = 15
```

#### Scientific notation

```c++
printf("%f\n", 2.5E6);    // 2500000.000000
printf("%f\n", 2.5e-6);   // 0.000003
```

### Input Functions

| Function                    | Description                                          |
|-----------------------------|------------------------------------------------------|
| `scanf(fmt, &var)`          | Reads formatted input from stdin                     |
| `fgets(buf, size, stdin)`   | Reads a line into a buffer (safer than `gets`)       |
| `strtol(buf, NULL, base)`   | Converts a string to a `long` integer                |

```c++
char buffer[32];
printf("Type your name: ");
fgets(buffer, 32, stdin);
printf("Hello, %s", buffer);

// safe integer input via fgets + strtol
char input[16];
fgets(input, 16, stdin);
int lv = strtol(input, NULL, 10);
```

### Storage Class

Sets a variable's scope — defines the variable's availability to other functions.

| Keyword    | Scope / Lifetime                                                              |
|------------|-------------------------------------------------------------------------------|
| `auto`     | Local to a function; released from memory when the function returns (default) |
| `static`   | Local to a function but retains its value between calls                       |
| `extern`   | Declared outside any function; available to all functions in the program      |

```c++
// extern: declared globally, shared across functions
int a, b;

void sum(void) {
    extern int a, b;
    a = 91; b = 7;
    printf("%d + %d = %d\n", a, b, a + b);
}
```

> `static` inside a function persists across calls. A `static` global variable limits visibility to the current file.

### Type Casting

Explicit type casting converts a value from one type to another.

```c++
int a = 100, b = 7;
printf("%d / %d = %d\n", a, b, a / b);        // integer division: 14
printf("%f\n", (float)a / b);                  // cast to float: 14.285714
```

Implicit (automatic) casting occurs when a smaller type is used where a larger type is expected.

### The typedef keyword

- The `typedef` keyword defines new (alias) data types.
- Format: `typedef <data_type> <new_name>;`

```c++
typedef float radius;
radius a = 27.5;
printf("Area: %.2f\n", a * a * 3.1415926);
```

`time_t` from `<time.h>` is itself a typedef — typically an alias for `long`:

```c++
#include <time.h>

time_t now;
time(&now);
printf("%s", ctime(&now));
```
