Uses the four nearest neighbours and interpolates bilinearly between those.

## Command-line example

```bash
gridpp input.nc output.nc -v air_temperature_2m -d bilinear
```

## Library example

```python
import gridpp
ovalues = gridpp.bilinear(igrid, ogrid, temp_analysis[:, :, 0])
```