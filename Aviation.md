Gridpp can compute QNH from surface pressure and altitude.

## Command-line example

## Library example

```python
import gridpp
pressure = 90000  # pa
altitude = 1000   # m
qnh = gridpp.qnh(pressure, altitude)
```