## Download QuickPIC

You can either use [git](https://git-scm.com/) to clone the QuickPIC repository or directly download the source code from the [QuickPIC page on Github](https://github.com/UCLA-Plasma-Simulation-Group/QuickPIC-OpenSource).

## Required Softwares

Before installing QuickPIC, you need to install the following softwares where you want to run QuickPIC:

* C and Fortran compilers

[GCC](https://gcc.gnu.org/) and [Gfortran](https://gcc.gnu.org/wiki/GFortran) are suggested if you want to run QuickPIC on your local computer. 

* The MPI library

The [openMPI](https://www.open-mpi.org/) is suggested if you want to run QuickPIC on your local computer.

* The HDF5 library

You can find the HDF5 library [here](https://support.hdfgroup.org/HDF5/). You have to enable the parallel option and fortran option when you install HDF5.

* JSON-Fortran library

[JSON-Fortran](https://github.com/jacobwilliams/json-fortran) is an open source code on Github.

## Compile QuickPIC

You can compile QuickPIC from the source using "make". The file "make.GF_OPENMPI" contains environmental variables for GNU compiler with openMPI. You also need to set the path for HDF5 and JSON-Fortran libraries in "make.GF_OPENMPI". To compile QuickPIC, execute:
```
make
```
The executable file name is `qpic.e`.