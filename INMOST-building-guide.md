It is nice wiki-github compiling documentation [available](https://github.com/INMOST-DEV/INMOST/wiki). We will use Linux version with MPI-intel C and C++ compiler with PETSc and ParMetis support. 

Firstly, make sure that you have compiler and cmake installed
```
icc --version
icpc --version
mpiicc --version
mpiicpc --version
cmake --version
```
if everything is ok, you will obtain something like that
![](https://github.com/chuck97/INMOST_ICE/blob/master/Images/comp_cmake.png)

Then go to ```[INMOST_ICE_ROOT]/INMOST_ROOT``` directory and type 
```
export INMOST_ROOT="`pwd`"
```

Now lets clone INMOST repository
```
git clone https://github.com/INMOST-DEV/INMOST.git INMOST-0.1
``` 
To download and unzip PETSc (you may use direct link as well)
```
wget http://ftp.mcs.anl.gov/pub/petsc/release-snapshots/petsc-lite-3.5.2.tar.gz
tar zxf petsc-lite-3.5.2.tar.gz
```

