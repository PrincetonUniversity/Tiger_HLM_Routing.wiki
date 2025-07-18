Boundary conditions provide optional inflow data for selected upstream stream links. These values are typically time series representing external sources (e.g., upstream reservoirs, coupled hydrologic models, or forcing data from parent basins).

They are configured via the `boundary_conditions` section in the `config.yaml` file.

## Configuration Options

- Boundary conditions are used to overwrite parent discharges for specific links.
- If the simulation time exceeds the number of timesteps in the boundary condition file, the inflow values will default to **zero**.

```yaml
boundary_conditions:
  flag: 0  # 0 = no boundary conditions, 1 = load from NetCDF
  folder: "/path/to/BC.nc"         # only required if flag = 1
  varname: "BC"                    # variable name in NetCDF
  id_varname: "LinkID"             # link ID variable in NetCDF
  resolution: 60                   # resolution of the time series (in minutes)
```