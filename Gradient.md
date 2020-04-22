In v0.3.0, a combined coastal and elevation gradient approach is implemented. The method first computes an elevation gradient based on land points only, and then computes a land-sea gradient after correcting points in a neighbourhood with the elevation gradient.

The two gradients are then added.

## Library example
```python
import gridpp
ovalues = gridpp.simple_gradient(igrid, ogrid, temp_analysis[:, :, 0], -0.0065)
```

## Elevation gradient
Meteorological variables change predictably with elevation. When a high resolution topography is available, coarse resolution models can be downscaled by fitting the variable to the new topography.

For temperature, a standard 6.5°C/km lapse rate is often applied. In gridpp, this is done using

```bash
gridpp <input> <output> -v T -d gradient constantGradient=-0.0065
```

[[images/elev.jpg]]

```bash
gridpp <input> <output> -v T -d gradient radius=3
```

[[images/model_gradient.jpg]]

## Land-sea gradient

More info

## Options

- downscaler (string): Which basic downscaler should be used before gradients are computed? One of nearestNeighbour (default), bilinear.