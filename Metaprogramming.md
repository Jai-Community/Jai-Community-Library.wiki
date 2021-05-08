# Metaprogramming introduction
(The following is written for Jai beta 054)

## Default metaprogram

Jai comes with a default metaprogram. 

## Workspaces
A workspace can be created using `compiler_create_workspace`.
```
build :: () {
  w := compiler_create_workspace();
  if !w {
    print("Workspace creation failed.\n");
    return;
  }
  // ... other code
}
```

## Build options
To get the build options for the compiler, create a workspace with the function `compiler_create_workspace` and call `get_build_options` on the workspace created under `compiler_create_workspace`. Here is an example `build` function that demonstrates this:
```
#import "Basic";
#import "Compiler";

build :: () {
  w := compiler_create_workspace();
  if !w {
    print("Workspace creation failed.\n");
    return;
  }
  target_options := get_build_options(w);
  //...other code
}
```
The `Build_Options` struct contains many build options such as enabling/disabling array bounds check, setting the optimization level, switching the backend between LLVM and x64, changing the executable name, and setting the OS target. 

The output type for `target_options` can be specified between no output, executable, dynamic library, and static library. By default, the output type is an executable.
```
target_options.output_type = .NO_OUTPUT;       // specifies no output for the compiler
target_options.output_type = .EXECUTABLE;      // specifies executable as an output for the compiler
target_options.output_type = .DYNAMIC_LIBRARY; // specifies output to be a dynamic library
target_options.output_type = .STATIC_LIBRARY;  // specifies output to be a static library

```
Optimization levels can be toggled between debug and release.
```
target_options.optimization_level = .DEBUG;   // specifies the optimization level to be .DEBUG
target_options.optimization_level = .RELEASE; // specifies the optimization level to be .RELEASE
```
The different backend options can be toggled between -x64 and llvm as follows:
```
target_options.backend = .X64;  // specifies the x64 backend
target_options.backend = .LLVM; // specifies the llvm backend
```
The build options for the llvm and x64 backends can be be set through the `x64_options` and `llvm_options` fields respectively.


Array bounds check can be changed through the `array_bounds_check` field.
```
target_options.array_bounds_check = .OFF; // turns off array bounds check
target_options.array_bounds_check = .ON;  // turns on array bounds check
target_options.array_bounds_check = .ALWAYS;
```
A more comprehensive set of compiler options and details can be found under `Compiler.jai`.

## Compiler message loop
To do a basic and simple compiler message loop, create a workspace, call `compiler_begin_intercept`, add all the files you want to compile, run the compiler message loop, call `compiler_end_intercept`, and finally `#run build()`.

The following `build.jai` example code is the minimum code to run a basic compiler message loop:
```
#import "Basic";
#import "Compiler";

build :: () {
  w := compiler_create_workspace();
  if !w {
    print("Workspace creation failed.\n");
    return;
  }
  target_options := get_build_options(w);
  target_options.output_executable_name = "program";
  set_build_options(target_options, w);

  compiler_begin_intercept(w);
  // add all the files
  add_build_file(tprint("%/main.jai", #filepath), w);  
  while true {
    message := compiler_wait_for_message();
    if !message break;
    if message.kind == {
    case .COMPLETE;
      break;
    }
  }
  compiler_end_intercept(w);
  options := get_build_options();
  options.output_type = .NO_OUTPUT;  // No executable for the primary workspace.
  set_build_options(options);
}

#run build();
```
Create a basic "Hello World" `main.jai` file.
```
#import "Basic";

main () {
  print("Hello World!!!\n");
}
```
These two files, `build.jai` and `main.jai` are enough to get a basic compiler message loop up and running.

## Accessing the AST


# Some Metaprogramming patterns

## Debug and production builds

## Running tests

## Enforcing house rules

## Rust-style borrow checking

