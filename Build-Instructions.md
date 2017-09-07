# Linux
## Prerequisites:
* python-devel
* pytest
* pybind >= 2.2
* eigen3

## Build and Install
0. Clone the Phylanx git repository
````
git clone git://github.com/STEllAR-GROUP/phylanx.git
````
1. Create a build directory
````
cd phylanx
mkdir build
cd build
````

2. Invoke CMake from your build directory
````
cmake   -DCMAKE_BUILD_TYPE=Build_Type  \
        -DHPX_DIR:PATH={path_to_hpx}/lib/cmake/HPX \
        -Dpybind11_DIR={path_to_pybind11}/share/cmake/pybind11/ \\
        {path_to_phylanx_source} 
````
If you have your own eigen3 installation specify it's location by:
````
-DEigen3_DIR={path_to_eigen3}/share/eigen3/cmake/
````
3. Invoke GNU make
````
make
````
4. To complete the build and install Phylanx
````
make install
````
5. Run tests
````
make tests
````