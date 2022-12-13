# Snippets

This is a miscellaneous collection of code-examples and snippets that might be useful in your development.

> TODO: This section is a bit messy, and can be better organized into categories.

## println
Missing the `println` command? Just use
```
println :: inline (msg: string, args: ..Any) {
    print(msg, ..args);
    #if OS == .WINDOWS {
      print("\r\n");
    } else #if OS == .LINUX {
      print("\n");
    }
}

println :: inline (arg: Any) {
    print("%", arg);
    #if OS == .WINDOWS {
      print("\r\n");
    } else #if OS == .LINUX {
      print("\n");
    }
}
```

## Swap macro
Simple swap macro. The following code is equivalent to `#define SWAP(a, b) {auto t = a; a = b; b = t;}`, except with much better typechecking and less error prone.
```
swap :: (a: Code, b: Code) #expand {
  t := (#insert a);
  (#insert a) = (#insert b);
  (#insert b) = t;
}
```

## Resizable Array with initial size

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

## Pool memory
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

## Measure code performance using a macro
You can take the small example that measures the performances of a piece of code, and place it into a macro.
```
performance_test :: (code: Code) #expand {
  secs := get_time();
  #insert code; // do some work.
  secs = get_time() - secs;
  print("Piece of code took % seconds\n", secs);
}
```

## Blocking Console Input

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
Jai has a simple bytecode debugger. This bytecode debugger can be accessed by doing `jai -debugger main.jai`. To debug your entire program in the bytecode debugger, you can do `#run main()`.


## Unrolling Loops
Sometimes, one might want to unroll loops to optimize a program's execution speed so that the program does less branching. Loops can be unrolled through a mixture of `#insert` directives and macros. In this example below, we unroll a basic for loop that counts from 0 to 10.
```
unroll_for_loop :: (a: int, b: int, body: Code) #expand {
  #insert -> string {
    builder: String_Builder;
    init_string_builder(*builder);
    defer free_buffers(*builder);

    append(*builder, "{\n");
    append(*builder, "    `it: int;\n");
    for a..b {
      print_to_builder(*builder, "    it = %;\n", it);
      append(*builder, "    #insert body;\n");
    }
    append(*builder, "}\n");
    return builder_to_string(*builder);
  }
}


unroll_for_loop(0, 10, #code {
  print("%\n", it);
});
```

## Using defer to close files
After opening a file-like handle, you can use `defer` to close the said handle.
```
#import "File";

file := file_open("my_file.txt");
defer file_close(*file);
// do something with the file.

```

## Adding Import Path to Compiler

If you want to import custom modules in another directory than the compiler modules:

```
options := Compiler.get_build_options();
import_path: [..] string;
Basic.array_add(*import_path, ..options.import_path);
Basic.array_add(*import_path, "/my/own/path/modules");
options.import_path = import_path;
Compiler.set_build_options(options, workspace);
```

## Using relative pointer-based strings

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

## Bake structs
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

## Detect if variable is on Stack

J. Blow: _There is no “the heap”, as there are many allocators with their own heaps. If you knew what all the allocators were, you might be able to ask them if it’s in their memory (which we do not provide at this time for the default allocator)._
_Asking if a variable is on the stack is easier. We were going to add a stack-range-reporting intrinsic, but, it’s not really necessary for stuff like this. You just take an address of a local variable at startup, and have your “is this thing on the stack” take an address of its own local variable, and ask if the target address is between those two locations._

Ville : _You could even store that address into context so that you can easily access it everywhere and point to thread own stack._

```
#import "Basic";

#add_context stack_base: *void;

init_stack_checker :: () #expand {
    stack_value: u8;
    context.stack_base = *stack_value;
}

is_in_stack :: (pointer: *void) -> bool {
    stack_value: u8;
    return pointer > *stack_value && pointer < context.stack_base;
}

