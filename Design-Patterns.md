# Design Patterns

<br>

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


## New with Temporary Allocator
You can do a temporary storage allocation `New` using the following code:
```
Node :: struct {
  value: int;
  name: string;
}

node  := New(Node, allocator=__temporary_allocator);
array := NewArray(10, int, __temporary_allocator);
```

## Push Temporary Allocator
To use the Temporary Allocator as the context allocator, you can use the `Push_Temporary :: ()` macro to push the temporary allocator to the context. When the scope closes, you get back the allocator prior.

```
#import "Basic";
Push_Temporary();
```

## Using Temporary Allocator as a Stack Allocator
The temporary allocator can act as a stack allocator by using the `auto_release_temp :: ()` macro to set the mark. Allocate whatever you want temporarily, then release all the memory at once when the stack unwinds by setting the mark back to the original location.

```
#import "Basic";
auto_release_temp();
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



