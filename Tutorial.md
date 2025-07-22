Provided with the code in the data folder is an example of routing hourly total runoff directly from ERA5Land for the Stony Brook Watershed near Princeton, NJ during 2017 to 2018. 


## Quick Start

To run the example directly after compiling the script run the following command:

```bash
./bin/routing ./data/config.yaml
```

This should generate the following in the `/data/outputs/` folder
```bash
mytimeseries_{}.nc
mytimeseries_{}.nc
snapshot_{}.nc
snapshot_{}.nc
```

## Example Details

For more details on the simulations and how to generate the parameters files, it is recommended that users go through the provided notebook: `example.ipynb`.