main :: () {
    init_stack_checker();

    value: int;
    print("value: %\n", is_in_stack(*value));

    external := New(int);
    defer free(external);
    print("external: %\n", is_in_stack(external));
}
```
J. Blow: _The only caveat here being, if you start a new thread you need to call `init_stack_checker()` on that thread. To catch this, it’s probably good to `assert(context.stack_base != null)` inside `is_in_stack()`._


## Tagged Union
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

The above implementation has a drawback in that it cannot be used in combination with `if #complete`, which is handy if you'd like to ensure you update various places in your code when you add a new type to your `Tagged_Union`. This can be supported by replacing the `tag : Type;` member with a `kind : Kind;` enum member, which can be generated (in the `#insert -> string` block in the main struct) to have members with names corresponding to the names in the `types` struct parameter (using the `type_to_string` function in the `Basic` module). Using `if #complete` is more flexible than some custom macro that could be implemented since the cases can be handled in any order and can use `#through` to fallthrough into each other.

## BLSR - Reset Lowest Set Bit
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

## Reversing 64-bits using Inline Assembly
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

### Intel Intrinsic SIMD translation
There is some Intel Intrinsic SIMD code that is easy to translate into the Jai inline assembly language. However, there are some examples where this can be difficult, especially when the Intel Intrinsic does not come with a corresponding SIMD instruction. This is a list of some difficult to translate instructions, and an effective way of translating them.


## _mm256_set1_epi32
The Intel Intrinsic Instruction `_mm256_set1_epi32` initializes 256-bit vector with scalar integer values. This instruction does not corresponding to any Intel AVX instruction. 

The following C++ SIMD code snippet: 
```
#include <immintrin.h>
int value = 1;
auto vector = _mm256_set1_epi16(value);
```
can be translated into:
```
#asm AVX, AVX2 {
  movd xmm0: vec, value;
  pbroadcastw vector: vec, xmm0; 
}
```
The `movd` assembly instruction transfers `value` into the xmm0 vector register, and `pbroadcastw` takes the `xmm0` and broadcasts it to the rest of the values.

## Go style channels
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

## for_each_member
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
## Interface/Trait

Below, you will find two approaches to implementing interfaces/traits in Jai. The first one is manual, the second one will use macros.

### Manual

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
    using _t: SomeTrait(#this, foo_get, foo_set);
    data: [4]int;
}
foo_get :: (f: Foo, i: int) -> int {
    return f.data[i];
}
foo_set :: (f: *Foo, i: int, val: int) {
    f.data[i] = val;
}

