We have created a dataset that can be used for testing both the gridpp library and the command-line tool.
The set includes two files that  can be downloaded here: [[input|http://thredds.met.no//thredds/fileServer/metusers/thomasn/gridpp/input.nc]] file (315 MB) and [[output|http://thredds.met.no/thredds/fileServer/metusers/thomasn/gridpp/output.nc]] file (0.7 MB).

Type  | Valid date | Size |
:-----|:------ |:------ |
[Observations](http://thredds.met.no//thredds/fileServer/metusers/thomasn/gridpp/obs_20190822T10Z.nc) | 20190822T10Z | 9.3 KB |
[Ensemble analysis](http://thredds.met.no//thredds/fileServer/metusers/thomasn/gridpp/meps_20190822T10Z.nc) | 20190822T10Z | 110 MB |
[Deterministic forecast](http://thredds.met.no//thredds/fileServer/metusers/thomasn/gridpp/arome_20190822T00Z.nc) | 20190822T00Z | 200 MB |
[Small output grid](http://thredds.met.no//thredds/fileServer/metusers/thomasn/gridpp/output_small.nc) | | 700 KB |
[Large deterministic output grid](http://thredds.met.no//thredds/fileServer/metusers/thomasn/gridpp/output.nc) | | 58 MB |

The output file contains a small domain covering south eastern Norway and is suitable for quick testing. Download the
[[output_large|http://thredds.met.no/thredds/fileServer/metusers/thomasn/gridpp/output_large.nc]] file (58 MB) if you want to test gridpp on the whole Scandinavian peninsula (but computation time is longer).

The **input.nc** file contains weather forecasts at 2.5 km resolution from the Metcoop-Arome model used operationally by the Norwegian Meteorological Institute and Swedish Meteorological and Hydrological Institute. The forecast was initialized 2016-01-24 at 00 UTC and gives forecasts for 66 hours forward. Temperature, wind speed, and precipitation is included. This will allow you to test most of the features of gridpp.

The **output.nc** file is a template file at 1.0 km resolution that you will create forecasts for.

[TODO: Add a file with observations for testing OI]

[[images/t2m.jpg]]