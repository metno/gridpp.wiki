Gridpp supports NetCDF/CF files.

Input files
-----------

The name of the latitude variable can be specified using the “lat” option.

Output files
------------

The output file must contain the grid that you want the forecasts to be created on. This means it must as a minimum contain latitude, longitude, and time information. If the file already contains forecast data for a particular variable, then gridpp will overwrite this if this variable is processed. If the variable does not exist, it will be crated.