Bar :: struct {
    using _t: SomeTrait(#this, bar_get, bar_set);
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

### Macro

Macro definition:

```
// A little rough but it does work
Interface :: (name: string, declarations: Code) -> string #expand {
   builder: String_Builder;
   print_to_builder(*builder, "% :: struct", name);

   root := compiler_get_nodes(declarations);
   assert(root.kind == .BLOCK, "Interface expects code block!", #location(#this));

   specified_parameters: [..]string;

   temp_builder: String_Builder;

   block := cast(*Code_Block)root;
   for stmt: block.statements {
      assert(stmt.kind == .DECLARATION, "Interface arguments must be declarations!", block.location);

      decl := cast(*Code_Declaration)stmt;

      assert(decl.type_inst.type_valued_expression.kind == .PROCEDURE_HEADER, "Interface argument must be procedure header!");
      proc := cast(*Code_Procedure_Header)decl.type_inst.type_valued_expression;

      remove_duplicate_polymorphs :: (decl: *Code_Declaration, params: *[..]string) {
         inst := decl.type_inst;
         while inst.pointer_to inst = inst.pointer_to;

         assert(inst.type_valued_expression.kind == .IDENT);
         type := cast(*Code_Ident)inst.type_valued_expression;

         if type.flags & .DEFINES_POLYMORPH_VARIABLE {
            for <<params if it == type.name {
               type.flags &= ~.DEFINES_POLYMORPH_VARIABLE;
               return;
            }

            array_add(params, type.name);
         }
      }

      for arg: proc.arguments {
         remove_duplicate_polymorphs(arg, *specified_parameters);
      }

      for return_value: proc.returns {
         remove_duplicate_polymorphs(return_value, *specified_parameters);
      }

      print_to_builder(*temp_builder, "%\n", print_declaration(decl));
   }

   str     := builder_to_string(*temp_builder);
   decls   := split(str, "\n");
   skipped := 0;

   decl_strings: [..]string;
   for decls {
      decl := trim_right(replace(it, ";", ""), " \n\t");
      if decl.count <= 0 continue;
      array_add(*decl_strings, sprint("\t%", decl));
   }

   if decl_strings.count {
      append(*builder, "(\n");
      append(*builder, join(..decl_strings, ",\n"));
      append(*builder, "\n)");
   }

   append(*builder, "{};");

   return builder_to_string(*builder);
}
```

Usage:

```
#insert #run
Interface("Summary", #code {
   summarize_author : (s: $SUMMARY) -> string;
   summarize        : (s: $SUMMARY) -> string;
});

summarize_author :: inline (s: Summary) -> string {
   return s.summarize_author(s);
}

summarize :: inline (s: Summary) -> string {
   return s.summarize(s);
}

Tweet :: struct {
   username : string;
   content  : string;
   reply    : bool;
   retweet  : bool;

   using summarize_impl: Summary(
      summarize = (using t: Tweet) -> string {
         return sprint("%: %", username, content);
      },

      summarize_author = (t: Tweet) -> string {
         return "";
      }
   );
}
```



## Writing and loading dynamic libraries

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

## Object-oriented with macros

The following is not to be recommended but here's a proof of the flexibility
of the metaprogramming.

```odin
#import "Basic";
#import "Program_Print";
#import "Compiler";

INJECT_OOP :: (callerCode : Code) -> string {
    nodes := compiler_get_nodes(callerCode);

    builder : String_Builder;

    assert(nodes.kind == .PROCEDURE_CALL);
    procedureExpression := (cast(*Code_Procedure_Call) nodes).procedure_expression;
    assert(procedureExpression.kind == .BINARY_OPERATOR);
    print_to_builder(*builder, "using this := *`");
    print_expression(*builder, (cast(*Code_Binary_Operator) procedureExpression).left);
    print_to_builder(*builder, ";");

    return builder_to_string(*builder);
}

Object :: struct {
    field : int;

    setField :: (value : int, callerCode := #caller_code) #expand {
        #insert #run INJECT_OOP(callerCode);
        if value < 10 then return;
        field = value;
        // Or this.field = value; (or whatever using "this").
    }
}

main :: () {
    object : Object;
    print("%\n", object);

    object.setField(42);
    print("%\n", object);

    object.setField(84);
    print("%\n", object);
}
```

## Recover parent type of inner type

```
#import "Basic";

cast_with_offset :: ($PARENT_TYPE : Type, s : *$INNER_TYPE) -> *PARENT_TYPE 
    #modify {
        offset_in_bytes := get_offset(cast(*Type_Info_Struct)PARENT_TYPE, cast(*Type_Info)INNER_TYPE);
        if (cast(*Type_Info)PARENT_TYPE).type != .STRUCT || offset_in_bytes < 0 {
            INNER_TYPE = null;
        }
    }
{
    offset_in_bytes := #run get_offset(cast(*Type_Info_Struct)PARENT_TYPE, cast(*Type_Info)INNER_TYPE);
    return cast(*PARENT_TYPE)(cast(*u8)s-offset_in_bytes);
}

#scope_file

get_offset :: (struct_ti : *Type_Info_Struct, child_type : *Type_Info) -> s64 {
    for member : struct_ti.members {
        if member.type == child_type && (member.flags & .USING) {
            return member.offset_in_bytes;
        }
    }
    return -1;
}

A :: struct {
    a_value : s64 = 10;
}

B :: struct {
    b_value : s64 = 20;
    using a : A;
}

#run {
    b := New(B);
    a := *b.a;

    b_cast : *B = cast_with_offset(B, a);

    print("b: %, %\nb_cast: %, %\n", b, <<b, b_cast, <<b_cast);
}
```

## Optional

This type allows to either have an "valid" value or a "invalid" value, either given by a `sentinel` value (e.g. `-1` for integers), or `void`.

```
Optional :: struct (Value: Type, sentinel: $Sentinel = void) {

    uses_sentinel :: type_of(sentinel) != type_of(void);

    #if uses_sentinel {
        internal_value: Value = sentinel;
    } else {
        #assert sentinel == void;
        internal_value: Value = ---;
        is_valid: bool;
    }

}

