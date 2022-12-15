## Example code

To use gridpp in C++, include the header file and read the API documentation for available functions.

```c++

include <gridpp.h>

int main(void) {

    // Define a coarse-scale grid and create some fake temperature data on this grid
    coarse_lats = gridpp::init_vec2(6, 5);
    coarse_lons = gridpp::init_vec2(6, 5);
    coarse_temperature = gridpp::init_vec2(6, 5);
    for(int y = 0; y < 6; y++) {
        for(int x = 0; x < 5; x++) {
            coarse_lats[y][x] = y;
            coarse_lons[y][x] = x;
            coarse_temperature[y][x] = 2 * y * y + x * x
        }
    }
    coarse_grid = gridpp::Grid(lats, lons)

    // Define the desired-fine scale grid
    fine_lats = gridpp::init_vec2(61, 51);
    fine_lons = gridpp::init_vec2(61, 51);
    for(int y = 0; y < 61; y++) {
        for(int x = 0; x < 51; x++) {
            fine_lats[y][x] = y / 10;
            fine_lons[y][x] = x / 10;
        }
    }
    fine_grid = gridpp::Grid(lats, lons)

    // Perform interpolation from the coarse grid to the fine grid
    fine_temperature = gridpp::bilinear(coarse_grid, fine_grid, coarse_temperature)
}
```

## Compilation
Here is how this can be compiled:
```bash
g++ example.cpp -l gridpp
```