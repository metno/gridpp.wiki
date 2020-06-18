Gridpp can diagnose a number of humidity variables based on other variables. 

## Humidity
There are several humidity variables: **dewpoint temperature**, **relative humidity**, and **wetbulb temperature**. These can be diagnosed from each other in combination with temperature (and pressure for wetbulb):

```python
temperature = 278
dewpoint = 275
rh = 0.9
pressure = 101325
value = gridpp.dewpoint(temperature, rh)
value = gridpp.relative_humidity(temperature, dewpoint)
value = gridpp.wetbulb(temperature, pressure, rh)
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