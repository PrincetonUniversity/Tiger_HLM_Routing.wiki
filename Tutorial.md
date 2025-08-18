Provided with the code in the data folder is an example of routing hourly total runoff directly from ERA5Land for the Stony Brook Watershed near Princeton, NJ during 2017 to 2018. 


## Quick Start

First, compile the program using the information found on the [Compiling](https://github.com/PrincetonUniversity/Tiger_HLM_Routing/wiki/Compiling) page.

Second, load the required modules (below if for Tiger3):

```bash
module load intel/2024.2 #optional, but some HDF5/NetCDF modules require it
module load intel-oneapi/2024.2   # Optional, but some HDF5/NetCDF modules require it
module load hdf5/oneapi-2024.2/1.14.4   
module load netcdf/oneapi-2024.2/hdf5-1.14.4/4.9.2
```

Third, create the output directory:
```bash
mkdir ./data/outputs
```


To run the example directly after compiling the script run the following command:

```bash
./bin/routing ./data/config.yaml
```

This should generate the following in the `/data/outputs/` folder
```bash
mytimeseries_2017-01-01_00_00_00.nc  
mytimeseries_2018-01-01_00_00_00.nc  
snapshot_2017-01-01_00_00_00.nc  
snapshot_2018-01-01_00_00_00.nc
max_output_2017-01-01_00_00_00.nc
max_output_2018-01-01_00_00_00.nc
```

## Example Details

For more details on the simulations and how to generate the parameters files, it is recommended that users go through the provided notebook: `example.ipynb`.