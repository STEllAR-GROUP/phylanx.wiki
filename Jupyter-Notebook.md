Phylanx code can be run inside [Jupyter Notebooks](http://jupyter.org/). To do so a user must [install Phylanx](https://github.com/STEllAR-GROUP/phylanx/wiki/Installation) and its dependencies as well as [install Jupyter](http://jupyter.org/install). A few caveats to note: 

* Currently, it is necessary to compile HPX and Phylanx with the system malloc instead of tcmalloc.
* The output of `std::cout` needs to be redirected so that it appears in the notebook instead of on the console. 
* A prototype "magic" has been developed to convert all code in a single cell to Python.