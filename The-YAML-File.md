## YAML File Format


The YAML file defines all user-facing configuration parameters required to run the routing module. It contains key settings related to input files, simulation options, model parameters, and output control.

This YAML file is passed as a command-line argument when running the executable. The expected usage is:

```bash
./bin/routing config.yaml
```

The program will parse the `config.yaml` file at runtime and use the specified values to initialize the simulation. Any options not used in the simulation can be left blank. 

Below is a representative example of the configuration YAML file used to control the simulation:

```yaml
time:
  start_date: 2010-01-01 00:00:00
  calendar: "julian"

solver:
  rk4_level: 0
  dt: 1.0
  rtol: 1E-4
  atol: 1E-6

parameters:
  filename: "parameter.csv"

initial_conditions:
  flag: 0  
  initial_value: 1.0
  filename: "/inputs/snapshot.nc"
  varname: "snapshot"
  id_varname: "LinkID"

boundary_conditions:
  flag: 0 
  folder: "/inputs/BC.nc"
  varname: "BC"
  id_varname: "LinkID"
  resolution: 60

reservoir:
  flag: 0 
  res_file: "myreslist.csv"

runoff:
  folder: "/runoff_data/"
  varname: "ro"
  id_varname: "LinkID"
  resolution: 60
  chunk_size: 2000

output:
  flag: 1
  level: 4
  resolution: 15
  link_list_filename: "mylinks.csv"
  series_filepath: "/output/mytimeseries"
  snapshot_filepath: "/output/snapshot"
  max_output: 0
  max_output_filepath: '/output/max_output'
```

## Parameter Definitions

- `time`
  - **`start_date`**: Start date and time of the simulation in `YYYY-MM-DD HH:MM:SS` format.
  - **`calendar`**: Type of calendar used. Options:
    - `"julian"` — standard calendar with leap years.
    - `"no_leap"` — simplified calendar without leap years.

- `solver`
  - **`rk4_level`**: Level at which to use RK4 fixed step solver. Users should use only for level 0 or level 1.
  - **`dt`**: Time step size in minutes. Users should leave at 1-minute.
  - **`rtol`**: Relative tolerance for the solver.
  - **`atol`**: Absolute tolerance for the solver.

- `parameters`
  - **`filename`**: Path to a CSV file containing per-link model parameters.

- `initial_conditions`
  - **`flag`**: Determines how initial conditions are applied:
    - `0` — Use a constant value specified by `initial_value`.
    - `1` — Load from a NetCDF file.
  - **`initial_value`**: Constant initial value (used only if `flag = 0`).
  - **`filename`**: Path to the NetCDF file containing initial conditions (only if `flag = 1`).
  - **`varname`**: Name of the variable inside the NetCDF file (only if `flag = 1`).
  - **`id_varname`**: Name of the link ID variable in the NetCDF file (only if `flag = 1`).

- `boundary_conditions`
  - **`flag`**: Controls whether upstream boundary conditions are applied:
    - `0` — No boundary conditions.
    - `1` — Use NetCDF input to provide boundary time series.
  - **`filename`**: Path to the NetCDF file containing boundary data.
  - **`varname`**: Name of the boundary variable in the file (only if `flag = 1`).
  - **`id_varname`**: Name of the link ID variable (only if `flag = 1`).
  - **`resolution`**: Temporal resolution of boundary data in minutes.

- `reservoir` (not implemented yet)
  - **`flag`**:
    - `0` — No reservoir routing. (ONLY OPTION)
    - `1` — Enable reservoir support using a list of link IDs.
  - **`res_file`**: Path to CSV file listing the link IDs that contain reservoirs.

- `runoff`
  - **`folder`**: Path to the folder containing netcdf input files. All netcdf files in a path will be used in the simulation. 
  - **`varname`**: Variable name in the NetCDF files (only if `flag = 1`).
  - **`id_varname`**: Name of the link ID variable (only if `flag = 1`).
  - **`resolution`**: Temporal resolution of the runoff data in minutes.
  - **`chunk_size`** *(optional)*: Size of time chunks to read from a large single NetCDF file (only if `flag = 0`).

- `output`
  - **`flag`**: Controls output behavior:
    - `0` — No output files generated.
    - `1` — Output links based on stream level.
    - `2` — Output specific list of links.
  - **`level`**: Stream level to include in output (only if `flag = 1`).
  - **`resolution`**: Output time series resolution in minutes. This outputs the instantaneous value at a given resolution increment. 
  - **`link_list_filename`**: CSV file listing link IDs to output (only if `flag = 2`).
  - **`series_filepath`**: Base path for writing time series output files (e.g., `timeseries_{time}.nc`).
  - **`snapshot_filepath`**: Base path for writing state snapshots (e.g., `snapshot_{time}.nc`).
  - **`max_output`**: Flag to control where to calculate and output time chunk maximum value per link. 
  - **`max_output_filepath`**: Base path for writing maximum time chunk values (e.g., `max_output_{time}.nc`
