Under development

## Python

To get ready for the examples in the next sections, here is some code that sets up necessary variables:

```python
import gridpp
import netCDF4

# Input grid
with netCDF4('input.nc', 'r) as input:
    ilats = input.variables['latitude'][:]
    ilons = input.variables['longitude'][:]
    ivalues = input.variables['air_temperature_2m'][0, :, :]
    igrid = gridpp.Grid(ilats, ilons)

# Output grid
with netCDF4('output.nc', 'r) as output:
    olats = output.variables['latitude'][:]
    olons = output.variables['longitude'][:]
    ogrid = gridpp.Grid(olats, olons)
```