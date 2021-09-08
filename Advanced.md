This page covers advanced Jai language constructs and topics.

TODO: transfer some of the `Getting Started` content that is more advanced to this page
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
