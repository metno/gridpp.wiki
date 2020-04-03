Under development

## Neighbourhood methods

```python
import gridpp
import numpy as np

data = np.random.rand([100, 100])
radius = 7

data_mean = gridpp.neighbourhood(data, radius, 'mean')
```

## Downscaling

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

data_downscaled = gridpp.bilinear(grid, data, grid_d)
```