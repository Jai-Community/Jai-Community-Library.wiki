This section covers some of the default modules and libraries that currently come shipped with the Jai Compiler, such as `Basic`, `String`, `Time`, `Random`, `Math`, etc. Community libraries are not covered in this section (but if an overwhelming majority find a particular community library useful, we could possibly include that here too).

## Preload
This module is automatically loaded into your program by default. This is the minimal code the compiler needs to compile your program. Here is a list of things found inside preload:
* Type Info Structs
* Any Type
* Allocator definition
* Context definition
* Logger structs and functions
* Stack Trace
* Temporary Storage
* Array Views and Resizable Arrays
* Source Code Location Information

### Getting Commandline Arguments
This small example gets the commandline arguments as string array `[] string`.
```
args := get_command_line_arguments();
```

## Basic
This module contains the "basic" things you probably want in a program. This module is a bit arbitrary in what is put in here. This module will not contain heavyweight libraries such as graphics or GUIs. Here is a brief summary of what can be found in here:
* print functions
* assert
* heap allocation routines
* exit
* String Builder
* time routines
* sleep


### Print
The `print` function is defined in `modules/Basic`, and is used to write strings directly to standard output or console.

Here is the function definition:
```
print :: (format_string: string, args: .. Any) -> bytes_printed: s64;
```

A `%` sign marks the place in which the variable will be printed out at. `%1` prints out the first argument, `%2` prints out the second argument, `%3` prints out the third argument, and so on. `%%` will print out a single `%` sign. 
```
// prints out "Hello, My name is John Newton"
print("Hello, My name is % %\n", "John", "Newton");   


// prints out "Hello, My name is Newton John"
print("Hello, My name is %2 %1\n", "John", "Newton"); 


// prints out "Congratulations! You scored 100% on the test!"
print("Congratulations! You scored 100%% on the test!\n"); 
```

The print function supports internationalization and localization.
```
print("你好！\n"); // prints hello in Chinese.
```

### Formatting Variables
Just like C, Jai supports formatting variables with functions such as `formatFloat`, `formatStruct`, and `formatInt`. These are defined in `modules/Basic/Print.jai`.
```
v := Vector3.{1.0, 2.0, 3.0};
print("v = %\n", formatStruct(v, 
                              use_long_form_if_more_than_this_many_members=2, 
                              use_newlines_if_long_form=true);

i := 0xFF;
print("i = %\n", formatInt(i, base=16)); // prints out the number in hexadecimal
```

### Sleep
`sleep_milliseconds` puts the computer to sleep for `x` milliseconds.
```
sleep_milliseconds :: (milliseconds: u32);
```

### Assert
`assert` is used as a check for if a certain condition true within the code. If an `assert` fails, it causes the program to print out an error message, print out a stack trace to help you diagnose a problem with your program, and kills your process. If the `ENABLE_ASSERT` parameter is set to false, assertions will be removed from the program.

```
assert :: inline (arg: bool, message := "", args: .. Any, loc := #caller_location);
```

### Heap Allocation Routines

The following are the heap allocation routines found inside the Jai `Basic` module. By default, they function basically the same as in C or C++; when you allocate, you also need to free. `alloc` in Jai is the same as `malloc` in C. `alloc` returns a pointer to uninitialized memory. `New` in Jai is the same as `new` in C++.
```
a := alloc(size_of(int));  // dynamically heap allocates 8 bytes, alloc returns *void
b := New(int);             // dynamically allocate an int
c := NewArray(10, int);    // dynamically allocates an int array of size 10, type of array is "[] int"
```

You can cache align a heap allocation by passing an `alignment` parameter to `New`. For example, if you need your heap allocation to be 64-bit cache aligned, you can do:
```
array := NewArray(500, int, alignment=64);
```
to make the array 64-bit cache aligned.

These are the corresponding memory freeing routines associated with allocation.
```
free(a);       // frees dynamically allocated int variable "a"
free(b);       // frees dynamically allocated int variable "b"
array_free(c); // frees dynamically allocated array "c"
```

### Get Time
```
get_time :: () -> float
```
Gets the time in seconds. `get_time` can be used to measure the performance of a piece of code.
```
secs := get_time();
funct(); // do some work.
secs = get_time() - secs;
print("funct :: () took % seconds\n", secs);
```


### exit function
exit is a function that immediately terminates the program. Make sure to flush and close any open files and networking sockets you are using before exiting the program.
```
exit(0); // exits the program
```

### String Builder

```
init_string_builder :: (builder: *String_Builder, buffer_size := -1)
```
This function initializes the `String Builder` .

