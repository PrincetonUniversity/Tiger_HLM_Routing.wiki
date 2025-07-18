# Makefile  
The codebase uses a manually written `Makefile` located in the top-level directory that has been tested on the Tiger3 HPC system. To build the project, you can use standard `make` commands. Additionally, make sure that HDF5 and NETCDF modules or paths are defined before building. 

Before compiling, it is strongly recommended that you clean any previously built files to ensure a fresh and consistent build:

```bash
make clean
```

Then compile the project:

```bash
make
```

This will generate the final executable:

```bash
bin/routing
```

Additionally, if compiling on Tiger3 you can directly use the compile script provided:

```bash
./compile.sh
```

# Compiler and Flags  

The code uses the GNU C++ compiler (`g++`) and is written in **C++17**. The Makefile includes optimization flags designed to improve performance on modern hardware:

```makefile
CXX := g++
CXXFLAGS := -O3 -march=native -ffast-math -funroll-loops -fopenmp -DNDEBUG -std=c++17
```

If you need to debug the code, an alternative debug configuration is also included (commented out):

```makefile
# CXXFLAGS := -O0 -g -std=c++17 -fno-omit-frame-pointer -fopenmp
```

The following libraries are linked during the build:

```makefile
LDFLAGS := -lboost_system -L${NETCDF_PATH}/lib64 -lnetcdf
```

Ensure that the NETCDF_PATH environment variable is set correctly and points to a valid NetCDF installation.
