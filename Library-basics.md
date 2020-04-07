Under development

## Python

Run the following code to create variables that are needed by the downscaling methods.

```python
import gridpp
import netCDF4

with netCDF4('input.nc', 'r) as input:
    ilats = input.variables['latitude'][:]
    ilons = input.variables['longitude'][:]
    ivalues = input.variables['air_temperature_2m'][0, :, :]
with netCDF4('output.nc', 'r) as output:
    olats = output.variables['latitude'][:]
    olons = output.variables['longitude'][:]

igrid = gridpp.Grid(ilats, ilons)
ogrid = gridpp.Grid(olats, olons)
```