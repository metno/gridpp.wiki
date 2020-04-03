Under development

## Neighbourhood methods

Neighbourhood calculations on square grids for 'mean', 'min', and 'max' can be calculated as follows:

```python
import gridpp
import numpy as np

data = np.random.rand([100, 100])
radius = 7

data_mean = gridpp.neighbourhood(data, radius, 'mean')
```

To calculate quantiles, use the `neighbourhood_quantile` method:

```python
import gridpp
import numpy as np

data = np.random.rand([100, 100])
radius = 7
quantile = 0.9
num_thresholds = 20

data_mean = gridpp.neighbourhood_quantile(data, quantile, radius, 'mean', num_thresholds)
```

## Downscaling (grid to grid)

The functions `bilinear` and `nearest` can be used to interpolate from one grid to another.

```python
import gridpp
import numpy as np

# Input grid definitions
lons, lats = np.meshgrid(np.arange(0, 30), np.arange(0, 20))
grid = gridpp.Grid(lats, lons)
data = np.random.rand(lons.shape[0], lons.shape[1])

# Output grid definitions
lons_d, lats_d = np.meshgrid(np.arange(0, 30, 0.1), np.arange(0, 20, 0.1))
grid_d = gridpp.Grid(lats_d, lons_d)

data_downscaled = gridpp.bilinear(grid, grid_d, data)
```
## Downscaling (grid to points)

```python
import gridpp
import numpy as np

# Input grid definitions
lons, lats = np.meshgrid(np.arange(0, 30), np.arange(0, 20))
grid = gridpp.Grid(lats, lons)
data = np.random.rand(lons.shape[0], lons.shape[1])

# Output points definitions
lons_d = np.random.rand(20) * 30
lats_d = np.random.rand(20) * 30
points = gridpp.Points(lats_d, lons_d)

data_downscaled = gridpp.bilinear(grid, points, data)
```