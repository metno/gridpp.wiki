**Installing from source**

1. Download the source code from the latest release: https://github.com/metno/gridpp/releases. Unzip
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

**Installing from debian packages**

Follow instructions here: https://launchpad.net/~metno/+archive/ubuntu/gridpp