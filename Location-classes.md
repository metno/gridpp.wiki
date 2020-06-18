The gridpp library supports two classes for describing geographical positions of datasets. The `Grid` class encapsulates a 2 dimensional gridded field of locations. It can be created from 2D vectors of latitude and longitude (degrees) as follows:

```python
grid = gridpp.Grid(lats, lons)
```
The `Points` class encapsulates a 1 dimensional vector of locations. Objects can be created from 1D vectors of latitude and longitude (degrees) as follows:

```python
points = gridpp.Points(lats, lons)
```

The library operates exclusively with latitude,longitude coordinates, instead of x,y coordinates on projected grids. This means grids do not need to be on a specific projection. The latitude/longitude coordinates are converted to 3D spherical coordinates and distances between points are calculated in 3D space. Thus distances do not follow the curvature of the earth byt are straight-line distance through the earth. This has little impact for most applications.

Both classes have efficient methods for retrieving the nearest point, the nearest N points, and all points within a specified radius. `Grid` and `Points` use the helper class `KDTree`, which uses the [[rtree implementation in boost|https://www.boost.org/doc/libs/1_65_1/libs/geometry/doc/html/geometry/reference/spatial_indexes/boost__geometry__index__rtree.html]].

Functions (such as `bilinear`) require both a 2D vector of values, and a `Grid` object to describe the coordinates of the 2D vector.