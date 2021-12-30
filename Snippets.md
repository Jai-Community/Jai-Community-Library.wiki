# Snippets

This is a collection of small code-examples and snippets that might be useful in your development.

## Tiny Snippets


### Naming `#import`

You can name modules that are imported, e.g.
```
Math :: #import "Math";
```
This way you can name-space functions, e.g.
```
y := Math.sqrt(2.0);
```
which can be helpful for naming functions, so in this example, you define
```
// in Math module
sqrt :: (x: float64) -> float64 {...} 
// instead of
math_sqrt :: (x: float64) -> float64 {...}
```


### println
Missing the `println` command? Just use
```
println :: inline (msg: string, args: ..Any) {
    print(msg, ..args);
    print("\n");
}

println :: inline (arg: Any) {
    print("%\n", arg);
}
```

### Swap macro
Simple swap macro. The following code is equivalent to `#define SWAP(a, b) {auto t = a; a = b; b = t;}`, except with much better typechecking and less error prone.
```
swap :: (a: Code, b: Code) #expand {
  t := (#insert a);
  (#insert a) = (#insert b);
  (#insert b) = t;
}
```

### Resizable Array with initial size

This reserves space for `count` number of `T`s and makes the array resizable. 
Same signature as `NewArray`, but returning a `[..]T`.

```
NewResizableArray :: (count: s64, $T: Type, $initialized := true, allocator: Allocator = .{}, alignment: s32 = -1) -> [..]T {
    arr := NewArray(count, T, initialized, allocator, alignment); // ! alloc
    res := resizable(arr);
    res.count = 0;
    return res;
}
```

### Pool memory
Simple usage of `Pool` memory allocator to automatically free memory of a code block:
```
#import "Basic";
Pool :: #import "Pool";

pool :: (code: Code) #expand {
    _pool: Pool.Pool;
    Pool.set_allocators(*_pool);
    
    {
        push_allocator(Pool.pool_allocator, *_pool);
        #insert code;
    }

    print("The pool contains % bytes.\n", _pool.memblock_size - _pool.bytes_left);
    print("Releasing the pool now.\n");
    Pool.release(*_pool);
}
```
Can be used via
```
x: string; // define variables that need to out-live the pool outside
pool(#code {
    // your code here
    x = "some allocated data";
});
print(x);
```

### exit function
exit is a function that immediately terminates the program. Make sure to flush and close any open files and networking sockets you are using before exiting the program.
```
#import "Basic";

main :: () {
  exit(0); // exits the program
}
```

### Get the Time
This small example measures the performance of a piece of code.
```
#import "Time";

secs := get_time();
funct(); // do some work.
secs = get_time() - secs;
print("funct :: () took % seconds\n", secs);
```

### Measure code performance using a macro
You can take the small example that measures the performances of a piece of code, and place it into a macro.
```
performance_test :: (code: Code) #expand {
  secs := get_time();
  #insert code; // do some work.
  secs = get_time() - secs;
  print("Piece of code took % seconds\n", secs);
}
```

### Getting Commandline Arguments
This small example gets the commandline arguments as string array `[] string`.
```
args := get_command_line_arguments();
```

### Open and read the entire file
Elementary example to open and read the entire file.
```
#import "File";

file_name := "hello_sailor.txt";
text, TF := read_entire_file(file_name);
if TF {
  print("File successfully read. Here are the file contents: \n%\n", text);
} else {
  print("Error. Cannot open file.\n");
}
```
### Blocking Console Input

If you want a blocking input in the Windows console, use this:
```
#import "Windows";

kernel32 :: #foreign_system_library "kernel32";

stdin  : HANDLE;
stdout : HANDLE;

ReadConsoleA  :: (
    hConsoleHandle: HANDLE, 
    buff : *u8, 
    chars_to_read : s32,  
    chars_read : *s32, 
    lpInputControl := *void 
) -> BOOL #foreign kernel32;

input :: () -> string {
    MAX_BYTES_TO_READ :: 1024;
    temp : [MAX_BYTES_TO_READ] u8;
    result: string = ---;
    bytes_read : s32;
    
    if !ReadConsoleA( stdin, temp.data, xx temp.count, *bytes_read )
        return "";

    result.data  = alloc(bytes_read);
    result.count = bytes_read;
    memcpy(result.data, temp.data, bytes_read);
    return result;
}

main :: () {
    stdin = GetStdHandle( STD_INPUT_HANDLE );
    str := input();
}
```
Don't forget to remove the CR at the end of lines.

