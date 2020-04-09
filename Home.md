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

Example dataset for testing gridpp
----------------------------------

We have created a dataset that can be used for testing both the gridpp library and the command-line tool.
The set includes two files that  can be downloaded here: [[input|http://thredds.met.no//thredds/fileServer/metusers/thomasn/gridpp/input.nc]] file (315 MB) and [[output|http://thredds.met.no/thredds/fileServer/metusers/thomasn/gridpp/output.nc]] file (0.7 MB).

The output file contains a small domain covering south eastern Norway and is suitable for quick testing. Download the
[[output_large|http://thredds.met.no/thredds/fileServer/metusers/thomasn/gridpp/output_large.nc]] file (58 MB) if you want to test gridpp on the whole Scandinavian peninsula (but computation time is longer).

The **input.nc** file contains weather forecasts at 2.5 km resolution from the Metcoop-Arome model used operationally by the Norwegian Meteorological Institute and Swedish Meteorological and Hydrological Institute. The forecast was initialized 2016-01-24 at 00 UTC and gives forecasts for 66 hours forward. Temperature, wind speed, and precipitation is included. This will allow you to test most of the features of gridpp.

The **output.nc** file is a template file at 1.0 km resolution that you will create forecasts for.

[[images/t2m.jpg]]