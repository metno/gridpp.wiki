## Gridded distances

* For each gridpoint in a grid, compute the distance to the N nearest observation
* For each gridpoint in a grid, compute the number of observations within a radius
```python
num = 1
radius = 30000
distances = gridpp.distance(points, grid, num)
count = gridpp.distance(points, grid, radius)
```
[[images/distance.png]]