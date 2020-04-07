The approach will give box like fields if the output field is much higher resolution than the input field.

The advantage of the method is that if the values in the input field are physically realistic, then the values in the output field are also realistic.

## Options

None

## Command-line example

```bash
gridpp input.nc output.nc -v air_temperature_2m -d nearestNeighbour
```

## Python example

```python
import gridpp
ovalues = gridpp.nearest(igrid, ogrid, ivalues)
```
[[images/orig.jpg]]