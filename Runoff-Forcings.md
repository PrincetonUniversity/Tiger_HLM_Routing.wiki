The primary input for the routing equation is the time series of runoff corresponding to the hillslope for a specific stream link. The model takes runoff from a netCDF file(s) based on the LinkID and time series, controlled via the `runoff.flag` in the `config.yaml`.

## Configuration Options

The `runoff` block in the `config.yaml` looks like this:

```YAML
runoff:
  flag: 1 # 0 = one NetCDF file, 1 = a folder with a list of NetCDF files
  folder: "/runoff_data/" # A file path and name if flag = 0; A path if flag = 1
  varname: "ro" # Runoff Variable name in NetCDF file(s)
  id_varname: "LinkID" # ID variable name in NetCDF file(s)
  resolution: 60 # Time resolution in minutes
  chunk_size: 2000 # Required if flag = 0
```

## Options Definitions

### Flag = 0: A single large NetCDF File
This mode assumes a single NetCDF file containing all runoff data. The file is read in chunks along the time dimension. The `chunk_size` parameter controls how many time steps are processed per iteration. This is useful for handling large files efficiently without loading the entire dataset into memory.
- folder: Full file path to the NetCDF file.
- chunk_size: Number of time steps to read per iteration. Required in this mode.

### Flag = 1: A folder of NetCDF files
In this mode, the model reads from a directory containing multiple NetCDF files. These files are expected to contain segmented time series data (e.g., by year, month, or day). Each file must follow a consistent naming pattern (e.g., `runoff_YYYYMMDD.nc`) where the datetime component is zero-padded for proper sorting.
- `folder`: Path to the directory containing multiple NetCDF files.
- `chunk_size`: Ignored in this mode.

### File Naming Requirements (for `flag = 1`)
When using the folder-based approach:
- All files must follow a consistent naming convention such as `runoff_YYYYMMDD.nc`.
- The date/time portion of the file name must be zero-padded (e.g., runoff_2020_01_01.nc, not runoff_2020_1_1.nc).
- The date resolution can vary (year-only, monthly, daily), but the padding must be consistent for reliable sorting.

## NetCDF File Layout

Each NetCDF file used for runoff input (whether a single file or multiple files in a folder) must follow a consistent structure. The model expects the following dimensions and variables:

### Required Dimensions

- **`LinkID`**: Represents the unique identifier for each stream link or hillslope. This must match the `id_varname` specified in the `config.yaml`.
- **`Time`**: Represents the time dimension. The number of time steps should align with the specified `resolution` (in minutes).

### Required Variables

- **Runoff Variable** (`varname`): A 2D array with shape `[LinkID, Time]` containing runoff values. This variable name must match the `varname` defined in the `config.yaml`.

### Notes

- The **Time** variable can use units like `"minutes since <start_date>"`, but the model primarily relies on the time step count and resolution, not the actual calendar timestamps.
- The data must be ordered such that `ro[i, j]` corresponds to runoff for `LinkID[i]` at `Time[j]`.


## User Guidance

Choosing between `flag = 0` and `flag = 1` depends on the domain size, simulation duration, and available computing resources:

- **`flag = 0`** provides greater control over how much data is read at a time using `chunk_size`, but results in larger NetCDF files. This setup is ideal for:
  - Smaller domains
  - Short-term simulations (e.g., streamflow forecasts)
  - Scenarios where file count should be minimized

- **`flag = 1`** is better suited for:
  - Large domains
  - Long-term simulations (e.g., multi-decade hydrologic studies)
  - Runoff outputs from the **Tiger HLM GPU** model, which produces smaller file sizes due to GPU memory constraints compared to CPU

### Memory and Chunking Recommendations

As a rule of thumb:

- Determine the available memory per HPC node
- Divide that memory by two (for buffer and other processes)
- Use that value to estimate the maximum number of `LinkID × Time` data points that can fit into memory
- This can help guide your choice of `chunk_size` (for `flag = 0`) or file duration (for `flag = 1`)

### Important Notes

- **Do not save model outputs in the same directory as the input runoff data**
- **Simulations will run for as long as input files are**.    
