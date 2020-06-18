Neighbourhood methods compute for each gridpoint a statistic based on values within a neighbourhood surrounding this gridpoint.

The functions in gridpp look like this:
```python
values = gridpp.neighbourhood(input, radius, statistic)
```
where `input` is a 2D field, `radius` is the half-width of the neighbourhood, and `statistic` is one of `gridpp.Mean`, `gridpp.Min`, `gridpp.Max`, `gridpp.Std`, `gridpp.Variance`, or `gridpp.Sum`.

## Ensemble neighbourhoods

Neighbourhoods can also be computed by pooling ensemble members together, creating a single field (instead of one field for each ensemble member). For this use:

```python
values = gridpp.neighbourhood_ens(input, radius, statistic)
```
where `input` in this case is a 3D field, with the ensemble dimension being last.

To compute the neighbourhood mean on a 15x15 square neighbourhood, use:

```python
radius = 7
ovalues = gridpp.neighbourhood(ivalues, radius, gridpp.Mean)
```
## Neighbourhood quantiles

To compute neighbourhood quantiles (such as median) use:
```python
values = gridpp.neighbourhood_quantile(input, quantile, radius)
values = gridpp.neighbourhood_quantile_ens(input, quantile, radius)
```

## Fast neighbourhood quantiles
The standard neighbourhood_quantile function is computationly expensive. To significantly reduce computation, at the cost of accuracy, use:
```python
values = gridpp.neighbourhood_quantile_fast(input, quantile, radius, thresholds)
values = gridpp.neighbourhood_quantile_ens_fast(input, quantile, radius, thresholds)
```
where `thresholds` is a vector of approximation thresholds. Gridpp computes for each threshold, the fraction of the neighbourhood that exceeds each threshold, and computes the quantile from these fractions using piecewise-linear interpolation.


```python
radius = 7
quantile = 0.9
num_thresholds = 20
ovalues = gridpp.neighbourhood_quantile(ivalues, quantile, radius, num_thresholds)
```

To calculate ensemble neighbourhoods, use the `_ens` functions:
```python
ivalues_ens = np.random.rand([100, 80, 10]) # 10 member ensemble
radius = 7
ovalues = gridpp.neighbourhood_ens(ivalues_ens, radius, gridpp.Mean)
```