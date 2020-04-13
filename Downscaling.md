The downscaling component of gridpp interpolates data on one grid to another (usually higher-resolution) grid.

If no downscaler is selected, a nearest neighbour approach is used. Also, if the input grid is equal to the output grid, then no downscaling is needed.

[[images/downscale.png]]

## Library example

Downscaling methods require objects that describe the metadata of the gridpoints.

```python
grid = gridpp.Grid(lats, lons)
```