## Library examples

Calibration methods typically require parameters. Parameters are coefficients for the method, which may vary in space. A parameter interpolator can be used for this.

```python
parameters = gridpp.Parameters(obspoints, values, gridpp.Nearest())
```