The downscalers in gridpp interpolate data on one grid to another (usually higher resolution) grid. If no downscaler is selected, a nearest neighbour approach is used. Also, if the input grid is equal to the output grid, then no downscaling is needed.

Nearest neighbour
```bash
gridpp input.nc output.nc -v air_temperature_2m -d nearestNeighbour
```

## Bilinear
```bash
gridpp input.nc output.nc -v air_temperature_2m -d bilinear
```

## Gradient-based

The following applies a 6.5°C/km lapse rate:
```bash
gridpp input.nc output.nc -v air_temperature_2m -d gradient constantGradient=-0.0065
```

[[images/elev.jpg]]

The following uses a local gradient based on a neighbourhood with radius of 3 gridpoints:

```bash
gridpp input.nc output.nc -v air_temperature_2m -d gradient radius=3
```

[[images/model_gradient.jpg]]