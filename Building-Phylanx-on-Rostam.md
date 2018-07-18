> Note: This article only covers the compiling and running Phylanx on Rostam. To know more about Rostam's hardware, available libraries or Slurm workload manager please refer to HPX [wiki](https://github.com/STEllAR-GROUP/hpx/wiki/Running-HPX-on-Rostam)

## Libraries:
To build Phylanx you need following libraries which all are available on Rostam. Rostam uses module system to configure the environment for libraries. The modules on Rostam are written in way that loading the module is enough for cmake to find the library. By using the module you don't need to set cmake flag for the libraries.

### HPX:
There is a set of  pre-compiled HPX available on Rostam. These builds are updated weekly. Following cmake flags are used to compile HPX. If you need additional flags please bring it up and wait for it happen or compile your own hpx using [This](https://github.com/STEllAR-GROUP/hpx/wiki/Running-HPX-on-Rostam)
```sh
-DHPX_WITH_THREAD_IDLE_RATES=ON
-DHPX_WITH_THREAD_LOCAL_STORAGE=ON
-DHPX_WITH_PARCELPORT_MPI=ON
-DHPX_WITH_PAPI=On
```
Following builds are available:

Version | Compiler | Mode| Boost | Module | Path
--- | --- | --- | --- | --- | ---
master | gcc 8.1.0 | debug | 1.67.0 |`hpx/master-gcc-debug` |`/opt/hpx/master-gcc-debug/`
master | gcc 8.1.0 | release | 1.67.0 |`hpx/master-gcc-release` |`/opt/hpx/master-gcc-release/`
master | clang 6.0.0 | debug | 1.67.0 |`hpx/master-clang-debug` |`/opt/hpx/master-clang-debug/`
master | clang 6.0.0  | release | 1.67.0 |`hpx/master-clang-release` |`/opt/hpx/master-clang-release/`

> Note: HPX modules will load all dependency modules

#### Exmaple:
```sh
$ module load hpx/master-gcc-release
$ module list 
Currently Loaded Modulefiles:
  1) binutils/2.30                   5) papi/5.6.0
  2) gcc/8.1.0                       6) gperftools/2.7
  3) boost/1.67.0-gcc8.1.0-release   7) hpx/master-gcc-release
  4) mpi/mpich-3.2-x86_64


$ hello_world --hpx:version
...
Versions:
  HPX: V1.2.0-trunk (AGAS: V3.0), Git: 43dbd3843b
  Boost: V1.67.0
  Hwloc: V1.11.0
  MPI: MPICH V3.2, MPI V3.1

Build:
  Type: release
  Date: Jul 18 2018 11:53:21
  Platform: linux
  Compiler: GNU C++ version 8.1.0
  Standard Library: GNU libstdc++ version 20180502
  Allocator: tcmalloc
```

### Python 3
Python 3.4 is installed on Rostam. Nothing to do here

### Cmake:

```sh
module load cmake/3.10.2
```
### pybind11

Following libraries are available:
 
Version | Module | Path
--- | --- | ---
 2.2.0 | `pybind11/2.2.0` |`/opt/mn/pybind11/2.2.0`
 2.2.2 | `pybind11/2.2.2` |`/opt/mn/pybind11/2.2.2`
 2.2.3 | `pybind11/2.2.3` |`/opt/mn/pybind11/2.2.3`
 master | `pybind11/master` |`/opt/mn/pybind11/master`

>Note: master's compiled every month.

### Blaze:
Following libraries are available:
 
Version | Module | Path
--- | --- | ---
 3.3 | `blaze/3.3` |`/opt/mn/blaze/3.3`
 master | `blaze/master` |`/opt/mn/blaze/master`

>Note: blase is configured with `-DBLAZE_SMP_THREADS=C++11` flag.

>Note: master's compiled every month.

### HighFive:
Following libraries are available:
 
Version | Module | Path
--- | --- | ---
 1.5 | `highfive/1.5` |`/opt/mn/highfive/1.5`
 master | `highfive/master` |`/opt/mn/highfive/master`

>Note: master's compiled every month.

### BLAS and LAPACK: CLAPACK/OpenBLAS

These libraries are installed, nothing to do.
```
lapack-3.4.2
lapack64-3.4.2
blas-3.4.2
cuda-cublas-8-0
cuda-cublas-9-1
cuda-cublas-9-2
openblas-0.3.0
```


## Other libraries:

### tcmalloc
* `2.6.1` - default
* `gperftools/2.7`
>**Note:**
> There is a problem with system provided tcmalloc which causes `Attempt to free invalid pointer` error in gcc 7 and 8, to be safe load newer version.

### debugger
* gdb:
  * `7.6.1` - default
  * `gdb/8.1`
* lldb: since version 6.0.0 llvm/clang is compiled with lldb, you can use lldb by loading clang module
  * `3.4.2`  - default
  * `clang/6.0.0`

## Example: 

```sh
git clone https://github.com/STEllAR-GROUP/phylanx.git
cd phylanx
mkdir build && cd build
module load hpx/master-gcc-debug cmake/3.10.2 blaze/master pybind11/master
cmake ..
make -j 12
make -j 12 tests