```
builder: String_Builder;
builder.allocator = temp;
```
This line of code sets the `String_Builder`'s allocator to whatever context allocator one wants. In this case, we set it to the temporary allocator.

```
free_buffers :: (builder: *String_Builder)
```
This function deallocates the `String Builder` memory.

```
append :: (builder: *String_Builder, s: *u8, length: s64)
append :: (builder: *String_Builder, s: string)
append :: (builder: *String_Builder, byte: u8)
```
Appends a string to the buffer. Used to concatenate multiple strings together, for example, when in a loop.

```
print_to_builder :: (builder: *String_Builder, format_string: string, args: ..Any) -> bool
```
Prints out the items to the String_Builder. Has a format similar to the `print` function. Here is an example use case:

```
builder: String_Builder;

number := 42;
print_to_builder(*builder, "My name is: %1 %2. My favorite number is: %3\n", "Issac", "Newton", number);
print("String_Builder output is: [%]\n", builder_to_string(*builder));
```

```
builder_to_string :: (builder: *String_Builder, allocator := context.allocator, extra_bytes_to_prepend := 0) -> string
```
Takes the `String_Builder` contents and returns a string.

## Array
This module contains ways to manipulate `arrays`, and especially dynamically allocated arrays.

```
array_copy :: (array: [] $T) -> [] T;
```
Copies the array and returns the result as an array view.

```
array_free :: (array: [] $T);
```
Frees the heap allocated array.

```
array_add :: (array: *[..]$T, item: T);
```
Adds an element to the end of a dynamically allocated array.

```
array_find :: (array: [] $T, item: T) -> bool, s64;
```
Finds an element in an array.

```
peek :: inline (array: [] $T) -> T;
```
Treats the array as a stack. Peeks the last element of an array.

```
pop :: (array: *[] $T) -> T;
```
Treats the array as a stack. Pops the last element of an array.

```
array_reset :: (array: *[..] $T);
```
Resets all the memory in the array.

```
array_reserve :: (array: *[..] $T, desired_items: s64);
```
Reserves a certain amount of elements in an array.

## File
### Open and read the entire file
Elementary example to open and read the entire file.
```
file_name := "hello_sailor.txt";
text, TF := read_entire_file(file_name);
if TF {
  print("File successfully read. Here are the file contents: \n%\n", text);
} else {
  print("Error. Cannot open file.\n");
}
```

## String
This module contains string manipulation routines.

```
compare :: (a: string, b: string) -> int
```
Compare two strings. This function matches C's strcmp semantics, meaning if `a < b`, return -1, if `a == b`, return 0, and if `a > b`, return 1.

Here is an example use case:
```
result : int;
result = compare("a", "b");
print("result = %\n", result); // prints -1

result = compare("a string", "a string");
print("result = %\n", result); // prints 0

result = compare("b", "a");
print("result = %\n", result); // prints 1
```

```
compare_nocase :: (a: string, b: string) -> int
```
A case insensitive version of `compare`.

```
equal :: (a: string, b: string) -> bool
```
Checks if the two strings are equal. This comparison is case sensitive.

```
equal_nocase :: (a: string, b: string) -> bool
```
Checks if the two strings are equal given no case sensitivity.

## Time

## Random
This module deals with random number generation.
```
random_seed :: (new_seed: u32)
```
This function sets the global random seed to the value passed into the function.

```
random_get_zero_to_one :: () -> float
```
Returns a 32 bit floating point number within the range of 0.0 and 1.0, such as .1358701.

```
random_get_within_range :: (min: float, max: float) -> float
```
Returns a 32 bit floating point number within the range of `min` and `max`.

```
random_get :: () -> u32
```
Returns a 32 bit unsigned integer. This is a random number between 0 and 4,294,967,295.

## Math
This module deals with mathematical operations, such as multiplying `2x2`, `3x3`, and `4x4` matrices, with an emphasis on game programming related math.

Here is a list of scalar constants. A lot of these constants are self-explainatory based on the name.
```
TAU
TAU64

PI
PI64

FLOAT16_MAX
FLOAT16_MIN

FLOAT32_INFINITY
FLOAT32_NAN

FLOAT64_MIN
FLOAT64_MAX
FLOAT64_INFINITY
FLOAT64_NAN

S8_MIN
S8_MAX
U8_MAX
S16_MIN
S16_MAX
U16_MAX
```

A set of common mathematical functions.
```
abs :: (x: int) -> int
```
A set of common mathematical objects.
```
Vector2 :: struct;
Vector3 :: struct;
Vector4 :: struct;
Quaternion :: struct;
Matrix2 :: struct;
Matrix3 :: struct;
Matrix4 :: struct;
```

