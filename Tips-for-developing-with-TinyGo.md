## Minimising or eliminating memory allocation

From [@aykevl](https://github.com/aykevl) - One way to find out where heap memory is allocated is using `-gc=none`. You'll get a linker error that should point to the location in the program (except on wasm).