If you want a blocking input in the Linux console, this is the corresponding Linux console input example:
```
#import "Basic";
#import "POSIX";

main :: () {
  buffer: [4096] u8;
  bytes_read := read(STDIN_FILENO, buffer.data, buffer.count-1);
  str := to_string(buffer.data, bytes_read);
  print("Here is the string from console input: %\n", str);
}
```
## Abstracting Loops

When you find you must perform the same loop logic in various places in your program, you may use a one-off `for_expansion` to abstract the pattern.

For example, let's say we have `players`, a buffer array of `Player` structs, and as players join over the network this array gets populated while `player_count` is incremented.  You will want to loop over the connected players in various places in your code, and each time you do you must use the same loop logic, which will be one of these:

```jai
// option (a)

for player_index: 0 .. player_count - 1 {
    player := players[player_index];
    // ...
}


// option (b)

for player, player_index: players {
    if player_index >= player_count  break;
    // ...
}
```

Neither of these options are especially nice; there's more noise than we'd like, and both take two lines to set up (allowing for the possibility of a mistaken omission, particularly with the second option).  

We can use a `for_expansion` to clean this up:

```jai
active_players: struct {};
for_expansion :: (_: *type_of(active_players), body: Code, flags: For_Flags) #expand {
    for `it, `it_index: players {
        if it_index >= player_count  break;
        #insert body;
    }
}
```

Now, any time we want to loop over the active players we simply do this:

```jai
for player: active_players {
    // ...
}
```

## Ad-Hoc print debugging
Sometimes, you want to find bugs in your program in the old-fashioned way: print debugging. Using a print and a defer print statement, you can locate the bug line quickly.

```
function_with_bug :: () {
  print("Entering function_with_bug :: ()\n");
  defer print("Exiting function_with_bug :: ()\n");
}
```

## Quick and Dirty Bytecode Debugger
Jai has a simple bytecode debugger. This bytecode debugger can be accessed by doing `jai -debug main.jai`. To debug your entire program in the bytecode debugger, you can do `#run main()`.


## Unrolling Loops
Sometimes, one might want to unroll loops to optimize a program's execution speed so that the program does less branching. Loops can be unrolled through a mixture of `#insert` directives and macros. In this example below, we unroll a basic for loop that counts from 0 to 10.
```
unroll_for_loop :: (a: int, b: int, body: Code) #expand {
  #insert -> string {
    builder: String_Builder;
    print_to_builder(*builder, "{\n");
    print_to_builder(*builder, "`it: int;\n");
    for i: a..b {
      print_to_builder(*builder, "it = %;\n", i);
      print_to_builder(*builder, "#insert body;\n");
    }
    print_to_builder(*builder, "}\n");
    return builder_to_string(*builder);
  }
}


unroll_for_loop(0, 10, #code {
  print("%\n", it);
});
```

## Handling naming conflicts

Suppose you have two structs in two different files/libraries with the same name, causing a name conflict. You can prefix one or both of the imports to prevent naming conflicts.

```
lib1 :: #import "Lib1";
lib2 :: #import "Lib2";

a: lib1.Object; // create struct "Object" from lib1
b: lib2.Object; // create struct "Object" from lib2
```

## Heap Allocation Routines

The following are the heap allocation routines found inside the Jai `Basic` module. By default, they function basically the same as in C or C++; when you allocate, you also need to free. `alloc` in Jai is the same as `malloc` in C. `alloc` returns a pointer to uninitialized memory. `New` in Jai is the same as `new` in C++.
```
#import "Basic";

a := alloc(size_of(int));  // dynamically heap allocates 8 bytes, alloc returns *void
b := New(int);             // dynamically allocate an int
c := NewArray(10, int);    // dynamically allocates an int array of size 10, type of array is "[] int"
```

These are the corresponding memory freeing routines associated with allocation.
```
#import "Basic";

free(a);       // frees dynamically allocated int variable "a"
free(b);       // frees dynamically allocated int variable "b"
array_free(c); // frees dynamically allocated array "c"
```

## Using defer to close files
After opening a file-like handle, you can use `defer` to close the said handle.
```
#import "File";

