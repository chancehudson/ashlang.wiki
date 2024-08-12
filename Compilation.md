The ashlang compiler accepts a single entrypoint file, and optionally accepts paths to directories containing function files.

## Functions

Each ashlang source file is a single function. Arguments and return values are optionally specified.

Arguments can be either stack or memory based. Stack arguments are passed by value, memory arguments are passed by pointer. This means all non-scalar arguments can be changed by the function. Vectors and matrices are always stored in memory, scalars are _generally_ stored on the stack (this is not necessarily true if the value is an indexed access in a vector e.g. `v[0]`) .

```
(stack_arg, mem_arg)
# this changes the value for the caller
mem_arg[2] = 1
# this does not change the value for the caller
stack_arg = 2
```

## Entrypoint

The entrypoint file may not accept arguments and may not return a value. To read and write data (input and output signals in circom) builtin functions should be used. Note that these read and write functions can be used in any file.

## Builtins

Builtin functions are defined and implemented by the compiler itself. These functions can be called as usual, but limit the types accepted.