# Introduction
The Nibble programming language is far from complete, so this document will change significantly as the language develops.

Nibble is meant to be an opinionated reinterpretation of the C programming language. Nibble aims to remain familiar to C programmers while offering features that hopefully make programming a _simpler_ experience.

### What is the same?
For better or worse, Nibble retains C's type system (integer promotion, usual arithmetic conversions, c-strings, arrays, etc.). The calling conventions, type sizes, and type alignments also remain largely unchanged.

### What changed?
For now, type qualifiers, such as `const`, are removed for the sake of simplicity. This is an experiment (like in Golang), and is subject to change. The syntax has also changed. Although this is entirely subjective, the new syntax seems to be more consistent and easier to parse. However, syntax is not final and will change.

### What has been added?
Nibble allows global declarations (variables, procedures, types, etc.) to be appear in any order. The compiler can properly reorder declarations during type-checking, and detects invalid dependency cycles. Nibble also adds an actual import/export module system that is roughly similar to ES6. Both of these features make compiling programs easier because the compiler can automatically discover project files and reorder declarations as necessary.

Additionally, the import/export system allows programmers to introduce namespaces and rename imported symbols, which just feels necessary.

Other features include type-inference, default procedure arguments (_TODO_), generics (_TODO_), etc.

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


# Arrays/pointers
TODO

# The main procedure
TODO

# Integer literals
TODO

# String literals
TODO

# Statements
## if
## switch
## while
## do-while
## for
## continue
## break
## goto
## return

# Declarations
## variables
## constants
## procedures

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