file := file_open("my_file.txt");
// do something with the file.
defer file_close(*file);

```

### Adding messages to deprecated functions
You can add string messages after deprecated procedures as warnings to tell someone to use a different procedure or different set of instructions to accomplish what you want.

```
old_function :: () #deprecated "please use the new_function :: () instead" {

}

new_function :: () {

}
```

### Adding Import Path to Compiler

If you want to import custom modules in another directory than the compiler modules:

```
options := Compiler.get_build_options();
import_path: [..] string;
Basic.array_add(*import_path, ..options.import_path);
Basic.array_add(*import_path, "/my/own/path/modules");
options.import_path = import_path;
Compiler.set_build_options(options, workspace);
```


### Using relative pointer-based strings

```odin
S :: struct {
    str : string~s8;
    utf8 : [5]u8;
}

s : S;
s.utf8 = .[0xE3, 0x8B, 0xA1, 0, 0];

write_relative_pointer(u8, *s.str.data, *s.utf8); // In module Basic
s.str.count = 3; // Bytes

print("'%'\n", s.str); // Should print '㋡'
```

### Opening a Window using GLFW

Here is some simple, basic code to open up a window in GLFW. For more tutorials on how to draw triangles and render graphics to a screen, check out: https://learnopengl.com/. The tutorials are in C++, but it might be possible to translate them into Jai.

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

### Simp Starter Code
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

### Bake structs
You can't directly bake a struct at compile time; the closest you can get is to compute the struct then stash its memory representation, and then retrieve it at runtime:

```jai
#import "Basic";
 
 
Foo :: struct {
    x : int;
}
 
foo : Foo;
foo_data :: #run bake_as_u8(make_struct());
 
make_struct :: () -> Foo {
    // compute a struct
    return Foo.{12};
}

bake_as_u8 :: (value : $T) -> [] u8 {
    array : [size_of(T)] u8;
    memcpy(*array, *value, size_of(T));
    return array;
}
 
restore_from_u8 :: (dest: *$T, data: [] u8) {
    value : T;
    memcpy(dest, data.data, size_of(T));
}
 
init :: () {
    restore_from_u8(*foo, foo_data);
}
 
main :: () {
    init();
    print("% % %\n", foo, foo.x, type_of(foo));
}
```


## More advanced snippets

### Tagged Union
A union with an added `tag` to keep track of type of field currently being used. A Tagged Union can be created and typechecked through a metaprogram.

We start with the struct definition. The `fields` parameter in the `Tag_Union` represents the name of the field you want. The `types` are the field's corresponding name:
```
Tag_Union :: struct(fields: [] string, types: []Type) {
  tag: Type;
  #insert -> string {
    builder: String_Builder;
    defer free_buffers(*builder);
    count := fields.count - 1;
    print_to_builder(*builder, "union {\n");
    for i: 0..count {
      print_to_builder(*builder, "  %1: %2;\n", fields[i], types[i]);
 
    }
    print_to_builder(*builder, "}\n");
    result := builder_to_string(*builder);
    return result;
  }
}
```
And define a `set` function for the Tagged Union:
```
set :: (u: *$Tag/Tag_Union, value: $T) {
  #insert -> string {
    count := u.fields.count - 1;
    for i: 0..count {
      if T == Tag.types[i] {
        code :: #string END
           u.tag = type_of(value);
           u.% = value;
        END
        return sprint(code, Tag.fields[i]);
      }
    }
    assert(false, "Invalid value: %\n", T);
    return "assert(false)";
  }
}
```
With both of these definitions, we can define and use a tagged union as follows:
```
fields :: string.["int_a", "float_b", "string_c"];
types  :: Type.[int, float, string];

tag_union: Tag_Union(fields, types);
set(*tag_union, 10);
print("tag_union.int_a=% tag_union.tag=%\n", tag_union.int_a, tag_union.tag);

set(*tag_union, 3.14);
print("tag_union.float_b=% tag_union.tag=%\n", tag_union.float_b, tag_union.tag);

