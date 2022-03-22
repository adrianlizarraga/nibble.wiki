# Introduction
**The Nibble programming language is far from complete. This document is only an initial/incomplete draft that will change significantly as the language develops.**

I really like programming in C. Nibble is meant to be my own reinterpretation of the C programming language, with some quality-of-life improvements thrown in.

### Elevator pitch
- **Order-independent declarations**: Procedures and types can be declared in any order.
```c
proc add_vec3(a : Vec3, b : Vec3) => Vec3 {
    r : Vec3 = {x = a.x + b.x, y = a.y + b.y, z = a.z + b.z};
    
    return r;
}

struct Vec3 {
    x : int;
    y : int;
    z : int;
}
```
- **Module import system (similar to ES6)**: Code is packaged into units called `modules`. A module can determine which symbols are exported. Both the importer and exporter can freely rename symbols for convenience.
- **Type inference**: The type of a variable can be inferred from the assigned value. Note, however, that this is still a statically-typed programming language with all the associated guarantees.
- **Multiple return values**: A procedure can return multiple values by using tuples (i.e., anonymous struct types).
- **Type-safe variadic procedures**: Variadic procedures know the number of variadic arguments and their types.
- **Arrays and slices**: Arrays do not automatically decay to pointers in an expression context. Instead, arrays are treated just like structs, i.e., the programmer can pass and assign arrays by value. Arrays can be implicitly converted to _array slices_, which contain a pointer to the data and the number of elements. See [C's Biggest Mistake](https://digitalmars.com/articles/C-biggest-mistake.html).
- **Variables are initialized to zero by default**: All variable declarations are automatically initialized to zero. This helps prevent usage of uninitialized memory, which is an incredibly common and harmful bug. Note that a programmer must now explicitly indicate that a variable is uninitialized via the `---` value.

Nibble retains parts of C's type system (integer promotion and usual arithmetic conversions). The calling convention (arrays being an exception), type sizes, and type alignments also remain largely unchanged.

# Standard library
Nibble does not yet have a standard library. The compiler-generated executable doesn't link with the C library, so even the standard libc is not yet available. In the future, Nibble will provide its own standard library, and probably also provide bindings for the (statically-linked) [musl libc](https://www.musl-libc.org/).

In the meantime, Nibble provides two builtin procedures that enable reading/writing from/to the standard output. These procedures do not require any explicit imports and are simple wrappers around OS-specific system calls.

#### Write to STDOUT
The `#writeout` procedure writes a buffer of bytes to the standard output.

Procedure signature:
```c
proc #writeout(buf: ^char, size: usize) => ssize;
```
Example usage:
```c
var num_written : ssize = 0;

num_written = #writeout("Hi", 2); // Writes the bytes 'H' and 'i' to stdout
```
#### Read from STDIN
The `#readin` procedure reads a buffer's worth of bytes from the standard input.

Procedure signature:
```c
proc #readin(buf: ^char, size: usize) => ssize;
```
Example usage:
```c
var buf : [2]char;
var num_read : ssize = 0;

num_read = #readin(buf, 2); // Reads at most 2 bytes from stdin
```
# Comments
Nibble supports line comments:
```c
var a: int = 0; // This is a line comment
```

Nibble properly supports nested multi line comments (unlike C or this markdown page):
```java
/* 
   Hmmmmmm
   /* Nested */
   Ohhhhhh
   var a := 0; /* type inference! */
*/
```

# Primitive types
| Type  |     C equivalent    |           Notes          |
| ----- | ------------------- | ------------------------ |
| void  | void                |   |
| u8    | uint8_t             |   |
| s8    | int8_t              |    |
| u16   | uint16_t            | |
| s16   | int16_t             |    |
| u32   | uint32_t            |   |
| s32   | int32_t             |   |
| u64   | uint64_t            |  |
| s64   | int64_t             |  |
| usize | size_t              |  |
| ssize | ssize_t             |  |
| uchar | unsigned char       |  |
| schar | signed char         |  |
| char  | char                |  |
| int   | int                 |  |
| uint  | unsigned int        |  |
| long  | long                |  |
| ulong | unsigned long       |  |
| llong | long long           |  |
| ullong | unsigned long long |  |
| f32   | float               | _TODO_ |
| f64   | double              | _TODO_ |

# Integer literals
For the most part, Nibble retains C's conventions for integer literals.

The following variables are initialized to the same value (different bases):
```c
var dec: int = 42;
var oct: int = 052;
var hex: int = 0x2a;
var HEX: int = 0x2A;
var bin: int = 0b101010;
```

Integer literals can be suffixed with `U` or `L` (case-insensitive) to influence the literal's type. The following table, which is similar to C99, shows the allowed types for integer constants with a given base and suffix. The type of the integer literal is the first allowed type into which the value fits.

| Suffix       | Decimal base              | Other bases                                       |
| ------------ | ------------------------- | --------------------------------------------------|
| _None_       | `int`, `long`, `llong`    | `int`, `uint`, `long`, `ulong`, `llong`, `ullong` |
| `U`          | `uint`, `ulong`, `ullong` | `uint`, `ulong`, `ullong`                         |
| `L`          | `long`, `llong`           | `long`, `ulong`, `llong`, `ullong`                |
| `U` and `L`  | `ulong`, `ullong`         | `ulong`, `ullong`                                 |
| `LL`         | `llong`                   | `llong`, `ullong`                                 |
| `U` and `LL` | `ullong`                  | `ullong`                                          |

# Type conversions
Similar to C, but requiring more explicit casts when truncating. _TODO_
## Implicit
_TODO_
## Explicit
_TODO_

# Arrays/strings
Nibble arrays are also similar to C arrays. Nibble currently supports array initializers, but does not yet support compound literals (i.e., anonymous objects).

```c
// Uninitialized array of 3 ints
var buf1 : [3]int;

// Array of 4 ints. Initialized with an array initializer.
// Array length is inferred from the number of elements in the
// initializer
var buf2 : []int = {0, 1, 2, 3}; 

// Array of 6 ints: 0, 0, 0, 0, 0, 10
var buf3 : []int = {0, [5] = 10}; 
```
Nibble uses null-terminated strings, as in C. String literals are automatically stored in readonly memory.

```c
// foo points to readonly string.
var foo : ^char = "Hello";

// A copy of "World" is stored in the bar array. (Like in C).
var bar : []char = "World";
```

# The main procedure
Every Nibble program must define a `main` procedure that serves as the designated entry point of the program. The `main` procedure can be declared using two different type signatures:

### No arguments; returns an `int`
```c
proc main() => int {
    return 0;
}
```

### Accepts command-line arguments; returns an `int`
```c
proc main(argc : int, argv: ^^char) => int {

}
```
_or_

```c
proc main(argc : int) => int {

}
```
# Declarations
## Variables
A variable represents a memory location (volatile by default).
```c
// Uninitialized variable declaration (initialized to 0 if global)
var count0 : s32;

// Initialized variable with an explicit type
var count1 : s32 = 100;

// Initialized variable with inferred type.
var count2 := 100;
```
## Constants
Constants are compile-time constant values that are not stored in memory. Constants are essentially typed `#define`s.

```c
// Constant with an explicit type
const MAX_LEN : s32 = 100;

// Constant with inferred type.
const MAX_LEN2 := 100;
```
## Procedures
Procedures are currently very similar to C functions, but will change drastically as features (generics, default args, etc.) are introduced. Variadic procedures have not yet been added to Nibble.

```c
proc foo() {
    // Does not return a value
}

proc foo2() => void {
    // Does not return a value
}

proc bar(a: u8, b: usize) => usize {
    // Must return a usize
}
```
## Typedefs
Typedef declarations create an alias of a builtin or custom type.

```c
typedef uint8_t = u8;
#static_assert(#sizeof(uint8_t) == #sizeof(u8), "`uint8_t` is an alias of `u8`");
```
## Enums
Nibble enums support explicit typing. If a type is not specified, the enum defaults to `int`. Enums constants are namespaced with the enum name.

```c
enum Color : s8 { // Each enum item is a `s8`
    BLACK = 0,    // Can assign a value, like in C
    RED,
    BLUE,
    GREEN
}

#static_assert(#sizeof(Color) == 1);

proc main() => int {
    var car_color: Color = Color::Red;

    return car_color; // 1
}
```
## Structs
Struct declarations in Nibble are currently similar to C structs. The same default alignment and padding rules apply.

Note that Nibble uses the same "field access" operator (`.`) for **both** pointers to structs and regular struct variables. Struct initializers are not _yet_ in the language.

```c
struct Vec3 {
    x : int;
    y : int;
    z : int;
}

proc main() => int {
    #writeout("Structs\n", 8);

    var v : Vec3;
    v.x = 10;

    var p_v : ^Vec3 = ^v;
    p_v.y = 20; // '->' is not used!

    (*p_v).z = 30; // Shows that 'p_v' is still a pointer

    // 10 + 20 + 30 = 60
    return v.x + p_v.y + (*p_v).z;
}
```
## Unions
Union declarations in Nibble are currently similar to C unions. The same default alignment rules apply.

Note that Nibble uses the same "field access" operator (`.`) for **both** pointers to unions and regular union variables. Union initializers are not _yet_ in the language.

```c
union Value {
    _u8: u8;
    _s8: s8;
    _u16: u16;
    _s16: s16;
    _u32: u32;
    _s32: s32;
    _u64: u64;
    _s64: s64;
}

var g_val : Value;

proc main() => int {
    var val : Value;
    var p_val : ^Value = ^val;
    p_val._s32 = 20; // '->' is not used!

    g_val._u64 = 10;

    return g_val._u8 + g_val._u16 + p_val._s32; // 40
}
```

# Statements
## if
Nibble `if` statements are currently identical to C if-statements.
```c
// If without an else
if (val > 0) {
    // Do something
}

// If-else
if (foo == 1) {
    // Hmmm
}
else {
    // Huh
}

// If-else if-else chain
if (bar == 2) {
    // Do stuff
}
else if (bar == 42) {
    // Other stuff
}
else {
    // Last resort
}
```
## switch
_TODO_

## while
Nibble `while` statements are currently identical to those in C.

```c
while (keep_going) {
    var a: int = 10;
    // Do stuff
}
```
## do-while
Nibble `do-while` statements are currently identical to those in C.

```c
do {
    var a: int = 10;
    // Do stuff
} while (keep_going);
```
## for
_TODO_

## continue
Continue statements are currently identical to C continue statements. In the future, continue statements will be able to target labeled loops.

```c
while (i < len) {
    if (i % 2) {
        continue; // Skip odd `i` vals
    }

    // Stuff.

    i = i + 1;
}
```

## break
Break statements are currently identical to C break statements. In the future, break statements will be able to break out of labeled loops.

```c
while (i < len) {
    // Stuff.

    if (abort) {
        break;
    }

    // More stuff.
}
```

## goto
_TODO_

## return
Return statements are currently identical to C return statements. In the future, return statements will be able to return multiple values.

```c
proc foo(var a: int) => int {
    return a + 0xbeef;
}
```
## static_assert
Static assertions end compilation with a custom error message if the specified condition does not evaluate to `true`. Static assertions run during compilation, and thus require a **constant** condition that can be evaluated at compile-time.

The following example uses a static assertion at the global scope to check that the `int` type is the desired size. Note that static assertions can be placed in any scope.
```c
#static_assert(#sizeof(int) == 4, "Expect `int` to be 4 bytes");

proc main() => int {
    // Stuff that expects an int to be 4 bytes
}
```

Static assertions in Nibble can appear "out of order":
```c
// This still works even if `myint` is declared after the static assertion.
#assert(#sizeof(myint) == 4); 

typedef myint = s32; // Create a new type, called `myint`, that is an alias of `s32`.
```

# Expressions
## Binary operators
### Divmod operator
Some architectures, such as x86_64, compute both the quotient and remainder with a single instruction. The divmod `/%` operator returns both the quotient and remainder of a division operation. The result is an array of two elements of the common type (see usual arithmetic conversions).


```c
proc main() => int {
    var a : int = 17;
    var b : int = 10;

    var c := a /% b; // Returns an array of 2 elements.
    #static_assert(#length(c) == 2);

    // 1 + 7 + 2 = 10
    return c[0] + c[1] + (62 /% 20)[1];
}
```

# Built-ins
## ret_type
The compile-time expression `#ret_type` can be used to obtain the return type for current procedure or any other procedure in the program.

```c
proc vec3(x: int, y: int, z: int) => {x: int; y: int; z: int} {
    var v : #ret_type = {x, y, z}; // #ret_type may be more convenient than writing the full type.

    return v;
}

// Will not compile: #ret_type (without arg) must be used inside a procedure.
//var inv : #ret_type = 10;

proc main() => int {
    // Can pass an expression to #ret_type() to get the return type for any procedure.
    var v : #ret_type(vec3) = vec3(1, 2, 3);

    #static_assert(#typeid(#typeof(v)) == #typeid({int; int; int;}));

    // Will not compile: variable `not_a_proc` is not a procedure.
    //var not_a_proc : int = 2;
    //var v2 : #ret_type(not_a_proc) = 10;

    // 1 + 2 + 3 = 6
    return v.x + v.y + v.z;
}
```
# Module import/export system
A module is a unit of code that can export symbols and import symbols from other modules.

### Syntax
The syntax is similar to the javascript ES6 import/export syntax: https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Modules

```js
// Imports all exported symbols from strings.nib in a local namespace called Strings.
import "./strings.nib" as Strings;

var num_chars : usize = Strings::len("Hello");
```

```js
// Imports all exported symbols from strings.nib directly into this module's global namespace.
import "./strings.nib"; 

var num_chars : usize = len("Hello");
```

```js
// Imports the len and cpy procedures directly into this module's global namespace.
import {len, cpy} from "./strings.nib"; 

var num_chars : usize = len("Hello");
```

```js
// Imports the len and cpy procedures into a local namespace call Strings.
import {len, cpy} from "./strings.nib" as Strings; 

var num_chars : usize = Strings::len("Hello");
```

```js
// Imports and renames the len and cpy procedures directly into this module's global namespace.
import {len as my_len, cpy as my_cpy} from "./strings.nib"; 

var num_chars : usize = my_len("Hello");
```

```js
// Imports and renames the len and cpy procedures directly into a local namespace called Strings.
import {len as my_len, cpy as my_cpy} from "./strings.nib" as Strings; 

var num_chars : usize = Strings::my_len("Hello");
```

The `@exported` declaration decorator marks individual symbols as exported.

```js
@exported
var global_id: u64 = 0xdeadbeef;

@exported
proc do_thing(a : int) => int {
    // ...
}

// Not exported
proc internal_computation() {
   // ...
}
```

Nibble also supports an explicit export statement with optional renaming:
```js
export { do_other_thing, global_id as ID };
```

A later PR will probably add aggregating exports (export directly from an import):
```js
export "./submodule.ni";
export { update_world } from "./renderer.nib";
```
### Module paths
The path strings used to locate modules in import/export statements fall into two general categories.
- **Relative paths** begin with either `./`, `../`, or `/`.
  - `./<module>`: The module is located in the same directory as the importing file
  - `../<module>`: The module is located in the importing file's parent directory (one level up).
  - `/<module>`: The module is located in the root of the module path tree (i.e., in the same directory as main.nib)
- **Absolute paths** consist solely of the module name. The intention is to import modules in a separate `nibble_modules` directory. These are not yet supported.
  - Ex: `import "std";`

# Include files
Nibble also supports simple #include statements, which are meant to be used within modules to essentially inline one file into another. Because nibble has order-independent declarations, the location of the include statement within the file doesn't matter, unlike C. Nibble is also able to detect cyclic includes.

### Syntax

**internal.nib**
```c
proc foo() => {
   // ...
}
```
**main.nib**
```c
#include "./internal.nib"; // Acts as if the file's contents appeared inline.

proc main() => int {
    foo();
    return 0;
}
```