# Getting Started

## Running Jai

1. Download and extract the Jai compiler to a custom directory.
   * On Linux, you might consider `/opt/jai`
2. Set your environment to know how to find the `jai`-binary
   * for Windows, add the path to `jai.exe` to your `%PATH`.
   * On Linux, a symbolic link like `ln -s /path/to/jai/bin/jai /usr/bin/jai` will get you there.
3. Compile a Jai program via `jai main.jai`, given that there's a `main.jai` file in your current path.
4. Run the generated executable.

## Hello, World!

This horrific cliché of a initial program does nothing to express the actual power of any language, but it does serve as a convenient [crib](https://en.wikipedia.org/wiki/Known-plaintext_attack) to get an idea of what the language will look like and its baseline semantics.

```
#import "Basic";

main :: () {
    print("Hello, World!\n");
}
```

Save this to `hello.jai` and compile it with `jai hello.jai`. Then you should be able to run: `./hello` or `hello.exe` (depending on your OS).

Some basics, here:
 * `#import` imports a module, in this case the bundled module `Basic`.
 * Each and every Jai program must have a `main` function.
 * The `::` operator is used to define a constant. Top level functions are typically constant.
 * The syntax is pretty C-like in many regard. Statements are terminated with `;`.
 * The function `print` comes from the `Basic` library. More on it later!

By the way, comments are useful:
```
// Single line comment; starts at the slashes, ends at the end of line.
/*
 *  Multiline comment, starts at the opening /* and ends at the */ 
 *  But hey, here's something odd! In C or C++, the closing bit ^-- here would have ended the comment. 
 *  But in Jai, you can nest multiline comments.
 */
```

## Variables, types

Variables are defined using the `:=` operator, specifically:
```
name : type = value;
```

For example:
```
a : int = 3;
b : string = "hello";
```

While `name` obviously can't be skipped, either the type or the value can be. If you skip the type, it will be inferred from the provided value. If you skip the value, it will be initialized to whatever is the zero-equivalent for the type. For example:

```
a := 3;       // Inferred as int.
b := 3.1415;  // Inferred as float.
c := "hello"; // Inferred as string.
d : string;   // Defaults to empty string, "".
e : *u32;     // Defaults to a null pointer to a u32.
```

Jai comes with a number of basic types, along with some mechanisms to create custom types.

The basic types are:
 * `s8`, `u8`   - signed and unsigned 8 bit integers.
 * `s16`, `u16` - signed and unsigned 16 bit integers.
 * `s32`, `u32` - signed and unsigned 32 bit integers.
 * `s64`, `u64` - signed and unsigned 64 bit integers.
 * `float32`  - 32 bit floating point number.
 * `float64`  - 64 bit floating point number.
 * `string`   - a string!

Additionally, there are `int` which defaults to `s64` and `float` which defaults to `float32`. The type `void` also exists, but you'll probably use it less than in some other languages that have that type.

## Arrays

In addition to scalar variables, Jai supports both static and dynamic arrays, and array views. 

### Static arrays 

```
a : [4]u32;      // An array of 4 u32 integers.
b : [30]float64; // An array of 30 float64's.
```

### Dynamic arrays

```
a : [..]int;   // A dynamic array of integers.
b : [..]string;  // A dynamic array of strings.
```

## Flow control
### `if` statements

The basic conditional statement in Jai is similar to other languages:
```
if a == b  
    print("They're equal!\n"); 
else
    print("They're not equal!\n");
```
Unlike many other languages, the condition does not require parenthesis. Optionally, you can put a `then` after the condition. This can be convenient for visual separation in some cases. Like so:
```
if a == b then print("They're equal!\n"); 
```

The comparison operators are:
 * `==` - logical equivalence
 * `!=` - logical inequivalence
 * `<` - less than
 * `>` - greater than
 * `<=` - less than or equal
 * `>=` - greater than or equal

### `for` loops


## Functions


## Structures


## Polymorphism


## Compiler directives



## Modules
### Included modules

### External libraries

### Rolling your own

### Binding to other languages


## Metaprogramming
