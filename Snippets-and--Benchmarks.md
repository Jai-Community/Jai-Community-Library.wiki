# Snippets / Benchmarks

This is a miscellaneous collection of code-examples and snippets that might be useful in your development.

Benchmarks are code examples created by the Jai Community to stress test the Jai Compiler in terms of code generation quality. If a Jai Beta Community member feels their Jai Programming Language Project is a good stress test of the language, feel free to put up a benchmark of language. Benchmarks generally give a summary of the program, how the code generation is measured, and description of the program.

## Functions / Macros

### Swap macro
Simple swap macro. The following code is equivalent to `#define SWAP(a, b) {auto t = a; a = b; b = t;}`, in C, except with much better typechecking and less error prone.
```
swap :: (a: Code, b: Code) #expand {
  t := (#insert a);
  (#insert a) = (#insert b);
  (#insert b) = t;
}
```

### Blocking Console Input

If you want a blocking input in the Windows console, use this:
```
#import "Windows";

kernel32 :: #system_library "kernel32";

stdin, stdout  : HANDLE;

ReadConsoleA  :: (
    hConsoleHandle: HANDLE, 
    buff : *u8, 
    chars_to_read : s32,  
    chars_read : *s32, 
    lpInputControl := *void 
) -> bool #foreign kernel32;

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
Don't forget to remove the carriage return (e.g. `"\r"`, CR) at the end of lines.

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

## Debugging

### Ad-Hoc print debugging
Sometimes, you want to find bugs in your program in the old-fashioned way: print debugging. Using a print and a defer print statement, you can locate the bug line quickly.

```
function_with_bug :: () {
  print("Entering function_with_bug :: ()\n");
  defer print("Exiting function_with_bug :: ()\n");
}
```

### Quick and Dirty Bytecode Debugger
Jai has a simple bytecode debugger. This bytecode debugger can be accessed by doing `jai -debugger main.jai`. To debug your entire program in the bytecode debugger, you can do `#run main()`.


## Metaprogramming

### Unrolling Loops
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
    #insert #run for_each_member(T, "if !serialize(s.%1, builder) return false;\n" );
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
        options.output_executable_name = "main";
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
#program_export dll_func :: () #c_call {
    new_context: Context;  
    push_context new_context {
        print("Hello Sailor");
    }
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

dll_func :: () #foreign dll #c_call;
dll :: #library "dll";
```

### Build-script with inlining enabled

The following is a minimal build-script that enables inlining (via `inline`).
Compile your program, e.g. `main.jai`, via `jai build.jai - main`.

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
    filename := args[2];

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

### Detect if variable is on Stack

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

## Assembly Language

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

### Intel Intrinsic SIMD translation
There is some Intel Intrinsic SIMD code that is easy to translate into the Jai inline assembly language. However, there are some examples where this can be difficult, especially when the Intel Intrinsic does not come with a corresponding SIMD instruction. This is a list of some difficult to translate instructions, and an effective way of translating them.


### _mm256_set1_epi32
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

## Concurrency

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

## Function and Struct Polymorphism

### Tagged Union
A union with an added `tag` to keep track of type of field currently being used. In this implementation, `tag` is an enum describing which member field is being tagged. We create the enum automatically through `#insert` directives. Type `T` must be a union datatype, as described by the macro `is_union`. A Tagged Union can be created and typechecked through a mix of `Type_Info`, `Types`, and `#modify` directives.
```
Tagged_Union :: struct(T: Type) #modify is_union(T) {
  #insert -> string {
    builder: String_Builder;
    info := type_info(T);
    append(*builder, "tag: Tag;\n");
    append(*builder, "Tag :: enum {\n");
    for member: info.members {
      print_to_builder(*builder, "  tag_%;\n", member.name);
    }
    append(*builder, "}\n");
    return builder_to_string(*builder);
  }
  using data: T;
}
```

