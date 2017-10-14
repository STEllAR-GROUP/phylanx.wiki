# Linux
## Prerequisites:
* C++ 11 compatible compiler
* cmake [https://cmake.org/](https://cmake.org/)
* boost [http://www.boost.org/](http://www.boost.org/)
* HPX [https://github.com/STEllAR-GROUP/hpx](https://github.com/STEllAR-GROUP/hpx)
* python 3 [https://www.python.org/](https://www.python.org/)
* python3-devel
* pytest  [https://docs.pytest.org/en/latest/getting-started.html](https://docs.pytest.org/en/latest/getting-started.html)
* pybind >= 2.2  [https://github.com/pybind/pybind11](https://github.com/pybind/pybind11)
* eigen3: [http://eigen.tuxfamily.org/index.php?title=Main_Page](http://eigen.tuxfamily.org/index.php?title=Main_Page)

## Build and Install Dependencies
### Essentials
````
sudo apt-get -y install wget python3 python3-dev python3-pip
pip3 install pytest
````
### Eigen
````
wget http://bitbucket.org/eigen/eigen/get/3.3.4.tar.bz2
mkdir eigen-src && tar xf 3.3.4.tar.bz2 -C eigen-src --strip-components 1
cd eigen-src
mkdir build && cd build
cmake -DCMAKE_INSTALL_PREFIX={path_to_eigen3}
make install
````

### pybind11
````
git clone https://github.com/pybind/pybind11.git pybind11-src
cd pybind11-src
mkdir build && cd build
cmake  -DPYBIND11_TEST=OFF -DCMAKE_INSTALL_PREFIX={path_to_pybind11}
make install
````

## Build and Install Phylanx
### 0. Clone the Phylanx git repository
````
git clone git://github.com/STEllAR-GROUP/phylanx.git
````
### 1. Create a build directory
````
cd phylanx
mkdir build
cd build
````

### 2. Invoke CMake from your build directory
````
cmake   -DCMAKE_BUILD_TYPE=Build_Type  \
        -DCMAKE_INSTALL_PREFIX={path_to_phylanx_install_directory} \
        -DHPX_DIR:PATH={path_to_hpx}/lib/cmake/HPX \
        -Dpybind11_DIR={path_to_pybind11}/share/cmake/pybind11/ \\
        {path_to_phylanx_source} 
````
#### Note1:
If you have your own eigen3 installation specify it's location by:
````
-DEigen3_DIR={path_to_eigen3}/share/eigen3/cmake/
````

#### Note2:
If running on Rostam you can use available toolchain, first load necessary modules:
````
module load gcc/7.2.0 cmake/3.9.0
````
Then use available eigen3 and pybind11:
````
-DEigen3_DIR=/opt/mn/eigen/3.3.4/share/eigen3/cmake/
-Dpybind11_DIR=/opt/mn/pybind11/2.2.0/share/cmake/pybind11/ 
````

### 3. Invoke GNU make
````
make
````
### 4. To complete the build and install Phylanx
````
make install
````
### 5. Run tests
````
make tests
````