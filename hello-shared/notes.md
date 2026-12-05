# Cross-Compiled C Application and Shared Library

## 1. Toolchain Used
- Architecture: ARM64 (AArch64)
- Cross compiler: aarch64-linux-gnu-gcc
- Operating environment: Ubuntu on WSL

## 2. Build Instructions

The project was built using:

export CROSS_COMPILE=aarch64-linux-gnu-
make clean
make

## 3. Shared Library

The application uses `libmessage.so` as a shared library.

The `message.c` file implements the `print_message()` function, and `main.c` calls this function through `message.h`.

The library was compiled using `-fPIC` and linked using `-shared`.

## 4. Runtime Library Search Path

I used `$ORIGIN` through the linker option:

-Wl,-rpath,'$$ORIGIN'

This allows the dynamic loader to locate `libmessage.so` in the same directory as the executable.

## 5. Problems Encountered and Solutions

- Corrected the optimization flag from `-02` to `-O2`.
- Corrected the linker option from `-W1` to `-Wl`.
- Corrected the Makefile PHONY declaration.
- Verified that both the executable and shared library were generated for ARM64.

## 6. Execution

Execution on ARM64 hardware was not performed because suitable hardware was not available. 
