This project uses **OpenMP** for shared-memory parallelization, allowing it to leverage multiple CPU cores for significant speedup.

## Overview of OpenMP

[OpenMP](https://www.openmp.org/) (Open Multi-Processing) is a widely supported API for parallel programming in C++. It provides a simple syntax using compiler directives to parallelize loops and sections of code across threads that share memory.

In this project, OpenMP is enabled through the compiler flag:

```makefile
-fopenmp
```

And used in the code via:

```cpp
#pragma omp parallel for
```

This directive tells the compiler to parallelize the following `for` loop using multiple threads.

## Parallelization Strategy
The core computation in this model processes a stream network consisting of multiple stream links, each belonging to a certain stream level. Within a given level, all stream links are independent, meaning they can be solved in parallel without conflict. This is known as an embarrassingly parallel problem.

The algorithm follows these steps:
1. Iterate level-by-level from headwaters toward the outlet.
2. At each stream level, solve all stream links in parallel using `#pragma omp parallel for`.
3. After a level is completed, move to the next downstream level and repeat.
4. Continue until the outlet is reached.

This structure is highly scalable: the more threads available, the more stream links can be processed in parallel. It is especially efficient for dense stream networks where each level contains many links.

Furthermore, for subsetting the results to specified stream levels, resolutions, and estimation of maximum values, the same logic is applied allowing for efficient write out processes. 

## Thread Configuration
By default, OpenMP runs with only 1 thread unless configured otherwise.

To utilize multiple CPU cores on systems managed by SLURM (or similar schedulers), set the number of threads using the OMP_NUM_THREADS environment variable. For example:

```bash
export OMP_NUM_THREADS=$SLURM_CPUS_PER_TASK
```

This should be set before running the executable to ensure full CPU utilization.