set(*tag_union, "Han Solo");
print("tag_union.string_c=% tag_union.tag=%\n", tag_union.string_c, tag_union.tag);
```

### BLSR - Reset Lowest Set Bit
`BLSR`, or Reset Lowest Set Bit, is an instruction that copies all bits from the source into the destination, and sets the least significant bit to zero. This is equivalent to `a &= a-1`.
You can find more information on `BLSR` [here](https://www.felixcloutier.com/x86/blsr).

```
popbit :: (a: u64) -> u64 #expand {
  #asm { blsr.q a, a; }
  return a;
}
```
Here is an example of using `BSLR`.
```
a: u64 = 0xFF;
print("%\n", formatInt(a, 2));
a = popbit(a);
print("%\n", formatInt(a, 2));
a = popbit(a);
print("%\n", formatInt(a, 2));
a = popbit(a);
print("%\n", formatInt(a, 2));
```
When we run this code, we get:
```
11111111
11111110
11111100
11111000
```

### Reversing 64-bits using Inline Assembly
This is some code to reverse a 64-bit integer, translated from an objdump on a clang intrinsic. `movabs` can be replaced by a `mov.q`.

```
bit_reverse64  :: (x: u64) -> u64 #expand {
  // Modified from clang objdump
  rdi: u64 = x;
  rax, rcx, rdx: u64;
  #asm {
    bswap.q   rdi;
    mov.q     rax, 1085102592571150095;
    and.q     rax, rdi;
    shl.q     rax, 4;
    mov.q     rcx, -1085102592571150096;
    and.q     rcx, rdi;
    shr.q     rcx, 4;
    or.q      rcx, rax;
    mov.q     rax, 3689348814741910323;
    and.q     rax, rcx;
    mov.q     rdx, -3689348814741910324;
    and.q     rdx, rcx;
    shr.q     rdx, 2;
    lea.q     rax, [rdx + rax*4];
    mov.q     rcx, 6148914691236517205;
    and.q     rcx, rax;
    mov.q     rdx, -6148914691236517206;
    and.q     rdx, rax;
    shr.q     rdx;
    lea.q     rax, [rdx + rcx*2];
  }
  return rax;
}
```
### Go style channels
This is a super simple example of Go-style blocking channels. Note that this channel implementation is so simplistic it doesn't do any locking. It should work fine in certain situations but you may want to add locking.

These channels are bounded, synchronous, blocking, and optionally buffered. To turn off buffering, set n=1. It is obviously meaningless to set n=0.

```
Channel :: struct(T: Type, n: u64) {
    buffer      : [n]T;
    writeidx    : u64 = 0;
    readidx     : u64 = 0;
    unread      : u64 = 0;
}

channel_reset :: (c: Channel) {
    c.input = 0;
    c.output = 0;
}

channel_write :: (using c: *Channel($T, $n), data: T) {
    while unread == buffer.count sleep_milliseconds(50);

    buffer[writeidx] = data;
    writeidx = (writeidx + 1) % buffer.count;
    unread += 1;
}

channel_read :: (using c: *Channel($T, $n)) -> T {
    while unread == 0 sleep_milliseconds(50);

    val := buffer[readidx];
    readidx = (readidx + 1) % buffer.count;
    unread -= 1;
    return val;
}

channel_write_array :: (c: *Channel($T, $n), data: []T) {
    // Note: This will block if the channel buffer is full.
    for data channel_write(c, it);
}

channel_read_all :: (c: *Channel($T, $n)) -> [..]T {
    // Note: This will read everything there is currently in the channel.
    out : [..]T;

    while c.unread > 0 array_add(*out, channel_read(c));
    return out;
}

channel_reset :: (c: *Channel($T, $n)) {
    c.unread = 0;
}
```
Obviously, you probably want to use these in a multithreaded situation, and if you use it uncareful you might end up hanging. But here's a single-thread linear example:
```
d : Channel(int, 20);

print("channel d has buffer of %\n", d.buffer.count);

channel_write(*d, 1);
print("Read from d: %\n", channel_read(*d));
channel_write(*d, 2);
print("Read from d: %\n", channel_read(*d));
channel_write(*d, 3);
channel_write(*d, 4);
print("Read from d: %\n", channel_read(*d));
channel_write(*d, 5);
print("Read from d: %\n", channel_read_all(*d));

