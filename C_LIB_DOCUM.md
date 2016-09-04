# C library

TODO

Please see `libdevmem.h` 

Implemented by mapping /dev/mem, exactly like in the [devmem utility](http://git.io/vZ5iD)
but physical addresses are relative by default.

The base address for relative offsets is defined in an environment variable. The name of the variable can be #defined at compile time.

The library is just one .c file that should be compiled with the user program. It can be built as a real static or shared library, if wanted.

See also: the config helper script `libdevmem-config`.

## Example

See files ex1.c, ex1.mk in  the source.