is_valid :: (using optional: Optional) -> bool {
    #if uses_sentinel {
        return internal_value != sentinel;
    } else {
        return is_valid;
    }
}

get :: (optional: Optional) -> value: optional.Value, is_valid: bool #must {
    return optional.internal_value, is_valid(optional);
}

set :: (using optional: *Optional, value: optional.Value) {
    internal_value = value;
    #if !uses_sentinel {
        is_valid = true;
    }
}

clear :: (using optional: *Optional) {
    #if uses_sentinel {
        internal_value = sentinel;
    } else {
        is_valid = false;
    }
}

some :: (value: $Value, $sentinel: $Sentinel = void) -> Optional(Value, sentinel) {
    optional: Optional(Value, sentinel);
    set(*optional, value);
    return optional;
}

none :: ($type: Type, $sentinel: $Sentinel = void) -> Optional(type, sentinel) {
    return Optional(type, sentinel).{};
}

operator == :: (lhs: Optional, rhs: type_of(lhs)) -> bool {
    #if uses_sentinel {
        return lhs.internal_value == rhs.internal_value;
    } else {
        return lhs.is_valid == rhs.is_valid && (!lhs.is_valid || lhs.internal_value == rhs.internal_value);
    }
}
```

## Broadcaster / EventBus

The `Broadcaster` is a typical design pattern and allows to send `Event`s to it's subscribers by in turn callin their callbacks.

```
#import "Basic";

Event :: struct {
    msg: string;
}
event :: (msg: string) -> *Event {
    res := New(Event);
    res.msg = msg;
    return res;
}

Broadcaster :: struct {
    subscriptions: [..]Subscription;
    
    Subscription :: struct {
        subscriber: *void;
        callback: (*void, *Event) -> ();
    }
}
subscribe :: (bus: Broadcaster, sub: *$T, callback: (*T, *Event)) {
    subscription := array_add(*bus.subscriptions);
    subscription.subscriber = sub;
    subscription.callback   = cast((*void, *Event)->())callback;
}
unsubscribe :: (bus: Broadcaster, sub: *$T) {
    for bus.subscriptions {
        if it.subscriber == sub {
            remove it;
        }
    }
}
broadcast :: (bus: Broadcaster, event: *Event, consume_event: bool = true) {
    for bus.subscriptions {
        it.callback(it.subscriber, event);
    }
    if consume_event then free(event);
}

Foo :: struct {}
foo :: () -> *Foo {
    res := New(Foo);
    return res;
}
foo_hello :: (f: *Foo, e: *Event) {
    print("Hello from a Foo: \"%\"\n", e.msg);
}

main :: () {
    bus : Broadcaster;

    f := foo();
    g := foo();
    subscribe(bus, f, foo_hello);
    subscribe(bus, g, foo_hello);

    broadcast(bus, event("what's up?"));

    unsubscribe(bus, f);

    broadcast(bus, event("nothing"));
}
```

## Macro: Cast to derived function overload

The `specialize` macro allows to automatically cast the pointer of a "general" struct to the specialized versions at runtime and call their overloaded functions, see the example below:
```
#import "Basic";
#import "String";

Types :: Type.[Foo, Zap];

Base :: struct {
    b_type: Type;
}
do_sth :: (b: *Base) {
    #insert #run specialize(Types, "do_sth", type_var="b_type");
}
bar :: (base: *Base, msgs: []string) -> bool {
    #insert #run specialize(Types, "bar", .["msgs"], 1, "base", "b_type");
}


Foo :: struct {
    using _b : Base;
}
foo :: () -> *Foo {
    res := New(Foo);
    res.b_type = Foo;
    return res;
}
do_sth :: (f: *Foo) {
    print("Foo!!!\n");
}
bar :: (f: *Foo, msgs: []string) -> bool {
    for msgs {
        print("Foo: %\n", it);
    }
    return true;
}