Here is the macro `is_union` implementation. As one can infer from the macro name, the type must be a `union` type, and nothing else is accepted as a valid type.
```
is_union :: (T: Type) #expand {
  info := cast(*Type_Info_Struct) T;
  if info.type != .STRUCT then {
    `return false, sprint("Type '%' must be a union datatype", T);
  }

  if !(info.textual_flags & .UNION) {
    `return false, sprint("Type '%' must be a union datatype", T);
  }
  `return true, "";
}
```

We can check at runtime whether the tag is set to that particular type.
```
// checks at runtime whether the the tag is currently set to the
// specific enum.
isa :: inline (u: Tagged_Union($U), $T: Type) -> bool #modify contains(U,T) {
  #insert -> string {
    info_union := cast(*Type_Info_Struct)U;
    info_b := cast(*Type_Info_Struct)T;
    for member: info_union.members {
      if member.type == info_b {
        return sprint("return u.tag == .tag_%;\n", member.name);
      }
    }

    // should not get to here due to #modify directive.
    return "return false;\n";
  }
}
```

We can set the union value and tag using the following code:
```
// sets the union tag to the member tag, followed by an assignment statement.
set :: (tag_union: *Tagged_Union($U), value: $T) #modify contains(U,T) {
  #insert -> string {
    info_union := cast(*Type_Info_Struct)U;
    info_b := cast(*Type_Info_Struct)T;
    for member: info_union.members {
      if member.type == info_b {
        builder: String_Builder;
        print_to_builder(*builder, "tag_union.tag = .tag_%;\n", member.name);
        print_to_builder(*builder, "tag_union.% = value;\n", member.name);
        return builder_to_string(*builder);
      }
    }

    // should not get to here due to #modify directive.
    return "#assert(false);\n";
  }
}
```

The macro `contains` adds the appropriate typechecking to `set` and `isa` functions.
```
contains :: (U: Type, T: Type) #expand {
  info_union := cast(*Type_Info_Struct)U;
  info_b := cast(*Type_Info_Struct)T;
  for member: info_union.members {
    if member.type == info_b {
      `return true, "";
    }
  }
  `return false, sprint("Type '%' is not support in the union", T);
}
```

As a user, one can utilize the `Tagged_Union` as follows:
```
Vec3 :: struct {
  x: float;
  y: float;
  z: float;
}

tag_union: Tagged_Union(union{
  integer: int; 
  float_number: float;
  vec3: Vec3;
});

set(*tag_union, Vec3.{1,2,3});
if isa(tag_union, Vec3) {
  print("% %\n", tag_union.tag, tag_union.vec3);
}

set(*tag_union, 1.0);
if isa(tag_union, float) {
  print("% %\n", tag_union.tag, tag_union.float_number);
}

set(*tag_union, 1);
if isa(tag_union, int) {
  print("% %\n", tag_union.tag, tag_union.integer);
}
```

### Interface/Trait

Below, you will find two approaches to implementing interfaces/traits in Jai. The first one is manual, the second one will use macros.

#### Manual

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
    using #as _t: SomeTrait(#this, foo_get, foo_set);
    data: [4]int;
}
foo_get :: (f: Foo, i: int) -> int {
    return f.data[i];
}
foo_set :: (f: *Foo, i: int, val: int) {
    f.data[i] = val;
}

Bar :: struct {
    using #as _t: SomeTrait(#this, bar_get, bar_set);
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

#### Macro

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
            return false;
        }
        return true;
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

#scope_export

main ::() {
    b := New(B);
    a := *b.a;

    b_cast : *B = cast_with_offset(B, a);

    print("b: %, %\nb_cast: %, %\n", b, <<b, b_cast, <<b_cast);
}
```

### Optional

This type allows to either have a "valid" value or an "invalid" value, either given by a `sentinel` value (e.g. `-1` for integers), or `void`.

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

### Broadcaster / EventBus

The `Broadcaster` is a typical design pattern and allows to send `Event`s to it's subscribers by in turn calling their callbacks.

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

### Macro: Cast to derived function overload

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

### MACRO - Modify Require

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

## Benchmarks

A set of Jai community project benchmarks. Benchmarks are code examples created by the Jai Community to stress test the Jai Compiler in terms of code generation quality. If a Jai Beta Community member feels their Jai Programming Language Project is a good stress test of the language, feel free to put up a benchmark of language. Benchmarks generally give a summary of the program, how the code generation is measured, and description of the program. Ideally, try to compare a Jai program against a similar C program.

### Ceij (Chess Engine in Jai)
This Chess Engine is a state of the art open source chess AI that uses the Minimax Algorithm with Alpha Beta Pruning, just like [Stockfish](https://en.wikipedia.org/wiki/Stockfish_(chess)). This engine uses Efficiently Updatable Neural Networks (NNUE) to evaluate chess positions, and a small handcrafted evaluation for trivial endgames. Because both use the same neural network architecture for the evaluation function, one can compare Ceij to Stockfish one-to-one. It has to be noted that Stockfish will be faster because it uses a hybrid NNUE and handcrafted evaluation approach that makes it faster in some circumstances, while Ceij uses NNUE only and handcrafted evaluation only works for trivial endgames. Stockfish, of course, has more developers working on it, and Ceij may or may not be fully optimized.

As a bitboard chess engine, this serves to measure how well Jai can optimize bit manipulation, as well as optimizing assembly code such as `blsr` (reset lowest set bit), `bsf` (bit scan forward), `popcount`. Since neural networks use matrix multiplication, Ceij supports CPU with no special SIMD as well as CPUs with AVX2 support. SIMD Jai support for NNUE matrix multiplication is implemented using Jai inline assembly.

This Chess Engine was written in around 10,000 lines of code, with modules included, it is around 40,000 lines of code.

#### Perft

[Perft](https://www.chessprogramming.org/Perft) is a debugging technique used to find move generation bugs within a chess engine as well as test the performance of move generation. The move generation code is incredibly important to Minimax Alpha Beta algorithms since a slow move generator will drastically slow down the engine when trying to evaluate millions of nodes.

Ceij and Stockfish use around the same move generation techniques, with small variations of the same algorithm. Ceij uses a legal move generator exclusively, while Stockfish uses pseudo-legal move generation. Here are some of the similar implementation details shared between both engines:
* Fancy Magic Bitboards using `pext` instruction
* 64-bit bitboards used to represent 64 squares
* Bit manipulation
* Zobrist Hashing
* 16-bit Move Encoding
* Using `bit_scan_forward` and `blsr` assembly instructions to serialize bits

Here are some perft results comparing `Ceij` against other engines in terms of time to complete the perft. Lower the number, the less time it takes to complete the perft, and the faster the engine is. This test was done on an Intel Core i5-9600K CPU with 3.70GHz, 6 cores.
|Engine                                                   | Starting Position Perft 7 | Kiwipete Perft 6  |
|---------------------------------------------------------|---------------------------|-------------------|
|[Stockfish 15](https://stockfishchess.org/)              |14.611 seconds             | 35.284 seconds    |
|[Ceij](https://github.com/danieltan1517/chess-jai)       |11.885 seconds             | 24.762 seconds    |
|[Berserk](https://github.com/jhonnold/berserk)           |12.312 seconds             | 30.415 seconds    |

`Ceij` has a faster move generation than `Stockfish` given both use similar algorithms. This means that in terms of regular, non-SIMD, serial code that adds two singular values together, Jai code generation is almost equivalent to C code.

#### Minimax and Search Speed

As a Minimax Algorithm, this program simulates as many chess positions as possible, and evaluates the point score of that particular position using a Neural Network. The better the Nodes per Second, the more positions it evaluates, and the faster the program is. All arithmetic is integer arithmetic, and does **not** use floating point numbers in critical sections of the code.

The following data was taken from the starting position after running `Stockfish` and `ceij` engine for 1 minute using an Intel Core i5-9600K CPU with 3.70GHz, 6 cores. To reproduce the same results on your machine, just open up the engine(s), then type `go movetime 60000`, which tells a UCI chess engine to think for 60,000 ms.

|Engine|Programming Language|SIMD|Nodes per Second|elo|
|------|--------------------|----|----------------|------|
|Stockfish 15|C++|AVX2|1190739|3534|
|Ceij        |Jai|AVX2|1203112|3100|

As one can see, `Ceij` has the same performance speed as `Stockfish`. Comparing Jai to the C implementation, the C implementation makes use of intrinsics to implement SIMD instructions, while the Jai code is inline assembly. The C Intrinsics rely on the compiler optimizing the code magically and transforming it into fast code. The C compiler is moving around and optimizing the intrinsics in complex ways. Originally, `Ceij` was 8% slower than `Stockfish`. However, explicitly optimizing the Jai inline assembly by hand instead of relying on the Jai compiler to optimize the code made `Ceij` just as fast as `Stockfish`.

Here is a link to the [code](https://github.com/danieltan1517/chess-jai)

#### Summary

For regular, non-SIMD, serial code that adds two singular values together, `Jai` code generation is almost equivalent to C code. Any algorithm written in Jai that involves doing math on scalar values will have just as good code generation as doing it in C. When using SIMD instructions, `Jai` SIMD code can be just as fast as the `C` implementation, given that you optimize the SIMD instructions correctly.

## Troubleshooting

This section discusses Jai installation problems, and ways to fix these problems.

### Solution for install problem on Linux distros
On many 64 bit Linux platforms (Mint, Ubuntu, ...) starting the Jai compiler gives the following error message:

```
In Workspace 1 ("First Workspace"):
/etc/jai/modules/POSIX/libc_bindings.jai:243,20: Error: /lib/i386-linux-gnu/libdl.so.2: Dynamic library load failed. Error code 2, message: No such file or directory

    // @header dlfcn.h
    dynamic_linker :: #foreign_system_library "libdl";

/etc/jai/modules/Basic/posix.jai:1,2: Info: This occurred inside a module that was imported here.

    #import "POSIX";

/etc/jai/modules/Default_Metaprogram.jai:435,2: Info: ... which was imported here.

    }
    #import "Basic";

/home/sl3dge/.build/.added_strings_w1.jai:2,2: Info: ... which was imported here.

    #import "Default_Metaprogram";

    dlerror says: /lib/i386-linux-gnu/libdl.so.2: wrong ELF class: ELFCLASS32
```

The main issue here is: **libdl.so.2: wrong ELF class: ELFCLASS32**  
Other similar errors can occur, like:    
**librt.so.1: wrong ELF class: ELFCLASS32**  
**libpthread.so.0: wrong ELF class: ELFCLASS32**

For some reason when you ask for `libdl` or `librt` or `libpthread`, the OS points you to the 32bit version instead of the 64 bit version.

As suggested on the Discord channel, all that is needed to solve these problems is to install **libc6-dev-amd64**.  
This is done by executing the following commands in a terminal:  
```
1) sudo apt-get update -y
2) sudo apt-get install -y libc6-dev-amd64
```

Check with `jai -version`:  
Version: beta 0.1.039, built on 17 September 2022.

Remark:  
1) WSL on Windows with Ubuntu doesn't have this problem on a 64 bit machine.
2) For Simp or other OpenGL modules you need to install libgl-dev.






