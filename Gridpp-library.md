Currently, language bindings for Python exists, but more languages (like R) will be added in the future. All examples in this wiki use the python interface.

## Python

The library comes as a python module, which can be loaded with `import gridpp`. There are no submodules in gridpp, so all functions are accessed with `gridpp.<function>`.

To check that the installation worked, run the following:

```python
import gridpp
print(gridpp.version())
```

The functions in the library generally take scalar or arrays as inputs. Arrays can be passed in as **tuples**,  **lists**, and **numpy arrays**. When a function returns an array, it will return it as a tuple.

### Grid and Points classes

The library consists mostly of functions that take scalars, strings, and vectors as inputs. However, gridpp has several classes.

The **Grid** class encapsulates a 2 dimensional gridded field of locations. The **Points** class encapsulates a 1 dimensional vector of locations. Both classes have member functions for retrieving nearby points.

The Grid class does not require the points to form a regular grid in a known projection. Instead, only the latitude and longitude coordinates are used. The latitude/longitude coordinates are converted to 3D spherical coordinates and distances between points are calculated in 3D space. Thus distances do not follow the curvature of the earth byt are straight-line distance through the earth. This has little impact for most applications. It also allows the grids to be projection-free.

### Required setup for examples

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

This retrives air temperature from the first timestep. To process all timesteps in the file, a for loop across all leadtimes would have to be used.