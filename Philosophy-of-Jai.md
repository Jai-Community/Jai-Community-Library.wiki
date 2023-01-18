This section addresses some of the language design philosophy of Jai. This is an in-depth look at why certain language design decisions were made in the way they were. The other sections address how to use the programming language, but this section will go in-depth about **why**.

> TODO: section under construction!

## Questions and Answers

### Why can't I swap values with `x,y = y,x`?

You do not want to define `x, y = y, x` because when one gets too picky about what order things happen in, this causes problems for compiler optimizations.