Basic requirements
------------------

Gridpp supports NetCDF/CF files. The format allows 4 dimensions: x, y, time, and ensemble_member. The files can have additional dimensions, but these will be ignored. The dimenion names are auto-detected, but can all be specified using options.

In addition, the files must contain variables that specify the latitude and longitude of all grid points. These variables can be 1D vectors for data on regular lat/lon grids. Otherwise they must be 2D.

Some methods use elevation and/or land-area-fraction information. To use these methods, both input and output files must contain these fields.

Input files
-----------

The name of the latitude variable can be specified using the “lat” option.

Output files
------------

The output file must contain the grid that you want the forecasts to be created on. This means it must as a minimum contain latitude and longitude information. If the file already contains forecast data for a particular variable, then gridpp will overwrite this if this variable is processed. If the variable does not exist, it will be created.