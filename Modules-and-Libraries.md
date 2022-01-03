This section covers some of the default modules and libraries that currently come shipped with the Jai Compiler, such as `Basic`, `String`, `Time`, `Random`, etc. Community libraries are not covered in this section (but if an overwhelming majority find a particular community library useful, we could possibly include that here too).

## Basic


## String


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






