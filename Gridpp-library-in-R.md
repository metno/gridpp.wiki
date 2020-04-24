[Under development]

The package can be loaded as follows (from the build/extras/SWIG/R folder):

```R
dyn.load("gridpp.so")
source("gridpp.R")
cacheMetaData(1)
```

Functions can be called in the same way as in python. Objects can also be created in the same way. However, class  member functions are called in a different way.

```R
structure = BarnesStructure(10000, 0)
p1 = Point(0, 0)
p2 = Point(0, 0.1)
Structure_corr(structure, p1, p2)
```
