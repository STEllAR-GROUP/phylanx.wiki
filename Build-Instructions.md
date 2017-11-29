# Prerequisites:
* C++ 14-compatible compiler
* CMake (2.8.10 or newer) https://cmake.org/
* Boost (1.57.0 or newer) http://www.boost.org/
* HPX https://github.com/STEllAR-GROUP/hpx
* Python 3 https://www.python.org/
* python3-devel
* pytest https://docs.pytest.org/en/latest/getting-started.html
* pybind 2.2+ https://github.com/pybind/pybind11
* Blaze: https://bitbucket.org/blaze-lib/blaze
* A BLAS and LAPACK library: CLAPACK/OpenBLAS, Intel MKL, ATLAS, etc

## Build and Install Dependencies

### Linux Packages

With apt-get package manager:

```sh
sudo apt-get install wget python3 python3-dev python3-pip libblas-dev liblapack-dev
pip3 install pytest
```

### HPX
Instructions for building HPX is available in [HPX documentation](https://stellar-group.github.io/hpx/docs/html/hpx/manual/build_system/building_hpx/build_recipes.html#hpx.manual.build_system.building_hpx.build_recipes.unix_installation)

### Blaze

```sh
git clone --depth 1  https://bitbucket.org/blaze-lib/blaze.git
cd blaze
mkdir build && cd build
cmake -DBLAZE_SMP_THREADS=C++11 -DCMAKE_INSTALL_PREFIX=${path_to_install_directory} ..
make install
```

### pybind11

```sh
git clone https://github.com/pybind/pybind11.git pybind11-src
cd pybind11-src
mkdir build && cd build
cmake -Dpybind11_TEST=OFF -DCMAKE_INSTALL_PREFIX=${path_to_pybind11} ..
make install
```

## Build and Install Phylanx
### 1. Obtain the Phylanx source code

```sh
git clone https://github.com/STEllAR-GROUP/phylanx.git # To clone the entire repository
wget https://github.com/STEllAR-GROUP/phylanx/archive/master.zip # To download current master
```
### 2. Create a build directory

```sh
cd phylanx
mkdir build
cd build
```

### 3. Invoke CMake from your build directory

```sh
cmake -DCMAKE_BUILD_TYPE=${build_type}                            \
      -DCMAKE_INSTALL_PREFIX=${path_to_phylanx_install_directory} \
      -DHPX_DIR:PATH=${path_to_hpx}/lib/cmake/HPX                 \
      -Dblaze_DIR=${path_to_blaze-config.cmake}                   \
      -Dpybind11_DIR=${path_to_pybind11}/share/cmake/pybind11/    \
      ${path_to_phylanx_source} 
```

> #### Note:
> If running on Rostam first load the following modules:
>
> ```sh
> module load gcc/7.2.0 cmake/3.9.0
> ```
> 
> The path to Pybind11 is:
> 
> ```
> -Dpybind11_DIR=/opt/mn/pybind11/2.2.0/share/cmake/pybind11/ 
> ```

### 4. Build & Install Phylanx

```sh
make
make install
```

### 5. Run tests

```sh
make tests
```

# Windows

1. Install [Vcpkg](https://github.com/Microsoft/vcpkg)
2. Install the prerequisites via Vcpkg

e.g.
```
vcpkg install boost:x64-windows
vcpkg install hwloc:x64-windows
vcpkg install pybind11:x64-windows
vcpkg install blaze:x64-windows --head
vcpkg install clapack:x64-windows
```

> Note: If you want to use a different BLAS library instead of OpenBLAS please consult CMake documentation https://github.com/Kitware/CMake/blob/master/Modules/FindBLAS.cmake and elsewhere

3. Build HPX according to instructions from [HPX documentation](https://stellar-group.github.io/hpx/docs/html/hpx/manual/build_system/building_hpx/build_recipes.html#hpx.manual.build_system.building_hpx.build_recipes.windows_installation)
4. Build Phylanx
    * Set `CMAKE_TOOLCHAIN_FILE` to the location of the Vcpkg CMake script
        * e.g. If Vcpkg was set up in `C:/local/vcpkg` then the script file may be located in `C:/local/vcpkg/scripts/buildsystems/vcpkg.cmake`
    * Set `HPX_DIR` to the location of your HPX build
        * e.g. If you built HPX in `C:/local/hpx-debug` the path would be `C:/local/hpx-debug/lib/cmake/HPX`
    * Provide the same `CMAKE_BUILD_TYPE` you used for building HPX
