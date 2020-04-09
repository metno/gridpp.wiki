There are three components to gridpp: The gridpp command-line tool, the gridpp library, and the gridpp python package.

## Required dependencies
- [[Boost|https://www.boost.org/]] >= 1.59
- [[Armadillo|http://arma.sourceforge.net/]] >= 6.6
- [[GNU Scientific Library|https://www.gnu.org/software/gsl/]]
- [[Netcdf|https://www.unidata.ucar.edu/software/netcdf/]]

On Ubuntu Bionic, these can be installed like this:
```bash
sudo apt-get update
sudo apt-get install libboost-all-dev
sudo apt-get install libgsl0-dev libblas-dev
sudo apt-get install netcdf-bin libnetcdf-dev
sudo apt-get install cmake
sudo apt-get install libarmadillo6 libarmadillo-dev
```

Note that Ubuntu Xenial only has Armadillo 6.5 in its apt repository. In that case you need to install  [[Armadillo 6.6|http://arma.sourceforge.net/]] or later manually.

## Installing the python interface to gridpp only
The python package is available on [[pypi.org|https://pypi.org/project/gridpp/]]. Provided you have installed the dependencies listed above, you can install the most recent release of the python package as follows:
```bash
pip3 install gridpp --user
```

To check that the installation worked, run the following in python3:
```python
import gridpp
print(gridpp.version())
```

## Full gridpp installation from source

1. Either download the source code from the [[latest release|https://github.com/metno/gridpp/releases]], unzip
   the file and navigate into the extracted folder; or clone the repo from github.

2. Create a build directory

```bash
mkdir build
```

3. Run cmake to set up installation

```bash
cd build
cmake ..
```

This will set up the gridpp command-line tool to be installed in /usr/local/bin on Ubuntu. To specify a custom installation path, use:

```bash
cmake .. -DCMAKE_INSTALL_PREFIX=<custom path>
```

4. Run cmake to install

```bash
cmake --build .
cmake --build . --target install
```
## Additional dependencies for developing the code

Optional: If you are developing the code, install the google test library:

```bash
sudo apt-get install libgtest-dev
sudo apt-get install lcov
sudo sudo gem install coveralls-lcov
```

Change the cmake step above to the following:

```bash
cmake .. -DCMAKE_BUILD_TYPE=DEBUG -DENABLE_TESTS=ON -DGTEST_DIR=/usr/src/gtest
```

where ``/usr/src/gtest`` is the location of the google test library code.
