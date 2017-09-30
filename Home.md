[This wiki is under construction]

Gridpp is a command-line program to post-processes weather forecast files. The software supports:
- Downscaling from one grid resolution to another
- Calibrating based on observations

Download example files
----------------------
In order to test gridpp, download these two example files: [[input|http://thredds.met.no//thredds/fileServer/metusers/thomasn/gridpp/input.nc]] file and [[output|http://thredds.met.no/thredds/fileServer/metusers/thomasn/gridpp/output.nc]] file.

About the dataset
-----------------

This file contains weather forecasts at 2.5 km resolution from the Metcoop-Arome model used operationally by the Norwegian Meteorological Institute and Swedish Meteorological and Hydrological Institute. Temperature, wind speed, and precipitation is included. This will allow you to test most of the features of gridpp.

Also provided is a template file at 1.0 km resolution that you will create forecasts for.

[[images/t2m.jpg]]