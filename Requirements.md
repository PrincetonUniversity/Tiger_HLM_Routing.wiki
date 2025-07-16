## Mandatory requirements:

This codebase is written in C++ and requires a C++17-compliant compiler to build, such as `g++`, `clang++`, or `icc`. Compilation and build management are handled using the `make` utility. This is a Git repository, and Git is required to clone it locally. Alternatively, a ZIP archive can be downloaded directly from the repository's GitHub page.

The build environment also depends on external scientific libraries for data I/O and system utilities. Specifically, the following must be available and correctly configured:

- **C++ Compiler:** Must support the C++17 standard and OpenMP (e.g., `g++ 9+`, `clang++ 10+`, or `icc`)
- **GNU Make:** Used to manage the build process
- **OpenMP:** Required for shared-memory parallelism; enabled using the `-fopenmp` flag in the build
- **Boost.System:** Required for linking; the Boost libraries must be installed and accessible to the linker
- **HDF5** (version 1.14.4): Used for high-performance data I/O
- **NetCDF** (version 4.9.2): Must be built with HDF5 support

The `NETCDF_PATH` environment variable must be set to the NetCDF installation directory. This directory must contain:
- `include/` — for header files
- `lib64/` — for compiled libraries

> Note: The latest version of the GNU compiler (`g++`) is recommended for portability, while the Intel compiler (`icc`) may yield better performance on Intel hardware through vectorization. Ensure your compiler supports the OpenMP standard used in your environment.

---

## Optional requirements (for enhanced features or development):

- **Debugging support:** The Makefile includes an alternate set of compiler flags for debug builds:
