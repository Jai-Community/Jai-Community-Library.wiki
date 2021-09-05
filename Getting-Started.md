# Getting Started

This is a simple guide to help you get started with Jai. It assumes that you've done at least some programming before, and will often state the differences between Jai and languages such as C or C++. As long as you're at least passingly familiar with imperative programming, you should be fine.

If you want to get in at the deep end, there are excellent and far more detailed guides in the `how_to/` directory that comes with the Jai compiler, as well as documentation for individual modules in the respective locations under `modules/` and some advanced examples under `examples/`.

## Running Jai

1. Download and extract the Jai compiler to a custom directory.
   * On Linux, you might consider `/opt/jai`
2. Set your environment to know how to find the `jai`-binary
   * for Windows, add the path to `jai.exe` to your `%PATH`.
   * On Linux, a symbolic link like `ln -s /path/to/jai/bin/jai /usr/bin/jai` will get you there.
3. Compile a Jai program via `jai main.jai`, given that there's a `main.jai` file in your current path.
4. Run the generated executable.

## Hello, World!

This horrific cliché of an initial program does nothing to express the actual power of any language, but it does serve as a convenient [crib](https://en.wikipedia.org/wiki/Known-plaintext_attack) to get an idea of what the language will look like and its baseline semantics.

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

## Variables, constants, and types

Variables are defined using the `:=` operator, which allows you to specify a type and a value for your new variable. Specifically:
```
name : type = value;
```

For example:
```
a : int = 3;
b : string = "hello";
```

We'll get into the details of the available types in a bit, but first, a bit more about this declaration syntax.

While `name` obviously can't be skipped, either the type or the value can be. If you skip the type, it will be inferred from the provided value. If you skip the value, it will be initialized to whatever is the zero-equivalent for the type. For example:

```
a := 3;         // Inferred as int.
b := 3.1415;    // Inferred as float.
c := "hello";   // Inferred as string.
d : string;     // Defaults to empty string, "".
e : *u32;       // Defaults to a null pointer to a u32.
f := #char "1"; // Inferred as s64. f has the value of the ASCII character '1'
```

Earlier, we mentioned the `::` syntax, which is used instead of `:=` when defining constants. But much like `:=`, you can separate the two colons to specify the type if you want to be precise. For example:
```
PI :: 3.141592;
my_word : u16 : 65535;
```
You'll notice later that we typically define functions, structs and various other things as constants most of the time.

### Types

Jai comes with a number of basic types, along with some mechanisms to create custom types.

The basic types are:
 * `bool`       - a boolean, that can take values `true` or `false`.
 * `s8`, `u8`   - signed and unsigned 8 bit integers.
 * `s16`, `u16` - signed and unsigned 16 bit integers.
 * `s32`, `u32` - signed and unsigned 32 bit integers.
 * `s64`, `u64` - signed and unsigned 64 bit integers.
 * `float32`    - 32 bit floating point number.
 * `float64`    - 64 bit floating point number.
 * `string`     - a string, an array view of u8. Jai strings are NOT zero-terminated

Additionally, there are `int` which defaults to `s64` and `float` which defaults to `float32`. The type `void` also exists, but you'll probably use it less than in some other languages that have that type.

### Assignment and arithmetic operators

Although you declare variables using the `:=` format, you assign values just using the `=`-part, such as:
```
mynumber := 5; // Declare variable
mynumber = 17; // Assign 17 to variable.
```

Arithmetic is performed using the regular `+`, `-`, `*`, `/` and `%` operators for addition, subtraction, multiplication, division and modulus respectively.

As in many programming languages, there are convenient variations on the assignment operator available for arithmetic manipulation as needed, namely `+=`, `-=`, `*=`, `/=` and `%=`, corresponding to the appropriate arithmetic operators. Note that unlike some other languages, there are no increment or decrement operators.

If the user does not explicitly initialize a variable, the variable is set to zero. You can have explicitly uninitialized variables by typing `a: int = ---`. Uninitialized variables have undefined behavior until a value is written to.

### Boolean and bitwise operators

In addition to a normal range of arithmetic operators, Jai has a number of boolean operators, namely:

 * `!` - boolean NOT
 * `||` - boolean OR
 * `&&` - boolean AND

Additionally, it has a number of bitwise operators:

 * `|` - bitwise OR
 * `&` - bitwise AND
 * `^` - bitwise XOR
 * `<<` - shift left
 * `<<<` - rotate left
 * `>>` - shift right
 * `>>>` - rotate right
 * `~` - bitwise NOT (one's complement) (unary) 

Bitwise AND compares the respective bits between two numbers together. If both respective bits are 1, then the output is 1. If either respective bits are 0, then the output is zero.
```
  11001100
& 10001000
----------
= 10001000
```

Bitwise OR compares the respective bits between two numbers together. If either respective bits are 1, then the output is 1. If both respective bits are 0, then the output is zero.
```
  11001100
| 10000011
----------
= 11001111
```

### Number literals

You can write number literals in a number of ways. First off, you have typical decimal format, but additionally there are prefixes for hexadecimal and binary numbers. Unlike many languages, there is no special format for octal literals. You can optionally use an underscore to separate digit groups as desired. For example:

```
A :: 10;   // here's a 10
C :: 0b10; // this is 2 in binary
B :: 0x10; // and this is 16 in hexadecimal
D :: 0b1010_0010_0101_1111;
E :: 0xFFFF_FF_FF;      // This is inconsistent and weird, but legal.
F :: 16_777_216;
```

### Multi-line String
Multi-line strings can be declared first by typing in the identifier, followed by an assign statement, `#string`, following by a token indicator for the end of the string, followed by the multi-line string.

```
multi_line_string := #string END_STRING
This
is
a
multi-line
string.
END_STRING;

print(multi_line_string);
```
In the example above, `multi_line_string` prints out:
```
This
is
a
multi-line
string.
```

### Strings as boolean values

Strings implicitly cast to boolean values that can be then used in if statements. if `str` is true, then `str` has charaters in it. If `str` is false, `str` is the empty string.
```
str : string = "Hello.";
if str {

} else {

}
```

### String operations
Here are some common string operations people may use that are available in the `String` and `Basic` module:

```
// string comparing functions
equal :: (a: string, b: string) -> bool #must;
compare :: (a: string, b: string) -> int #must;
contains :: (str: string, substring: string) -> bool #must;
```
`equal` checks if two strings are equal. Returns true if both strings are equal. Returns false if not equal. `compare` compares two strings `a` and `b`. Returns -1 if `a` is less than `b`, 1 if `a` is greater than `b`, and 0 if they are equal. Similar to `strcmp` in C. `contains` returns `true` if the string contains `substring`.


```
// string begins with and ends with functions
begins_with :: (str: string, prefix: string) -> bool #must;
ends_with :: (str: string, suffix: string) -> bool #must;
```
`begins_with` checks if a given string begins with a specified prefix. `ends_with` checks if a given string ends with a specified suffix.

```
// concatenating and spliting strings
join :: (inputs: string, separator := "", before_first := false, after_last := false) -> string;
split :: (str: string, separator: string) -> [] string;
```
Joins all the string inputs together to form a larger string. For example: `join("a","b","c","d")` outputs "abcd".
Splits an input string according to a separator.

```
// string to int/float and parsing functions
string_to_int :: (str: string) -> int, bool;
string_to_float :: (str: string) -> float, bool;
parse_float :: (line: *string) -> float, bool;
parse_int :: (line: *string) -> int, bool;
parse_token :: (line: *string) -> string, bool;
```
Attempts to parse a string into a float, token, or int.

```
// c string manipulation functions
to_c_string :: (str: string) -> *u8; // NOTE: This function heap allocates memory
c_style_strlen :: (ptr: *u8) -> int;
```
These functions manipulate c-strings received from c-libraries

### Any Type
The `Any` Type is a type that is matches against all other types in the language. Structs, primitives, strings, arrays, array views, and dynamic arrays are all auto castable to `Any` Type. Take for example the `print` function in the Basic module:
```
print :: (fmt: string, param: ..Any) {
  //..
}
```
The print function takes in a parameter of `Any` time, and the type information is available at runtime.

The `Any` Type is a tuple of two values: the type info and the pointer to the value.
```
Any :: struct {
  type: *Type_Info;
  value_pointer: *void;
}
```

### Casting

The type system in Jai is fairly strict. Types, though similar, may need explicit casting if there is any risk of loss of information. Therefore, you can cast a `u16` to a `u32` implicitly, but you can't cast a `u32` to a `u16` without being explicit about it, and the compiler will give you an error if you attempt to.

Instead, you can use `cast()`, like so:
```
a : u32 = 50000;
b : u16;

b = cast(u16) a;
```
Now, in this case the value of `a` in this case fit into a `u16`, so this was no problem. But what happens if you had a bigger value, such as `a = 16000000;`?
In this case, by default, you'll get a runtime error:
```
Cast bounds check failed.  Number must be in [0, 65535]; it was 16000000.  Site is example.jai:8.
```
This is to say, you cannot just throw away information without being explicit about your intent. This may seem annoying, but it's actually going to save you in a lot of cases. If you do decide to throw away unwanted information, you can do so in two ways - but note that they are actually identical: `trunc` and `no_check`. They both exist so that you can document your intent ─ are you trying to explicitly throw away information (`trunc`), or are you just trying to make it run fast by skipping runtime boundary checks (`no_check`)?

Either way, if you do `b = cast,trunc(u16) a;` or `b = cast,no_check(u16) a;`, the new value of `b` is 9216, thereby truncating the bits you don't care about. This will speed up your code, so it can be good if you have a way to be certain that you'll not exceed the bounds, but if you're not careful something strange might happen.

It's worth noting that you can turn off bounds checking at compile time (see Metaprogramming section) if you want your build to run at maximum speed, with the penalty of possible accidental truncation.

In many cases, you want to just cast but you don't really care what the receiving type is. For these situations there is an autocast operator, `xx`, which you can use to cast while glossing over the details:
```
b = xx a;
```

### Pointers
Jai supports pointers, which are defined using the `*` marker; but beware, the syntax is a bit different from C or C++. 

```
a : int = 42; // Just a normal integer
b : *int;     // Here's a pointer to a integer.

b = *a; // Point b at a.
print("Value of a is %, address of a is %\n", a, *a);
print("Value of b is %, but b points at address %\n", <<b, b);
```
As you can see there, we use unary `*` to get the address of a variable, and unary `<<` to dereference a pointer.

### void pointer
`variable: *void;` is a void pointer, or a pointer with no associated data type. A void pointer can hold the address of any type and can be typcasted to any type. void pointer has the same functionality as in C.


### Pointers to Pointers
Just like in C++, pointers can also point to other pointers, allowing multiple indirection.
```
a: int = 3;
b: *int = *a;
c: **int = *b;
d: ***int = *c;
print("%\n", << << << d); // prints out the value of a, which is 3
```

### Function Pointers
Function pointers can be declared almost in the same way as regular functions.
```
function :: (a: int, b: int)->int { // declare function
  return a + b; 
} 

f_ptr: (int,int)->int = function;
```

### Relative pointers
Relative pointers are a way of having a pointer that is not a 64-bit pointer. Instead, the pointer can be 32-bit, 16-bit, or 8-bit. These pointers are serializable.
```
Obj :: struct { var:= 0; }

ptr: *~s32 Obj; // 32-bit relative pointer to an Obj
ptr: *~s16 Obj; // 16-bit relative pointer to an Obj
ptr: *~s8  Obj; //  8-bit relative pointer to an Obj
```
Relative pointers use the same syntax and operators as normal pointers for assigning and derefering pointers.

## Arrays

In addition to scalar variables, Jai supports both static and dynamic arrays, and array views. 

### Static arrays 

```
a : [4]u32;      // An array of 4 u32 integers.
b : [30]float64; // An array of 30 float64's.
```
You access array members similarly to in other languages, using the `[]` subscript syntax.

```
spaceship_fuel_tanks : [4]float; // Our spaceship has 4 fuel tanks
a[0] = 10.0;
a[1] = 20.0;
a[2] = 1.4;  // Bob forgot to fill this one!
a[3] = 10.0;

print("Spaceship fuel: %\n", spaceship_fuel_tanks);
```
> **Note:** The `print` function uses `%` to indicate insertion points for variables. Unlike many other languages, you don't need to specify what kind of thing is being printed, and it handles complex types too. However, if you want any special formatting of the variable to be printed, you must handle that separately.

You can initialize arrays using the following syntax:
```
array : [4]float = float.[10.0, 20.0, 1.4, 10.0];
```

Unlike C, Jai stores array length information. You can find out the array length by using `array.count`.
```
print("array has % number of elements\n", array.count);
```

### Using Arrays as boolean values

Arrays implicitly convert to boolean values, and can be used in if statements to check if the array has elements.
```
array: [..] int;
if array {

} 
```

### Multi-Dimensional Static arrays 
Jai supports multi-dimensional static arrays. Multi-dimensional static arrays can be declared like this:
```
a: [4][4] float;    // 2D static array
b: [4][4][4] float; // 3D static array
```

### Dynamic arrays

Sometimes you don't know how many you will need in your list. Dynamic arrays are the most basic data structure at your disposal for arbitrary-length data. You can of course build much more powerful data structures if you need them, but you'll be surprised at how often a dynamic array is just what you need. Here's the declaration syntax:
```
a : [..]int;   // A dynamic array of integers.
b : [..]string;  // A dynamic array of strings.
```
A few things to note about dynamic arrays:
 * They allocate memory as needed.
 * When you add things, memory is reallocated as needed.
 * They will use your context's default allocator; this will be explained later.

Here is the struct definition and member fields of the resizable array found in `Preload.jai`:
```
Resizable_Array :: struct {
  count: s64;             // number of elements in the array
  data : *void;           // array data
  allocated: s64;         // total space used by the resizable array
  allocator: Allocator;   // the allocator in use by the resizable array
  allocator_data: *void;
}
```
The resizable array functions similar to C++ `std::vector`, but with the added bonus that they use your current context's allocator. Contexts are explained in a different section ─ for now, just know that this is pretty great.

With those caveats out of the way, here's how you work with them:
```
array_add(*myarray, 5); // Add 5 to the end of myarray
array_add(*myarray, 9); // Add 9 to the end of myarray
array_reset(*myarray);  // Reset myarray
array_find(myarray, 5); // look for 5 in myarray
array_copy(*anotherarray, myarray); // copy array into anotherarray
```

In many cases, you'll be adding a number of entries to dynamic arrays at once, and you might even know how many there are. For this situation, it's worth considering that allocating once is almost always better than allocating as needed. Here we're going to demonstrate this using a loop ─ if these are unfamiliar to you, check ahead to the chapter on `for` loops before reading on.

```
myarray : [..]int;
N :: 50;
for 1..N array_add(*myarray, it);
```
The above example works just fine, but involves 50 individual reallocations for no reason, since we already knew we were going to add 50 items. So it's better to do:
```
myarray : [..]int;
N :: 50;
array_reserve(*myarray, N); // Reserve 50 items!
for 1..N array_add(*myarray, it);
```
Note that `array_reserve` wants the total number of items to reserve, not the number to additionally reserve. So you may want to use `myarray.count` or `myarray.allocated` to get the number of items currently in the array, or the number currently reserved in the array.

When you're done with a dynamic array, it's good to `array_free` the array. Consider using `defer` for this!

### Array views

The array view data structure represents a view into the data that is contained in an array or a subsection of an array. Here is how the array view is declared.
```
arr: []int = int.[1,2,3,4,5];
```
This is the array view struct declaration and data fields as found in `Preload.jai`:
```
Array_View_64 :: struct {
  count: s64;  // number of elements
  data : *u8;  // pointer to element array data
}
```
Both Static Arrays and Dynamic Arrays are autocasted to Array Views if the array view is a parameter.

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

### ifx Ternary Operator Statement
Just like C++, Jai has its own ternary operator statement. `ifx` allows a programmer to condense a simple `if` statement down to a single line statement. The syntax of `ifx` is `ifx` followed by a condition statement, the value assigned if the condition is true, `else`, and finally the value assign if the condition is false.
```
a := 0;
b := 100;
c := ifx a > b 10 else 1000;
d := ifx a > b then 10 else 1000;
```

### Case branching

The `if-case` statement in Jai allows a variable to be tested for equality against a list of values. Each value is called a case, and the variable is checked for each case. This `if-case` statement is similar to a `switch` statement in C, with a few exceptions. Unlike C, there is no need to put a `break` statement after each case to prevent fallthrough, if there is a `break` statement in the `if-case`, the statement will attempt to break out of a loop the statement is nested in. Also unlike C, there is no need to add brackets to segregate the cases. `case;` will assign to the default value.
```
a := 0;
if a == {
case 0;
  print("case 0\n"); // because a=0, this if-case statement will print out "case 0".
case 1;
  print("case 1\n"); // because a=0, this will be ignored
case;
  print("default case\n"); // because a=0, this print will be ignored.
}
```
Fallthrough switch behavior like in C can be obtained by adding a `#through;` at the end of a case statement.
```
a := 0;
if a == {
case 0;
  print("case 0\n"); // because a=0, this if-case statement will print out "case 0".
  #through;
case 1;
  // because of the #through statement, this if-case statement will print out "case 1" 
  // in addition to "case 0". 
  print("case 1\n"); 
case;
  print("default case\n"); // because there is no #through statement, this print will be ignored
}
```
`if-case` statements work on integers, strings, enums, bools, arrays, and floats. Be careful when using `if-case` statements with floats since floating point numbers approximate values.

The `#complete` compiler directive requires you to fill out all the case possibilities when using enum. This is useful when adding additional enum members to an enum. `#complete` only works when applied to enums or enum_flag datatypes.
```
Val :: enum { A; B; C; }

a := Val.A;
if #complete a == {
case Val.A;
  print("This is Val.A case\n");
case Val.B;
  print("This is Val.B case\n");
case Val.C;
  print("This is Val.C case\n");
}
```

### `while` loops

While loops simply loop until the loop condition is met. Their syntax is `while condition action;`, where `condition` is some expression that can be evaluated as true or false, and action is a statement or a block of statements. For instance:

```
n := 0;
while n < 10 {
    n += 1;
}
```

### `for` loops

If you have a type that can be iterated over, such as an array of some sort, you can use a `for` loop to iterate through it. For-loops in Jai are actually deceptively powerful, for a few reasons.

The simple format for for loops is `for set action`, where the `set` is something that supports iteration and `action` is a statement or a block.

To iterate over a sequence of numbers, say from 1 to 10, simply do:
```
for number:1..10 print("Number %\n", number);
```
Here, `number` is the iterator variable name, but Jai allows you to skip it, in which case it will be called `it` by default:
```
for 1..10 print("Number %\n", it);
```
It's worth noting that this will iterate from 1 to 10 _inclusive_, or, as mathematicians might put it, _[1, 10]_.

Often, rather than iterating over a sequence of numbers, you'll want to iterate over an array. Then you simply state the array name as the set. For instance:
```
my_array := .[5, 10, 15, 20, 25, 30];
for my_array {
    print("We got a %\n", it);
}
```
In addition to `it`, Jai also defines `it_index` by default, which contains the index of the item.
```
foods := .["Burek", "Pho", "Khachapuri", "Empanadas", "Jjajangmyeon"];
print("Top five dishes:\n");
for foods {
    print(" %. %\n", it_index, it);
}
```
### `break` statement
The break statement terminates the current loop immediately after the break statement is executed.
```
for i: 0..5 {  // This for loop prints out 0, 1, 2 then breaks out of the loop
  if i == 3
    break;
  print("%, ", i);
}
```
In the example above, the for loop loops three times, printing out 0, 1, 2, then the break statement stops the iteration.

The `break` statement can also be used to break out of an outer loop through the syntax: break `var`, where `var` is the variable
name in the for loop.
```
for i: 0..5 {  
  for j: 0..5 {
    if i == 3
      break i; // breaks out of the outer loop for i: 0..5
    print("(%, %)", i, j);
  }
}
```
The example above prints out (0,0), (0,1), (0,2), (0,3)... (2,5), then when it reaches i==3, the break statement stops the outer loop.

### `continue` statement
The continue statement is used to skip all the statements in the current loop after the continue statement is executed.
```
for i: 0..5 {  // This for loop prints out 0, 1, 2, 4, 5
  if i == 3
    continue;
  print("%, ", i);
}
```
In the example above, the for loop loops six times, printing out 0, 1, 2, 4, 5. The value of 3 is not printed since the continue statement causes the program to skip the rest of the loop.

The `continue` statement can also be used to skip to the outer loop through the syntax: continue `var`, continue `var` is the variable
name in the for loop.

```
for i: 0..5 {  
  for j: 0..5 {
    if i == 3
      continue i; // breaks out of the outer loop for i: 0..5
    print("(%, %)", i, j);
  }
}
```
The example above prints out (0,0), (0,1), (0,2), (0,3)... (2,5), (4,0), (4,1), (4,2)...(5,5). The for-loop skips all the value pairs starting with a 3, since the continue skips all the instructions after the continue statement.

### `remove` statement
The remove statement is used to remove an element from a dynamic array [..] without needing to rewrite the entire for loop into a while loop. The remove statement assumes an unordered remove, the remove swaps the current element that is being iterated on with the last element, and then removes the last element. The remove statement happens in constant time O(1).
```
arr: [..] int;
for i: 0..10 {
  array_add(*arr, i);
}
for a: arr {
  if a == 2 {
    remove a;
  }
}
```

### Reverse `for` loop
To do a for loop in reverse, add a `<` in front of the `for` loop. The `for` loop will start at the beginning number and countdown to the ending number. In this example, the `for` loop will iterate from 5 down to 0 _inclusive_.
```
for < i: 5..0 { // This for loop prints out 5 4 3 2 1 0 in that order
  print("%\n", i); 
}
```

### `for` loop by pointer
To iterate an array by pointer, add a `*` in front of the `for` loop.
```
array := int.[1, 2, 3, 4, 5];
for * ele : array {
  val := <<ele;
  <<ele = val * val; // take all the values in an array and square the elements
}
```

### `for_expansion`
Jai allows you to use the `for` loop to iterate over custom data structures. `for` loops are designated through a macro as follows:
```
LinkedList :: struct {
  data: int;
  next: *LinkedList;
}

for_expansion :: (list: *LinkedList, body: Code, flags: For_Flags) #expand {
  iter := list;
  i := 0;
  while iter != null {
    `it := iter.data;
    `it_index := i;
    #insert body;
    iter = iter.next;
    i += 1;
  }
}
```
In the example above, we define a custom LinkedList, a very common computer science data structure. We define using the for loop over that data structure by using a `for_expansion`. `for_expansion` takes in three parameters: a pointer to the data structure one wants to use the for loop on, a `Code` datatype, and a `For_Flags` flags. The `#insert body;` inserts body of the for loop at that portion of the macro.

You need to backtick an `it` and `it_index` to get the `for_expansion` working. Else, this is an error.

The `For_Flags` enum_flags is found in `Preload.jai` with the following definition:
```
For_Flags :: enum_flags u32 {
  POINTER :: 0x1; // this for-loop is done by pointer.
  REVERSE :: 0x2; // this for-loop is a reverse for loop.
}
```
### Redefining break and continue inside for_expansion
In the `#insert` directive, `break`, `continue`, and `remove` can be redefined and the default behavior can be overwritten to do custom things.
```
#insert (break=do_something(), continue=do_something()) code;
```

## Functions
A function is a group of statements that together perform a task. Every program has at least one function, which is main(), and all the most trivial programs can define additional functions.

This is an example of how to declare a function with the name `function`:
```
function :: (arg1: int, arg2: int, arg3: int) -> int {
  // write function code here.
}
```

Here is how you call the function:
```
function(1, 2, 3);
function(arg1=1, arg2=2, arg3=3);
```
Functions can take multiple arguments and return multiple values. Unlike languages such as Rust or Go, functions do not return tuple object values, but rather return the values in registers.
```
function :: (arg1: int, arg2: int, arg3: int) -> ret1: int, ret2: int {
  // write function code here.
}
```
Functions can be overloaded with several definitions for the same function name. The functions must differ from each other by the types and/or the number of arguments passed into it.
```
function :: (x: int) {
  print("function overload 1\n"); // first overloaded function
}
function :: (x: int, y: int) {
  print("function overload 2\n"); // second overloaded function
}

function(1);    // prints "function overload 1"
function(1, 2); // prints "function overload 2"
```
In this example, the first overloaded function is called, printing out "function overload 1", then the second overloaded function is called, printing out "function overload 2".

### `#must` directive
You can tag a return value with a `#must` directive to require the caller of the function to receive the return values of the function.
```
funct :: (x: int) -> int #must {

}
```

### Default Arguments
Just like C++, Jai functions can have default arguments. A default argument is a value provided in a function that is automatically assigned by the compiler if the caller of the function doesn’t provide a value.
```
// a = 0 by default
funct :: (a: int = 0) {

}

f(); // a is passed 0
```
If a default parameter is used, parameters following `a` need to be explicitly passed to `a`.
```
funct :: (a: int = 0, b: int, c: int) {

}

funct(b=8, c=0);
```

### Varargs Function
A function can take variadic number of arguments, or a variable number of arguments into a function. Consider the `print` function inside the Basic module. Notice that it can take in either 1 argument, 2 arguments, or 3 arguments:
```
#import "Basic";
x, y, z, w := 0, 1, 2, 3, 4;
print("Hello!\n"); //
print("x=%\n", x);
print("x=%, y=%, z=%, w=%\n", x, y, z, w);
```
You can create your own variadic function using the following syntax:
```
#import "Basic";

var_args :: (args: ..int) {
  print("args=%\n", args);
}

var_args(1,2,3,4,5,6,7);

args := int.[1,2,3,4,5,6,7];
var_args(..args);    // same as doing var_args(1,2,3,4,5,6,7);
var_args(args=args); // same as doing var_args(1,2,3,4,5,6,7);
```
In variadic functions, the variadic arguments are passed to the function as an array, and arrays can be passed to variadic functions by adding a `..` to the array identifier.

### Inner Functions
Functions can be defined inside the scope of other functions. The function defined inside another function cannot access the local variables of the outer function.
``` 
function :: () {
  inner_function();
  inner_function();

  inner_function :: () {
    print("This is an inner function\n");
  }
}
```

### Inlined Functions
Functions can be inlined through adding `inline` to the function declaration. `inline` replaces the function call with the actual body of the function. Unlike C or C++, `inline` in Jai is not just a suggestion to inline a function, but forces the compiler to attempt to inline a function.

A function can be inlined from the function definition as follows:
```
function :: inline (a: int, b: int)->int {
   //... function body
}
```
A function can also be inlined from the place the function is called:
```
answer := inline function(10, 20);
```

### Lambda Expressions
Lambda Expressions, i.e. simple small one-line functions, can be declared as follows:
```
funct :: (a, b) => a + b;
```
The following lambda expression takes in two parameters `a` and `b`, adds them together, and outputs `a+b`.

Let's create an anonymous lambda expression to map a bunch of values from `array_a` to `array_b`. In this example, we add 100 to all the values in `array_a`, and place those values in `array_b`.
```
map :: (array_a: [$N] $T, f: (T)->T)-> [N]T {
  array_b: [N] T;
  for i: 0..N-1 {
    array_b[i] = f(array_a[i]);
  }
  return array_b;
}

array_a := int.[1, 2, 3, 4, 5, 6, 7, 8];
array_b := map(array_a, (x)=>x+100); // array_b := int.[101, 102, 103, 104, 105, 106, 107, 108];
```

### `#bake_arguments`
`#bake_arguments` is a directive that takes an existing function and creates a new function with the existing function's arguments partially evaluated as constants at compile-time. This has similar functionality to currying in functional programming languages, except any random function argument parameter can be evaluated rather than depending on the order the parameters come in. The `#bake_arguments` directive, unlike currying values in functional programming languages, cannot be done at runtime, and is only limited to compile-time evaluation.

```
add :: (a,b) => a+b;
add10 :: #bake_arguments add(a=10); // create an add10 function that adds 10 to a given number

b := 20;
c := add10(b);  // prints out 30
```

Arguments can be baked into functions by adding a `$` in front of the identifier.
```
funct :: ($a: int) -> int {return a + 100;} // $a is baked into the function due to `$` in front of a
```

`$$` will attempt to bake arguments into the parameter list if the parameter value is constant. If not, it will be a regular function without the baking. You can use static `#if`'s to determine which version of the function is being called.
```
funct :: ($$a: int) -> int {
  #if is_constant(a) {
     print("a is constant\n");
     return a + 100;
  } else {
     print("a is not constant\n");
     return a + 100;
  }
}
```
`#bake_arguments` can also be used on a parameterized struct to partially evaluate the constants at compile-time.
```
A :: struct (M: int, N: int) {
  array: [M][N] int;
}

AA :: #bake_arguments A(M=10);
a: AA(N=2);
print("a=(%,%)\n", a.M, a.N); //prints out "a=(10,2)".
```

### Macros
Macros can be created by adding the `#expand` keyword to the end of the function declaration before the curly brackets.
```
macro :: () #expand {
  // This is a macro
}
```
Macros are similar to inline functions in that the compiler inlines the code with the macro functionality. Anything with a backtick is something the macro refers to in the outer scope. In this language, macros work like hygenic macros like Lisp: local variables are available locally, and if the macro refers to something unknown in the outer scope, mark the variable with a backtick "\`".
```
a := 0;
macro(); //call the macro

macro :: () #expand {
  `a += 10; // add 10 to the "a" variable found in the outer scope.
}
```

Macros can take in `Code` as an argument and `#insert` directives can be used inside the macros to insert the code into the body of the macro.
```
macro :: (c: Code) #expand {
  #insert c;
  #insert c;
  #insert c; // In this macro, we insert the code "c" into the macro three times
}
```
Just like regular functions, you can return values from macros.
```
max :: (a: int, b: int) -> int #expand {
  if a > b then return a;
  return b;
}
```
Variables are not the only piece of code that can be backticked "\`". You can also backtick return values and defer statements.
```
macro :: () -> int #expand {
  if `a < `b {
    `defer print("Defer inside macro\n");
    `return "Backtick return macro";
  }
  return 1;
}
```

### Deferred calls

Jai allows you to defer some execution until just before a function returns. For this, you use the `defer` keyword. Simply put it before a function call to make it execute right at the end of your function.
```
print("1, ");
defer print("5, ");
print("2, ");
defer print("4, ");
print("3, ");
```
This will print out the text "1, 2, 3, 4, 5, ". Note that deferred statements execute in reverse. Things deferred first will be executed last.

## Structures

Frequently, you will need to represent something more complicated than a single number or text string, or a list of the same. Things in reality will tend to have multiple dimensions of conflicting types, such as a person who has a name, an age, a location, and a favorite animal. Using structures, we might define such a person like this:
```
Person :: struct {
    name            : string;
    age             : int;
    location        : Vector2;
    favorite_animal : Animal;
}
```
Let's leave the definition of `Animal` for now as a bit of foreshadowing, and instead focus on what the structure represents. It is a complex data type that allows you to keep track of multiple properties. You can use this new struct as a type for variables, and use the `.` operator to reach into it for assignment and to read from it:
```
bob : Person;
bob.name = "Bob";
bob.age = 42;
bob.location.x = 64.14;
bob.location.y = -21.92;
print("% is aged % and is currently at %\n", bob.name, bob.age, bob.location);
```
You'll notice here that location, which is of type `Vector2`, is also a structure. `Vector2` is one of Jai's many built in vector types.

It's worth noting that unlike C/C++, when you have a pointer to a structure, you don't need special syntax to dereference properties. The same `.` notation just works:
```
move_person :: (person: *Person, newlocation: Vector2) {
    person.location = newlocation;
}
```
As you can see there, assignment of entire structures also works; it will copy the values.

## Unions
Unions are a data type that can only hold one of its non-static fields at a time. Unions have the same exactly functionality like in the C programming language.
```
T :: union { a: s64; b: float64; c: Type; }
t: T;
t.a = 100;
print("t.a = %\n", t.a); // prints out 100
t.b = 3.0;
print("t.b = %\n", t.b); // prints out 3.0
print("t.a = %\n", t.a); // prints out gibberish, since b has been assigned
t.c = s64;
print("t.c = %\n", t.c); // prints out s64
print("t.a = %\n", t.a); // prints out gibberish, since b has been assigned
```

### Anonymous Structs and Unions

`structs`, `unions`, and `enums` can be declared anonymously, without a type name attached to it.
```
struct {
  // This is an anonymous struct.
  x: int;
  y: int;
  z: int;
}
```

## SOA

Structs of Arrays is a way of rearranging the layout of the data fields of a struct. Specifically, Structs of Arrays (SoA) is a data layout separating elements of a record into one parallel array per field. Take the following example:

```
// this is just a normal struct, no SOA
Vec3 :: struct {
  x: float;
  y: float;
  z: float;
}

// this is a SOA Vec3 struct
SOA_Vec3 :: struct {
  x: [100] float;
  y: [100] float;
  z: [100] float;
}
```

Using an `#insert` directive and generating code at compile time, we can generalize the concept of SOA to any structs using the following:
```
Vec3 :: struct {
  x: float;
  y: float;
  z: float;
}

Person :: struct {
  age: int;
  is_cool: bool;
}

SOA :: struct(T: Type, count: int) {
  #insert -> string {
    t_info := type_info(T);
    builder: String_Builder;  
    defer free_buffers(*builder);
    for fields: t_info.members {
      print_to_builder(*builder, "  %1: [%2] type_of(T.%1);\n", fields.name, count);
    }
    result := builder_to_string(*builder);
    return result;
  }
}

// create an soa_vec3
soa_vec: SOA(Vec3, 10);
for i: 0..soa_vec.count-1 {
  print("soa_vec.x[i]=%, soa_vec.y[i]=%, soa_vec.z[i]=%\n", soa_vec.x[i], soa_vec.y[i], soa_vec.z[i]);
}

// create an soa_person
soa_person: SOA(Person, 10);
for i: 0..soa_person.count-1 {
  print("soa_person.age[i]=%, soa_person.is_cool[i]=%\n", soa_person.age[i], soa_person.is_cool[i]);
}
```

## Enumerations
### Enum
An enumerator is a user defined datatype to assign names to integer constants. This is how to declare an enum:
```
my_enum :: enum {
  A; 
  B;
  C;
  D;
}
```
By default, `my_enum.A` is the value of 0, and the subsequent values for `B`, `C`, and `D` are 1, 2, 3 respectively. 
```
my_enum :: enum {
  A :: 100; 
  B;
  C;
  D;
}
```
By default, an enum variable is 64 bits wide. To change the default enumerator value, add a specifying integer type in front of the variable.
```
my_enum :: enum s16 { // This enum is a signed s16
  A;
  B;
  C;
  D;
}
```

### Enum Flags
An enum flag is an enumerator where each individual bit is an individual flag value of true or false. The next value in an enum flag is bit shifted to the right rather than incremented as in enums.
```
flags :: enum_flags u32 {
  A; // A = 0b00_01
  B; // B = 0b00_10
  C; // C = 0b01_00
  D; // D = 0b10_00
}
```
Enum flags can either be assigned to or use bit manipulation to set certain values to either true or false. The compiler recognizes when flags are set/unset, and will print out the flags accordingly.

```
using flags;
print("%\n", A|B); // will print out "A|B"
print("%\n", A|B|C); // will print out "A|B|C"

var := A|B|C|D;
print("%\n", var); // wil print out "A|B|C|D"
```

### Using on structs, unions, and enums
Jai allows `using` keyword on `structs`, `unions`, and `enums`, importing the members into that particular scope.

We use struct inclusion on `a` to access `x`, `y`, and `z` directly without needing to do something such as `a.x`. Same example works with unions too.
```
Vec3 :: struct {
  x: float; y: float; z: float;
}

a: Vec3 = Vec3.{1,2,3};
using a;
print("a.x=%\n", x); // no need to do a.x, just access x directly
```
Putting a `using` on an enum imports the enum into the scope.
```
Enum :: enum {
  A; B; C; D;
}

using Enum;
e := .A;
if e == {
case .A; print("e=A\n");
case .B; print("e=B\n");
case .C; print("e=C\n");
case .D; print("e=D\n");
}
```
`using` can used on structs to do a C++ inheritance-like feature. By putting `using a: A;` on the `B` struct, `B` can implicitly cast to `A` as follows:
```
A :: struct {
  data: int;
}

B :: struct {
  using a: A;
}

function :: (a: A) {
  print("Calling f :: (a: A)\n");
}

b: B;
function(b); // here, B implicitly casts to A
```
## Polymorphism

Polymorphism is used to define functions and `struct`s that require a at compile-time known type `$T`.

The dollar-sign before the type-parameter `$T` indicates that this type has to be derived by the compiler and therefore all required type information has to be known at compile time.

### Functions

Let's take a look at a simple function:
```
foo :: (x: $T) {
    print("%\n", x);
}
```
At this point, we don't know the type of `x`, but we name it `T` and it has to be known at compile time! We can use it like this:
```
x := 42; // T == int
y := "hello"; // T == string

foo(x); // knows it's an int
foo(y); // knows it's a string
```

Of course, functions can have multiple polymorphic variables
```
foo :: (a: $A, b: $B, c: $C) {...}
```
You can use the same type for multiple parameters and return values, just use the identifier for the type.
```
foo :: (a: $T, b: T, c: T) -> T {...}
```

### Operator Overloading
Jai supports operator overloading. Operators that can be overloaded include: `+`, `-`, `*`, `/`, `==`, `!=`, `<<`, `>>`, `&`, `|`, `[]`, `%`, `^`, `<<<`, `>>>`. Operator overloading should be used conservatively, limited only to mathematical operations. 

Given a `Vector3` datatype, you can define an `operator +` for it. Defining `operator +` automatically defines `operator +=` and vice versa.
```
Vector3 :: struct { x: float; y: float; z: float;} // Vector3 of {x,y,z}

operator + :: (a: Vector3, b: Vector3)->Vector3 {
  c: Vector3;
  c.x = a.x + b.x;
  c.y = a.y + b.y;
  c.z = a.z + b.z;
  return c;
}

a := Vector3.{1.0, 2.0, 3.0};
b := Vector3.{3.0, 4.0, 2.5};
c := a + b;
c += a;
```

Adding the keyword `#symmetric` to any two parameter function causes the order of two parameters to be irrelevant. We can define `operator *` on a `Vector3` to mean scalar multiplication:
```
operator *:: (a: Vector3, b: float)->Vector3 #symmetric {
  b: Vector3;
  b.x = a.x * b;
  b.y = a.y * b;
  b.z = a.z * b;
  return b;
}

a := Vector3.{3.0, 4.0, 5.0};
c := a * 3;
c  = 3 * a;
```
As the example above shows, the `#symmetric` keyword allows someone to create a `Vector3` with an `operator *` that can perform both `a * 3` and `3 * a`.

### Operator Overloading Examples

Here is an example of using `operator []`.
```
Obj :: struct {
  array: [10] int;
}

operator [] :: (obj: Obj, i: int) -> int {
  return obj.array[i];
}

o : Obj;
print("o[0] = %\n", o[0]);
```

Here is an example of using `operator *=`.
```
operator *= :: (obj: *Obj, scalar: int) {
  for *a : obj.array
    <<a *= scalar;
}

o : Obj;
o *= 100;
```

### Structs

Similar to function, polymorphic structs are also possible! In this case, you need to introduce the polymorphic type `$T` after the `struct` keyword for compile-time constants:
```
Foo :: struct(x: $T) {...}
```
This way, the type of `x` has to be known at compile time:
```
a : Foo(42); // ok, 42 is a constant
x := 2;
// b : Foo(x); // not ok, x is not a constant value!
y :: 2;
b : Foo(y); // ok, y is a constant value
```

If you want to define a struct that has a polymorphic type for it's members, you can use the type `Type` to define it during compile-time
```
Foo :: struct(T: Type) {
    some_data : T;
}
```
When using this struct, you have to declare the type
```
f : Foo(int);
```
Continuing the example above, you can access the type parameter of `Foo` through `Foo.T`.
```
f: Foo(int);
print("type = %\n", f.T); // prints out "type = int"
```
### Arrays

It is possible to use polymorphic arrays int both size `N` and element-type `T`, e.g.
```
foo :: (x: [$N]$T) {
    print("%: %, %\n", type_of(N), N, T);
}
```
Here, both `N` and `T` have to be known at compile time. `N` refers to the number of elements and is itself of type `int`! Using the above definition of `foo`, we'd get in this example
```
x := int.[1,2,3,4];
foo(x); // prints "s64: 4, s64"
```
It is important to know, that arrays of different sizes are different types! So
```
[4]int != [5]int
```

### Type Comparison

We can compare types with the equals operator `==`:
```
x : float64 = 0.1;
assert(type_of(x) == float64);

n := 42;
assert(type_of(n) == int);

Foo :: struct {}
f : Foo;
assert(type_of(f) == Foo);
```

However, when using polymorphic structs, e.g.
```
Bar :: struct(T: Type) {
    value: T;
}
```
we can only compare specializations of said type, in this case
```
b : Bar(int);
assert(type_of(b) == Bar(int));
assert(b.T == int);
```

It is not possible to compare without specialization:
```
b : Bar(int);
assert(type_of(b) == Bar); // this does not work!
```
even though
```
print("%\n", type_of(b)); // prints "Bar".
```

### `$T/Object` syntax
`$T/Object` indicates that the `$T` must be a parameterized struct of the type `Object`. This saves time so that one does not have to type out all the parameters of a parameterized struct. Consider the following example:
```
Hash_Table :: struct (K: Type, V: Type, N: int) {
  keys: [N] K;
  values: [N] V;
}

function1 :: (table: Hash_Table($K, $V, $N), key: K, value: V) {
  // do stuff
}

function2 :: (table: $T/Hash_Table, key: T.K, value: T.V) {
  // do stuff
}

function3 :: (table: $T, key: T.K, value: T.V) {
  // do stuff
}

```
All the following ways are correct ways to write functions with parameterized structs. `function1` is slightly more verbose and utilizes pattern matching to specify the type, while `function2` is less verbose but still specifies that the `$T` must be a Hash_Table. `function3` is the most generic, least verbose, but loses a lot of useful type information. Use whatever way fits ones own programming style.

### `#modify` directive

The `#modify` compiler directive lets one put a block of code that is executed at compile-time each time a call to that procedure is resolved. The `#modify` directive allows one to inspect parameter types at compile-time.

Here is an example for how to use `#modify`.

```
function :: (x: $T)
#modify {
  using Type_Info_Tag;
  if T.type != INTEGER {
    print("$T must be an integer!\n");
    T = null;
  }
}
{  // rest of the function

}
```

In the example above, setting `T = null` tells the compiler that `$T` must be an integer type or it will be a compile-time error.


## Compiler directives

`#asm` specifies that the next statements in a block are inline assembly.

`#assert` does a compile-time assert. This is useful for debugging compile-time meta-programming bugs.

`#bake_arguments` does a compile-time currying of a function/parameterized struct.

`#c_call` makes the function to use the C calling convention. Used for interacting with libraries written in C.

`#char` makes the next one character string after it into an single ASCII character (e.g. #char "A").

`#code` specifies that the next phases are a code type.

`#complete` directive requires a if-case statement to fill out all the cases for a if-case statement.

`#compiler` is a function that interfaces with the compiler as a library.

`#cpp_method` directive allows one to specify a C++ calling convention.

`#deprecated` compiler directive marks a function as deprecated. Calling that function causes a compiler warning that the function is deprecated.

`#dump` dumps out the bytecode and basic blocks used to construct the function. This is useful for viewing the disassembly of the bytecode.

`#expand` directive marks the function as a macro.

`#filepath` gets the current filepath of the program as a string

`#if` is a compile-time if statement

`#insert` directive inserts a piece of compile-time generated code into a function or a struct.

`#insert_internal` directive functions similar to `#insert`, except it also allows `code` to access variables in the local scope. 

`#intrinsic` directive marks a function that is handled specifically by the compiler. 

`#modify` lets one put a block of code that is executed at compile-time each time a call to that procedure is resolved. One can inspect parameter types at compile-time.

`#module_parameters` specifies the variable as a module parameter.

`#must` requires the caller to get the particular return value of the called function. Used primarily for malloc or opening file handles.

`#no_reset` directive lets one store data in the executable's global data, without having to write it out as text.

`#place` directive is another way of forming a union data type. 

`#placeholder` specifies to the compiler that a particular symbol will be defined/generated by the compile-time metaprogram.

`#run` takes the function in question and runs that function at compile time (e.g. `PI :: #run compute_pi();`).

`#scope_export` makes the function accessible to the entire program
 
`#scope_file` makes the function only callable within the particular file.

`#specificed` keyword requires values of an enum to explicitly be initialized to a specific value. An enum marked specified will not auto-increment, and every value of the enum must be declared explicitly.

`#string x` keyword is used to specify a multi-line string.

`#symmetric` keyword allows someone to swap the 1st and 2nd parameters in a two parameter function. Useful in the case of operator overloading.

`#type` keyword tells the compiler that the next following syntax is a type. Useful for resolving ambiguous type grammar.

## Context 

Jai has a first class concept of _context_, which is always present and accessible, but beyond being a simple global state variable, a new context can be "pushed", changing the operational context for a duration. But before we get into that, let's look at what a context provides.

In most languages, various system-level services such as memory allocations or logging are done via some common library function. For example, in C, you allocate memory using the `malloc` function. If you want to create your own custom allocator, it has to have a different name and will only be used when explicitly called. This means that libraries that you call out to won't know to use your clever custom allocator. Same is true of other features, like loggers, or what have you. Sometimes this will make you sad because a pesky library is messing up your heap or is slinging undesirable commentary at your terminal.

In Jai, the context is there to guide different parts of your program to use whatever services you desire. The default context comes with good defaults, but you can change them as needed. Among these are the allocator, the temporary allocator, the logger, the assertion failure callback, formatting options for `print`, runtime error logging options, and so on. You can also access your current thread index through the context. But wait, there's more: if for whatever reason it makes sense for your program to have additional context, you can add it yourself!

### `push_context`
Example:
```
my_context: Context;
push_context my_context {
    // Do stuff here with this context.
}
```

### Swapping out your allocator

TODO.

### `#add_context`

If you want to add something to your context, you use the `#add_context` compiler directive, like so:
```
#add_context this_is_the_way := true;
```

## Modules
### Included modules

TODO.

### External libraries

Mapping a dynamic library (.dll / .so) is a fairly simple process: you specify the library file, and then provide signatures for the procedures you want to use.

For example:

```jai
lz4 :: #foreign_library "liblz4";

LZ4_compressBound :: (inputSize: s32) -> s32 #foreign lz4;
LZ4_compress_fast :: (source: *u8, dest: *u8, sourceSize: s32, maxDestSize: s32, acceleration: s32) -> s32 #foreign lz4;
LZ4_sizeofState :: () -> s32 #foreign lz4;
```

* We can specify a path to the library inside the double-quotes, but *You **MUST** copy the .dll next to the .exe, or it will not work!*
* Instead of linking to a local library file, you can link to a system library (built into the OS) with `#foreign_system_library`, e.g. `d3d11 :: #foreign_system_library "d3d11";`

Your procedure name does not need to exactly match the name in the library: you can rename it if you wish.  If you do, then add the original name in quotes at the end:

```jai
compress_bound :: (inputSize: s32) -> s32 #foreign lz4 "LZ4_compressBound";
compress_fast :: (source: *u8, dest: *u8, sourceSize: s32, maxDestSize: s32, acceleration: s32) -> s32 #foreign lz4 "LZ4_compress_fast";
size_of_state :: () -> s32 #foreign lz4 "LZ4_sizeofState";
```

If you are converting a C `.h` file then some familiarity with C is obviously required, but it can more-or-less be translated mechanically: put in the `::`, move the return type to the end and add the `#foreign <lib>` declaration, and flip the parameter types/names.  Things to be aware of:

* A pointer to `char` becomes a pointer to `u8`
* Elide extraneous prefixes (i.e. `const` before parameters, macros, etc.)
* References become pointers (i.e. `&` becomes `*`)
* You should almost always specify a 32-bit size for an `enum`, i.e. `IL_Result :: enum s32 {`, or `D3DCOMPILE_FLAGS :: enum_flags u32 {`.
* The size of `int` and `float` may be hard to discern; if you can't work it out from the code, comments or documentation then go for 32-bit versions; if your data comes out mangled you can re-apprise.
* Rename any parameter which happens to coincide with a Jai keyword.  `context` -> `ctx` is common, for instance.

Once you have the code compiling and your program running, you need to check the data that's being passed back and forth from the library: incorrect values will likely indicate incorrectly sized struct members, variables, constants, or parameters.  Be especially observant of the types mentioned above.


#### Callbacks

We use two keywords to specify callback types: `#type` and `#c_call`.  `#type` lets us specify the expected parameters of the callback (rather than just using a `*void`), and `#c_call` tells the compiler to use the C ABI.

* We need to specify a `void` return type if that's the case.
* When we write an actual callback procedure to use with our definition, we need to push a new context inside it.

For example:

```jai
IL_Logger_Callback :: #type(level: IL_LoggingLevel, text: *u8, ctx: *void) -> void #c_call;

logger_callback :: (level: IL_LoggingLevel, text: *u8, ctx: *void) #c_call {
    new_context : Context;
    push_context new_context {
        log("%", to_string(text));
    }
}
```

#### Example Conversion

```c
IL_C_API IL_Result IL_SetAdapter(IL_Context* context, IL_AdapterFunctions* adapterFunctions);

typedef void(*IL_Logger_Callback)(IL_LoggingLevel level, const char* text, void* context);

typedef struct IL_Logger
{
    IL_Logger_Callback callback;
    IL_LoggingLevel level;
    void* context;
} IL_Logger;

typedef enum IL_DeviceNotification
{
    IL_DeviceNotification_None = 0,
    IL_DeviceNotification_UpdatedStreamsAvailable = 1,
    IL_DeviceNotification_UpdatedConfig = 2
} IL_DeviceNotification;
```

Becomes:

```jai
IL :: #foreign_library "ILlibrary";

// Ditch the IL_C_API macro and rename `context` to `ctx`.
IL_SetAdapter :: (ctx: *IL_Context, adapterFunctions: *IL_AdapterFunctions) -> IL_Result #foreign IL;

// See above section on callbacks, `const char*` becomes `*u8`.
IL_Logger_Callback :: #type(level: IL_LoggingLevel, text: *u8, ctx: *void) -> void #c_call;

IL_Logger :: struct {
    callback : IL_Logger_Callback;
    level    : IL_LoggingLevel;
    ctx      : *void;
}

// Add `s32` size info to enum
IL_DeviceNotification :: enum s32 {
    IL_DeviceNotification_None                    :: 0;
    IL_DeviceNotification_UpdatedStreamsAvailable :: 1;
    IL_DeviceNotification_UpdatedConfig           :: 2;
}
```

### Rolling your own

TODO.

### Binding to other languages

TODO.

## Program entry point details

As you've seen, the entry point of your program is called `main`, it returns `void` and does not take any arguments.
But, wait, shouldn't it be a `main :: (argc : s32, argv : **u8) -> s32` like in other languages instead ? Well not in Jai! Jai has an intermediate step, where it initialize a few things such as the context, and the command line arguments are cached in the `__command_line_arguments` array.  
The actual entry point of your program is called `__system_entry_point`, and can be found in `modules/Runtime_Support.jai`:  

```
#program_export
__jai_runtime_init :: (argc: s32, argv: **u8) -> *Context #c_call {
    __command_line_arguments.count = argc;
    __command_line_arguments.data  = argv;

    ts := *first_thread_temporary_storage;
    ts.data = first_thread_temporary_storage_data.data;
    ts.size = TEMPORARY_STORAGE_SIZE;

    ts.original_data = first_thread_temporary_storage_data.data;
    ts.original_size = TEMPORARY_STORAGE_SIZE;
    
    first_thread_context.temporary_storage = ts;

    return *first_thread_context;
}

#program_export
__jai_runtime_fini :: (_context: *void) #c_call {
    // Nothing here for now!
}

#program_export "main"
__system_entry_point :: (argc: s32, argv: **u8) -> s32 #c_call {
    __jai_runtime_init(argc, argv);

    push_context first_thread_context {
        __program_main :: () #runtime_support;
        __program_main();
    }
    
    return 0;
}
```  

So, you can see that this procedure does take a `s32` and a `**u8`, and returns a `s32`. It is also marked as `#c_call`, and is exported as `main` so the OS can find it.
This procedure is responsible for initializing the `context`, `temporary_storage`, and the `__command_line_arguments` array by calling `__jai_runtime_init`, defined right before. It then calls `__program_main`, which is the `main` you've defined, after pushing the newly created context.

## Inline Assembly
TODO: Wait until assembly language is more fleshed out before adding more details

TODO: This may be incorrect and incomplete.

Inline assembly can be used to specify exactly what machine language instructions need to be executed in order to get the most optimized code, or doing SIMD instructions for parallelizing data transformations. Here is the basic starter code for inline assembly blocks. Currently, the x64 platform is supported, but there are still a lot of holes in the x64 assembly instructions support.

Places where you can find inline assembly examples: `modules/Atomics`, `modules/Bit_Operations`, `modules/Runtime_Support`.

```
#asm {
  // You can use comments inside assembly language blocks.
  reg1: gpr;    // declare gpr
  
  mov.q reg1, 100; // reg1 = 100
  mov.d reg1, 100;
  mov.w reg1, 100;
  mov.b reg1, 100;
}
```

The `mov` is the assembly instruction that assigns 100 to register1. The `.q` specifies the size of the assignment. Here is the list of different operations:

`.q` is quad-word (64-bit integer). 

`.d` is double-word (32-bit integer).

`.w` is a regular word (16-bit integer).

`.b` is a byte (8-bit integer).

### Assembly Language Data Types
The data types usable within inline assembly are `gpr`, `str`, `vec`, or `omr`.

`gpr` stands for general purpose register.

`str` stands for string, which is an array of 8-bit characters.

`vec` stands for a vector type. This is used for manipulating SIMD instructions

`omr` stands for output modification register

### Pinning a variable to a register
The `===` operator is used to pin variables to general purpose registers. In this simplified byte swap example, result is assigned to a register. The `===` operator can be used to map to registers `a`, `b`, `c`, `d`, `sp`, `bp`, `si`, `di`, or an integer between 0 and 15.

```
byte_swap :: (input: s64) -> s64 {
  result := input;
  #asm { 
     result === a;   // result is represented as register a
     bswap.q result;
  }
  return result;
}
```

### Load and Read Instruction
Here is a basic example to do load effective address. Note that in `rax*4`, the constant must go after the register.
```
#asm {lea.q rax, [rdx + rax*4];}
```

### SIMD Vector Inline Assembly Example

These are some basic SIMD Vector Code for a few 32-bit floats together at the same time. `.x` means to adding 4 floats at the same time, while `.y` indicates adding 8 floats together at the same time.

This example uses `addps.x` to add 4 32-bit floats together at the same time.
```
array := float32.[1, 2, 3, 4];
ptr := array.data;
print("array before: %\n",array); // outputs 1, 2, 3, 4
#asm {
  v: vec;
  movups.x v, [ptr];
  addps.x v, v;
  movups.x [ptr], v;
}
print("array after: %\n", array); // outputs 2, 4, 6, 8
```

This example uses `addps.y` to add 8 32-bit floats together at the same time.
```
array := float32.[1, 2, 3, 4, 5, 6, 7, 8];
ptr := array.data;
print("array before: %\n",array); // outputs 1, 2, 3, 4, 5, 6, 7, 8
#asm {
    v: vec;
    movups.y v, [ptr];
    addps.y v, v, v;
    movups.y [ptr], v;
}
print("array after: %\n", array); // outputs 2, 4, 6, 8, 10, 12, 14, 16
```
