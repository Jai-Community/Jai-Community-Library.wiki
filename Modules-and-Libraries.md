This section covers some of the default modules and libraries that currently come shipped with the Jai Compiler, such as `Basic`, `String`, `Time`, `Random`, `Math`, etc. Community libraries are not covered in this section (but if an overwhelming majority find a particular community library useful, we could possibly include that here too).

## Basic
```
print :: (fmt: string, args: ..Any) -> int
```
Prints out to the console output.

```
get_time :: () -> float
```
Gets the time in seconds.

## String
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


