# Modularise-key-value-store-using-dynamic-library

This project demonstrates how to create and use shared (dynamic) libraries in C, and how to dynamically load them at runtime using dlopen(), dlsym(), and dlclose().

A shared library (.so file in Linux) allows multiple programs to use the same compiled code, reducing memory usage and improving modularity.
Shared libraries (.so) are reusable across programs.

-fPIC and -shared flags are required to build .so files.

dlopen() enables runtime (not compile-time) library loading.

LD_LIBRARY_PATH controls where the system searches for .so files.
