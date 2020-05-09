After installing the package, gridpp can be loaded with `import gridpp`. There are no submodules in gridpp, so all functions are accessed with `gridpp.<function>`.

All functions available in the C++ library are also made available in python, with the same function signature. The SWIG interface does type checking and casting when required, and the following types can be used:

C++ type  | Python types |
:-----|:------ |
`float` | Any scalar |
`int` | Any scalar |
`vec` | 1D `np.array`, list, tuple |
`vec2` | 2D `np.array`, list of lists, tuple of tuples |
`vec3` | 3D `np.array`, list of list of lists, tuple of tuple of tuples |
`Statistic` | One of `gridpp.Min`, `gridpp.Mean`, `gridpp.Median`, `gridpp.Max`, `gridpp.Std`, `gridpp.Variance`, `gridpp.Sum` |

Numpy arrays can be of any numeric dtype, such as float32, float64, int32.

As of now, when a function returns an array, it will return it as a tuple.

For example, the C++ function:
```c++
vec2 neighbourhood (const vec2 &input, int radius, Statistic statistic)
```

can be used in python as follows:

```python
>>> import gridpp
>>> gridpp.neighbourhood([[1,2,3],[4,5,6],[7,8,9]], 1, gridpp.Mean)
>>> ((3.0, 3.5, 4.0), (4.5, 5.0, 5.5), (6.0, 6.5, 7.0))
```

### Parallelization

Many gridpp functions are configured to run on multiple processors. To enable this, either set the `OMP_NUM_THREADS=` environment variable to the number of parallel threads to use, or call the following in python, before calling any other functions:

```python
gridpp.set_omp_threads(4)
```

If `OMP_NUM_THREADS=` is not set and `gridpp.set_omp_threads` is never called, a default of 1 thread will be used.

### Required setup for examples

To get ready for the examples in the next sections, run the code below to set up necessary variables (you will also need the [[test datasets|Data-for-testing]]). This retrieves air temperature and precipitation from the observation, analysis, and forecast files as well as metadata about the grids.

```python
import gridpp
import netCDF4
import numpy as np

# Input data
with netCDF4.Dataset('analysis.nc', 'r') as file:
    ilats = file.variables['latitude'][:]
    ilons = file.variables['longitude'][:]
    igrid = gridpp.Grid(ilats, ilons)
    temp_analysis = np.moveaxis(np.squeeze(file.variables['air_temperature_2m'][:]), 0, 2)
    precip_analysis = np.moveaxis(np.squeeze(file.variables['air_temperature_2m'][:]), 0, 2)

with netCDF4.Dataset('forecast.nc', 'r') as file:
    temp_forecast = np.squeeze(file.variables['air_temperature_2m'][:])
    precip_forecast = np.squeeze(file.variables['air_temperature_2m'][:])

# Output grid
with netCDF4.Dataset('output.nc', 'r') as file:
    olats = file.variables['latitude'][:]
    olons = file.variables['longitude'][:]
    ogrid = gridpp.Grid(olats, olons)

# Observations
with netCDF4.Dataset('obs.nc', 'r') as file:
    plats = file.variables['latitude'][:]
    plons = file.variables['longitude'][:]
    pgrid = gridpp.Points(plats, plons)
    temp_obs = file.variables['air_temperature_2m'][:]
    precip_obs = file.variables['precipitation_amount'][:]
```