Zap :: struct {
    using _b : Base;
}
zap :: () -> *Zap {
    res := New(Zap);
    res.b_type = Zap;
    return res;
}
do_sth :: (f: *Zap) {
    print("Zap!!!\n");
}
bar :: (f: *Zap, msgs: []string) -> bool {
    for msgs {
        print("Zap: %\n", it);
    }
    return true;
}


main :: () {
    f := foo();
    b := cast(*Base)f;
    do_sth(b); 
    bar(b, .["hello", "world"]);

    z := zap();
    b = cast(*Base)z;
    do_sth(b); 
    bar(b, .["hello", "world"]);
}


specialize :: (
    enum_array: []Type, 
    fct_name: string, 
    other_fct_args: []string = .[], 
    num_return_vars: int = 0,
    base: string = "b", 
    type_var: string = "type"
) -> string {
    builder : String_Builder;
    print_to_builder(*builder, "if %.% == {\n", base, type_var);

    for enum_array {
        print_to_builder(*builder, "    case %;\n", it);
        print_to_builder(*builder, "        s := cast(*%)%;\n", it, base);
        if num_return_vars != 0 {
            append(*builder, "        ");
            for i: 0..num_return_vars-1 {
                print_to_builder(*builder, "v%", i);
                if i != num_return_vars-1 then
                    append(*builder, ", ");
            }
            print_to_builder(*builder, " := %(s", fct_name);
            if other_fct_args.count != 0 {
                append(*builder, ", ");
                for a, ia: other_fct_args {
                    print_to_builder(*builder, "%", a);
                    if ia != other_fct_args.count-1 then 
                        append(*builder, ", ");
                }
            } 
            append(*builder, ");\n");

            append(*builder, "        return ");
            for i: 0..num_return_vars-1 {
                print_to_builder(*builder, "v%", i);
                if i != num_return_vars-1 then
                    append(*builder, ", ");
            }
            append(*builder, ";\n");
        } else {
            append(*builder, "        ");
            print_to_builder(*builder, "%(s", fct_name);
            if other_fct_args.count != 0 {
                append(*builder, ", ");
                for a, ia: other_fct_args {
                    print_to_builder(*builder, "%", a);
                    if ia != other_fct_args.count-1 then 
                        append(*builder, ", ");
                }
            } 
            append(*builder, ");\n");
        }
    }

    append(*builder, "}\n");

    res := builder_to_string(*builder);
    print(res);
    return res;
}
```

## MACRO - Modify Require

Require a polymorphic function to take parameters of a specific type.

```
ModifyRequire :: (t: Type, kind: Type_Info_Tag) #expand {
    `return (cast(*Type_Info)t).type == kind, tprint("T must be %", kind);
}

foo :: (t: $T) #modify ModifyRequire(T, .ENUM) {
}

Bar :: enum {
    ASD;
}

foo(123); // triggers `Error: #modify returned false: T must be ENUM`
foo(Bar.ASD);
```

## Build-script with inlining enabled

The following is a minimal build-script that enables inlining (via `inline`).
Compile your program, e.g. `main.jai`, via `jai build.jai -- main`.

```
#import "Basic";
#import "Compiler";

#run build();

build :: () {
    w := compiler_create_workspace("Target Program");
    if !w {
        print("Workspace creation failed.\n");
        return;
    }
    
    options := get_build_options(w);

    args := options.compile_time_command_line;
    print("\nargs: %\n", args);
    filename := args[0];

    options.output_executable_name = filename;
    
    // activate inlining
    options.enable_bytecode_inliner = true;
    
    set_build_options(options, w);

    compiler_begin_intercept(w);
    add_build_file(sprint("%.jai", filename), w);
    message_loop();
    compiler_end_intercept(w);

    set_build_options_dc(.{do_output=false});
}

message_loop :: () {
    while true {
        message := compiler_wait_for_message();

        if message.kind == {
            case .COMPLETE;
                break;
        }
    }
}
```