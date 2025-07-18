Boundary conditions provide optional inflow data for selected upstream stream links. These values are typically time series representing external sources (e.g., upstream reservoirs, coupled hydrologic models, or forcing data from parent basins).

They are configured via the `boundary_conditions` section in the `config.yaml` file.

## Configuration Options

```yaml
boundary_conditions:
  flag: 0  # 0 = no boundary conditions, 1 = load from NetCDF
  folder: "/path/to/BC.nc"         # only required if flag = 1
  varname: "BC"                    # variable name in NetCDF
  id_varname: "LinkID"             # link ID variable in NetCDF
  resolution: 60                   # resolution of the time series (in minutes)
```

## Options Definitions

### **Flag = 0: No Boundary Conditions**

If `flag` is set to `0`, the model disables boundary conditions entirely. No external inflow data will be applied at any link.

- All upstream flow is derived from internal model processes (e.g., runoff or upstream routing).
- No NetCDF file is needed or loaded.
- This is the default and simplest setup for fully internal simulations.

### **Flag = 1: NetCDF Time Series Input**

If `flag` is set to `1`, the model reads boundary condition inflow data from a NetCDF file. These inflows are injected at designated links and replace parent discharge values at each timestep if the LinkID is found in the NetCDF file. 

**Required fields:**

- `folder`: Path to the NetCDF file
- `varname`: Name of the variable containing discharge values
- `id_varname`: Name of the variable containing LinkIDs
- `resolution`: Temporal resolution of the data (in minutes)

**Expected NetCDF Structure:**

- A 2D float variable (e.g., `BC`) with dimensions `[Link, time]` storing inflow values
- A 1D integer variable (e.g., `LinkID`) identifying which link each column corresponds to
- A time axis matching the `resolution` specified in the YAML file

### Important Notes

- **Replaces Parent Flow**: Boundary condition values **override** the calculated parent discharge at the specified link during routing.
- **Missing Time Steps**: If the simulation runs longer than the time dimension of the NetCDF file, inflow values default to **zero** after the last available timestep.
