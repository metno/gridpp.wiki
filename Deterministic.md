
## Library examples

[Under development]

The following example uses 3 observations:

```python
obs = [280, 250, 270]
variance_ratios = [0.1, 0.1, 0.1]
points = gridpp.points([60, 59.9, 59.8], [10.7, 10.8, 10.9], [200, 100, 50])
pbackground = gridpp.bilinear(grid, points, ivalues)
h = 10000
v = 200
structure = gridpp.BarnesStructure(h, v)
max_points = 10
output = gridpp.optimal_interpolation(grid, ivalues, points, obs, variance_ratios, pbackground, max_points)
```