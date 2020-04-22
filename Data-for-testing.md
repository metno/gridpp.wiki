We have created a dataset that can be used for testing both the gridpp library and the command-line tool.
The set includes five files that  can be downloaded here:

Type  | Filename | Valid date | Timesteps | Size |
:-----|:------ |:------ |:------ |:------ |
Observations | [obs.nc](https://thredds.met.no//thredds/fileServer/metusers/thomasn/gridpp/obs.nc) | 20190822T10Z | 1 | 9.3 KB |
Ensemble analysis | [analysis.nc](https://thredds.met.no//thredds/fileServer/metusers/thomasn/gridpp/analysis.nc) | 20190822T10Z | 1 | 110 MB |
Deterministic forecast | [forecast.nc](https://thredds.met.no//thredds/fileServer/metusers/thomasn/gridpp/forecast.nc) | 20190822T00Z | 67 | 200 MB |
Small output grid | [output.nc](https://thredds.met.no//thredds/fileServer/metusers/thomasn/gridpp/output.nc) | | | 700 KB |
Large output grid | [output_large.nc](https://thredds.met.no//thredds/fileServer/metusers/thomasn/gridpp/output_large.nc) | | | 58 MB |

The analysis and forecast files contains NWP output at 2.5 km resolution from the Metcoop Ensemble Prediction System (MEPS) model used operationally by the Norwegian Meteorological Institute, Swedish Meteorological and Hydrological Institute, and the Finnish Meteorological Institute. Temperature and precipitation is included. This will allow you to test most of the features of gridpp.

Only one of the two output files are needed. The small output file contains a small domain covering south eastern Norway and is suitable for quick testing. The large output grid covers the whole Scandinavian peninsula, but the examples will take longer to compute. Both output files are at 1.0 km resolution.

[[images/t2m.jpg]]