**[April 9, 2020: This wiki is under a lot of development right now]**

Gridpp a is post-processing tool for gridded weather forecasts. It consists of a **library** of commonly-used methods and a **command-line tool** that can apply these methods to forecast fields in NetCDF files.

Gridpp is written in C++ but offers python and (and soon R) bindings to the functions in the library. The tool is used at MET Norway to produce operational weather forecasts for Yr (https://www.yr.no).

Gridpp includes the following:
- Methods for **downscaling** a forecast from a coarse grid to a fine grid
- Methods for **calibrating** the downscaled grid based on a set of parameters
- Computationally efficient **neighbourhood** methods to compute neighbourhood min, mean, max, and any quantile.
- Data assimilation using **optimal interpolation** (OI) to merge observations and gridded forecasts (deterministic or ensemble).
- Efficient data structures for finding nearest points in a vector or grid of points.

In gridpp, all grids are specified using latitude and longitude coordinates. That is, grids do not need to be on specific projections. This complicates calculations a bit, but makes it a more flexible tool.

## News

Date  | News |
:-----|:------ |
April 9, 2020 | Gridpp is being restructured to expose its API.