channel_write_array(*d, int.[10, 20, 30]);
print("Read from d: %\n", channel_read(*d));
channel_reset(*d);
print("Read from d: %\n", channel_read_all(*d));
```

### for_each_member
A quick helper to create some code for each member in a structure. (Not recursive)

```
// %1          = member name
// type_of(%1) = member type
for_each_member :: ($T: Type, format: string) -> string
{
    builder: String_Builder;
    defer free_buffers(*builder);

    struct_info := cast(*Type_Info_Struct) T;
    assert(struct_info.type == Type_Info_Tag.STRUCT);

    for struct_info.members 
    {
        if it.flags & .CONSTANT continue;

        print_to_builder(*builder, format, it.name);
    }

    return builder_to_string(*builder);
}
```

Usage:
```
serialize_structure :: (s: $T, builder: *String_Builder) -> success: bool
{
    #insert #run for_each_member(type_of(s), "if !serialize(s.%1, builder) return false;\n" );
    return true;
}
serialize  :: (to_serialize: int, builder: *String_Builder) -> success: bool { return true; } // @Placeholder
serialize  :: (to_serialize: u16, builder: *String_Builder) -> success: bool { return true; } // @Placeholder

main :: ()
{
    Player :: struct
    {
        status: u16;
        health: int;
    }
    p: Player;
    
    builder: String_Builder;
    defer free_buffers(*builder);

    success := serialize_structure(p, *builder);
}
```

Adds the following to the polymorphic serialize_structure(Player, *String_Builder) function
```
if !serialize(s.status, builder) return false;
if !serialize(s.health, builder) return false;
```
### Interface/Trait

```
#import "Basic";

SomeTrait :: struct(
    type: Type,
    get: (a: type, int) -> int,
    set: (a: *type, int, int) -> ()
){}
get :: inline (a: $A/SomeTrait, i: int) -> int {
    return a.get(a, i);
}
set :: inline (a: *$A/SomeTrait, i: int, val: int) {
    a.set(a, i, val);
}

Foo :: struct {
    using _t: SomeTrait(Foo, foo_get, foo_set);
    data: [4]int;
}
foo_get :: (f: Foo, i: int) -> int {
    return f.data[i];
}
foo_set :: (f: *Foo, i: int, val: int) {
    f.data[i] = val;
}

Bar :: struct {
    using _t: SomeTrait(Bar, bar_get, bar_set);
    data: [8]int;
}
bar_get :: (b: Bar, i: int) -> int {
    return b.data[i] * 2;
}
bar_set :: (b: *Bar, i: int, val: int) {
    b.data[i] = -val;
}

do_sth :: (x: *$X/SomeTrait) {
    set(x, 0, 12345);
}

main :: () {
    f : Foo;
    f.set(*f, 1, 42);
    print("%\n", f);
    print("%\n", f.get(f, 1));

    b : Bar;
    b.set(*b, 2, 42);
    print("%\n", b);
    print("%\n", b.get(b, 2));

    set(*f, 3, 2021);
    set(*b, 3, 2021);
    do_sth(*f);
    do_sth(*b);
    print("%\n", f);
    print("%\n", b);

    print("%\n", get(f, 3));
    print("%\n", get(b, 3));
}
```
### Writing and loading dynamic libraries

Build.jai:

```
// build.jai
#import "Basic";
#import "Compiler";

build :: ()
{
    // Build the dll
    {
        w := compiler_create_workspace();
        options := get_build_options(w);
        options.output_type = .DYNAMIC_LIBRARY;
        options.output_executable_name = "dll";
        set_build_options(options, w);

        compiler_begin_intercept(w);
        add_build_file("dll.jai", w);
        while true {
            message := compiler_wait_for_message();
            if !message || message.kind == .COMPLETE  break;
        }
        compiler_end_intercept(w);
    }

    // Build the exe after 
    {
        w := compiler_create_workspace();
        options := get_build_options(w);
        set_build_options(options, w);
        add_build_file("main.jai", w);
    }

    set_build_options_dc(.{do_output=false});
}

#run build();
```

dll.jai:

```
//dll.jai
#import "Basic";

// Add #c_call and push a fresh context here if you plan on calling this from another language
#program_export dll_func :: ()
{
    print("Hello Sailor");
}
```

main.jai

```
//main.jai
#import "Basic";

main :: ()
{
    dll_func();
}

dll_func :: () #foreign dll;

dll :: #foreign_library "dll";
```