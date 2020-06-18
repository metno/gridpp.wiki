Optimal interpolation (OI) can be used to create **gridded analysis** by combining a gridded **background field** (e.g. from an NWP model) with **observations** at points. OI weights the background and the observations based on the uncertainty of each data source.

The OI method in gridpp has the following features:
- Static covariance functions (based on elevation and land/sea boundaries)
- Weather dependent covariance structures from NWP ensembles


Gridpp's OI method does not perform any quality control (QC) on the observations. Check out [[Titanlib|https://github.com/metno/titanlib]], which contains suitable QC functions for this purpose.

So far, OI in gridpp has  been applied to **temperature** (operational temperature forecasts on Yr), **precipitation** (operational gridded analyses at MET Norway), and **cloud ceiling**.

## Covariance structures

The covariance structure for the OI can be specified in two ways. One way is to define a static covariance function that is a function of horizontal distance, vertical distance, and land/sea differences. Gridpp can also use the covariance structure from an ensemble prediction system, which allows the covariance to be weather dependent.

The observations used is limited by three options: ``h``, ``maxLocations``, and ``minRho``. ``h`` sets the horizontal decorrelation length (in meters).

[[images/oi2.png]]

The image below illustrates how stations are selected (green) and discarded (red) for a particular gridpoint. In the left panel, all stations within some radius are selected, which is based on the set values for ``h`` and ``minRho``. 

Stations can be further limited by setting ``maxLocations``. For example, if ``maxLocations=4``, then only the 4 locations with highest rho value are used (as in the right figure). This reduces computation time significantly in some cases. It also allows for the correction to be localized in dense areas, while still allowing for a large ``h`` value such that corrections can be applied in sparse areas.
[[images/oi1.png]]

Observations decorrelate in he vertical too, and is set by the ``v`` option.

## Error variances

OI requires information about the uncertainty of observations and uncertainty of the background. ``sigma`` sets the standard error of the observation. For example, ``sigma=1`` sets the standard error to 1 degree (for temperature). The uncertainty can be modified on a station-by-station basis (see Parameter Files below).

The uncertainty of the background comes from the ensemble spread. This spread is often too low and can therefore be inflated by setting the ``delta`` option. For example, ``delta=2`` doubles the ensemble spread.

## Transformation

A Gaussian assumption is used, however the background and observations can be transformed using a box-cox transformation.

OI is designed for both temperature and precipitation and can be specified using ``type``. When ``type=precipitation``, the background and observations are transformed using a box-cox transformation.

The observations and background can be transformed before the OI is applied by using the ``transform`` option. Currently, only ``transform=boxcox`` is supported. This transformation can be used for precipitation. The ``sigma`` option is set in the transformed space.

## Anti-extrapolation

When OI interpolates the increment between observations, it can in some cases create increments that extrapolate outside the range of values of the increments at the observation points. Gridpp can prevent the extrapolation.

[[images/extrapolation.png]]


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