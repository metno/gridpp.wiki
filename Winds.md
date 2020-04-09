## Command-line examples

Gridpp can diagnose a number of wind variables based on other variables. This is implemented as a calibrator. Wind can be represented by speed and direction or by x and y components, which must exist. 

```bash
gridpp input.nc output.nc -v windspeed -c diagnoseWind x=x_wind_10m y=y_wind_10m\
                         -v winddir   -c diagnoseWind x=x_wind_10m y=y_wind_10m
```
where x_wind_10m and y_wind_10m are the variable names of the x and y winds, which must exist.

To diagnose x and y components, use:

```bash
gridpp input.nc output.nc -v xwind -c diagnoseWind speed=windspeed direction=winddirection\
                          -v ywind -c diagnoseWind speed=windspeed direction=winddirection
```
where windspeed and winddirection are the variable names of speed and direction.

### Options

- compute (string): which variable to compute. One of "x", "y", "speed", or "direction".
- x (string): name of x-wind variable
- y (string): name of y-wind variable
- speed (string): name of wind speed variable
- direction (string): name of wind direction variable

## Library example

```python
x = 10
y = 5
wind_speed = gridpp.wind_speed(x, y)
```