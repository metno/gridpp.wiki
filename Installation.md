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

## Installing the python library only
```bash
pip3 install gridpp --user
```

Installing from source
----------------------

1. Download the source code from the [[latest release|https://github.com/metno/gridpp/releases]]. Unzip
   the file and navigate into the extracted folder.

2. Create a build directory

.. code-block:: bash

   mkdir build

3. Run cmake to set up installation

.. code-block:: bash

   cd build
   cmake ..

This will set up gridpp to be installed in /usr/local/bin on Ubuntu. To specify a custom installation path, use:

.. code-block:: bash

   cmake .. -DCMAKE_INSTALL_PREFIX=<custom path>

If you are developing code, run the following instead:

.. code-block:: bash

   cmake .. -DCMAKE_BUILD_TYPE=DEBUG -DENABLE_TESTS=ON -DGTEST_DIR=/usr/src/gtest

where ``/usr/src/gtest`` is the location of the google test library code.

4. Run cmake to install

.. code-block:: bash

   cmake --build .
   cmake --build . --target install

Installing from debian packages
-------------------------------

Follow instructions here: https://launchpad.net/~metno/+archive/ubuntu/gridpp

## Additional dependencies for developing the code

Optional: If you are developing the code, install the google test library:

```bash
sudo apt-get install libgtest-dev
sudo apt-get install lcov
sudo sudo gem install coveralls-lcov
```