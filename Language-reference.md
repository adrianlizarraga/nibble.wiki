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
## import
## include

# Declarations
## variables
## constants
## procedures

