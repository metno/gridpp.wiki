## Humidity

Gridpp can diagnose a number of humidity variables based on other variables. There are several humidity variables: **dewpoint temperature**, **relative humidity**, and **wetbulb temperature**. These can be diagnosed from each other in combination with temperature (and pressure for wetbulb).

```python
value = gridpp.dewpoint(278.15, 0.9)
```
## Wind

Gridpp can diagnose a number of wind variables based on other variables. This is implemented as a calibrator. Wind can be represented by speed and direction or by x and y components, which must exist. 

```
x = 10
y = 5
wind_speed = gridpp.wind_speed(x, y)
```

## Aviation

Gridpp can compute QNH from surface pressure and altitude.

```python
import gridpp
pressure = 90000  # pa
altitude = 1000   # m
qnh = gridpp.qnh(pressure, altitude)
```