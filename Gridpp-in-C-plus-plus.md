## Example code

To use gridpp in C++, include the header file and read the API documentation for available functions.

```c++
#include <gridpp.h>
#include <iostream>
using namespace gridpp;

int main(void) {

    // Define a 3x2 coarse-scale grid and create some fake temperature data on this grid
    gridpp::vec2 coarse_lats = gridpp::init_vec2(3, 2);
    gridpp::vec2 coarse_lons = gridpp::init_vec2(3, 2);
    gridpp::vec2 coarse_temperature = gridpp::init_vec2(3, 2);
    for(int y = 0; y < coarse_lats.size(); y++) {
        for(int x = 0; x < coarse_lats[y].size(); x++) {
            coarse_lats[y][x] = y;
            coarse_lons[y][x] = x;
            coarse_temperature[y][x] = 2 * y * y + x * x;
        }
    }
    gridpp::Grid coarse_grid = gridpp::Grid(coarse_lats, coarse_lons);

    // Define a 16x11 desired-fine scale grid that is located within the 3x2 grid
    gridpp::vec2 fine_lats = gridpp::init_vec2(11, 6);
    gridpp::vec2 fine_lons = gridpp::init_vec2(11, 6);
    for(int y = 0; y < fine_lats.size(); y++) {
        for(int x = 0; x < fine_lats[y].size(); x++) {
            fine_lats[y][x] = y / 5.0;
            fine_lons[y][x] = x / 5.0;
        }
    }
    gridpp::Grid fine_grid = gridpp::Grid(fine_lats, fine_lons);

    // Perform interpolation from the coarse grid to the fine grid
    gridpp::vec2 fine_temperature = gridpp::bilinear(coarse_grid, fine_grid, coarse_temperature);

    // Print out the temperatures on the two grids
    std::cout << "Coarse scale temperature" << std::endl;
    for(int y = 0; y < coarse_temperature.size(); y++) {
        for(int x = 0; x < coarse_temperature[y].size(); x++) {
            std::cout << " " << coarse_temperature[y][x];
        }
        std::cout << std::endl;
    }
    std::cout << "Fine scale temperature" << std::endl;
    for(int y = 0; y < fine_temperature.size(); y++) {
        for(int x = 0; x < fine_temperature[y].size(); x++) {
            std::cout << " " << fine_temperature[y][x];
        }
        std::cout << std::endl;
    }
}
```

## Compilation
Here is how this program (save it as example.cpp) can be compiled and run:
```bash
g++ example.cpp -l gridpp -fopenmp -o example
./example

```