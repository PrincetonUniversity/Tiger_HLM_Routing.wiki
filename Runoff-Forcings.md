The primary input for the routing equation is the time series of runoff corresponding to the hillslope for a specific stream link. The model takes runoff from a netCDF file(s) based on the LinkID and time series.

## Configuration Options

The `runoff` block in the `config.yaml` looks like this:

```YAML
runoff:
  folder: "/runoff_data/" # A file path to NetCDFs
  varname: "ro" # Runoff Variable name in NetCDF file(s)
  id_varname: "LinkID" # ID variable name in NetCDF file(s)
  resolution: 60 # Time resolution in minutes
  chunk_size: 2000 # Required. Set to 0 to not chunk file(s). If > 0, it is the size of each chunk in resolution. 
```

## Definitions

### Time Chunking

The `chunk_size` parameter controls how many time steps are processed per iteration. This is useful for handling large files efficiently without loading the entire dataset into memory. If the `chunk_size` is set to `0` or exceeds the number of time steps in an input file, the entire runoff dataset will be read into memory. 

### File Naming Requirements
When using the folder-based approach:
- All files must follow a consistent naming convention such as `runoff_YYYYMMDD.nc`.
- The date/time portion of the file name must be zero-padded (e.g., runoff_2020_01_01.nc, not runoff_2020_1_1.nc).
- The date resolution can vary (year-only, monthly, daily), but the padding must be consistent for reliable sorting.

### NetCDF File Layout

Each NetCDF file used for runoff input (whether a single file or multiple files in a folder) must follow a consistent structure. The model expects the following dimensions and variables:

#### Required Dimensions

- **`LinkID`**: Represents the unique identifier for each stream link or hillslope. This must match the `id_varname` specified in the `config.yaml`.
- **`Time`**: Represents the time dimension. The number of time steps should align with the specified `resolution` (in minutes).

#### Required Variables

- **Runoff Variable** (`varname`): A 2D array with shape `[LinkID, Time]` containing runoff values. This variable name must match the `varname` defined in the `config.yaml`.

#### Notes

- The **Time** variable can use units like `"minutes since <start_date>"`, but the model primarily relies on the time step count and resolution, not the actual calendar timestamps.
- The data must be ordered such that `ro[i, j]` corresponds to runoff for `LinkID[i]` at `Time[j]`.


### Memory and Chunking Recommendations

Choosing the `chunk_size` depends on the domain size, simulation duration, and available computing resources. 

As a rule of thumb:

- Determine the available memory per HPC node
- Divide that memory by two (for buffer and other processes)
- Use that value to estimate the maximum number of `LinkID × Time` data points that can fit into memory
- This can help guide your choice of `chunk_size`
- A warning will be displayed if the memory for the simulation chunks is expected to exceed 500 GB.

### Important Notes

- **Do not save model outputs in the same directory as the input runoff data**
- **Simulations will run for as long as input files are**.    