## GLFW
Here is basic setup code to open up a window in GLFW.
```
#import "glfw";
#import "GL";

main :: () {
  if !glfwInit() then return;
  defer glfwTerminate();

  glfwWindowHint(GLFW_CONTEXT_VERSION_MAJOR, 2);
  glfwWindowHint(GLFW_CONTEXT_VERSION_MINOR, 0);
  window := glfwCreateWindow(640, 480, "GLFW Window", null, null);
  if !window then return;
  defer glfwDestroyWindow(window);

  glfwMakeContextCurrent(window);
  while !glfwWindowShouldClose(window) {
    glfwSwapBuffers(window);
    glfwPollEvents();
  }
}
```
## SIMP
Bare minimum code to open and close a window in Simp
```
#import "Window_Creation";
#import "System";
#import "Basic";
Simp :: #import "Simp";
#import "Input";

main :: () {
  window_width  : s32 = 1920;
  window_height : s32 = 1080;
  render_width  : s32 = 1920;
  render_height : s32 = 1080;

  win := create_window(window_width, window_height, "A Window");
  quit := false;
  Simp.simp_init(win, window_width, window_height, render_width, render_height);
  while !quit {
    update_window_events();
    for get_window_resizes() {
        if it.window == win {
            window_width  = it.width;
            window_height = it.height;
            render_width  = window_width;
            render_height = window_height;
            Simp.update_window(win, window_width, window_height, render_width, render_height);
        }
    }

    for events_this_frame {
        if it.type == .QUIT then 
          quit = true;
    }

    sleep_milliseconds(10);
    Simp.swap_buffers(win);
    reset_temporary_storage();
  }
}
```

## Machine X64
This module contains useful routines for 64-bit x86 computer architecture machines.

### Prefetch
```
prefetch :: (pointer: *void, $hint: Prefetch_Hint);
```
Prefetching is a method for speeding up fetch operations by beginning a fetch operation before the memory is needed.

The `prefetch` hint specifies where to `prefetch` the data to. The `prefetch` hints include `T0`, `T1`, `T2`, and `NTA`
* `T0` prefetches data into all levels of the cache hierarchy
* `T1` prefetches data into level 2 cache and higher
* `T2` prefetches data into level 3 cache and higher, or an implementation-specific choice.
* `NTA` prefetches data into non-temporal cache structure and into a location close to the processor, minimizing cache pollution.

Here is an example use case for prefetching:
```
prefetch(array.data, Prefetch_Hint.T0);
```

### Memory Fence
```
mfence :: ();
```
This instruction does memory fencing. Memory fence performs a serializing operation on all load-from-memory and store-to-memory instructions that were issued prior the `mfence` instruction. This serializing operation guarantees that every load and store instruction that precedes in program order the `mfence` instruction is globally visible before any load or store instruction that follows the `mfence` instruction is globally visible. 

### Pause
```
pause :: ();
```
The PAUSE instruction will de-pipeline memory reads, so that the pipeline is not filled with speculative CMP instructions.

### Get CPU Info and Check Feature
These set of instructions get the CPU info and checks whether a particular assembly instruction is available.
```
cpu_info := get_cpu_info();
if check_feature(cpu_info.feature_leaves, x86_Feature_Flag.AVX2) {
  #asm AVX2 {
    // Here the pxor gets the 256-bit .y version, since that is the default operand size with AVX. In an AVX512
    // block, the default operand size would be the 512-bit .z.
    pxor v1:, v1, v1;
  }
} else {
  // AVX2 is not available on this processor, we have to run our fallback path...
}
```

## Process
This module deals with starting processes from within a process. It handles some basic read/write between a parent and child process, but does not do much that is complex.

```
os_run_command :: (args: .. string, working_directory := "", capture_and_return_output := false, print_captured_output := false, timeout_ms := 0) -> (successfully_launched: bool, exit_code: u32 = 0, output_string := "", error_string := "", timeout_reached := false);
```
This function runs a command based on an array of strings that you send it.

```
process_is_valid :: (p: Process) -> bool;
```
Checks if the process is valid.

```
process_close :: (p: Process) -> exit_code:s32;
```
Closes the process. Returns the exit code of the process.

```
read_entire_pipe :: (fd: s32, builder: *String_Builder, print_result: bool) -> success: bool;
```
Reads the output of the pipe.

```
process_wait :: (p: Process);
```
This function waits until the child process is killed.