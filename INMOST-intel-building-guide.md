It is nice wiki-github compiling documentation [available](https://github.com/INMOST-DEV/INMOST/wiki). We will use Linux version with MPI-intel Fortran, C and C++ compiler with PETSc and ParMetis support. 

Firstly, make sure that you have compiler and cmake installed
```
ifort --version
icc --version
icpc --version
mpiicc --version
mpiicpc --version
mpiifort --version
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
git clone https://boogie.inm.ras.ru/terekhov/INMOST.git INMOST-0.1
``` 
To download and unzip PETSc (you may use direct link as well)
```
wget http://ftp.mcs.anl.gov/pub/petsc/release-snapshots/petsc-lite-3.5.2.tar.gz
tar zxf petsc-lite-3.5.2.tar.gz
```
After that configure and build PETSc source code with additional ParMetis support using intel compilers
```
cd petsc-3.5.2
export PETSC_DIR="`pwd`"
export PETSC_ARCH=linux-intel-debug
./configure --with-cc=mpiicc --with-cxx=mpiicpc --with-fc=mpiifort --download-f2cblaslapack --download-metis --download-parmetis --with-mpi=1  --with-shared-libraries=0 --with-debugging=0 --with-x=0 --with-x11=0
make all
``` 
after that go to ```[INMOST_ROOT]```, make build directory and build INMOST with MPI, ParMetis and PETSc support
```
cd ..
mkdir -p INMOST-intel-build
cd INMOST-intel-build
cmake -DUSE_MPI=ON -DUSE_AUTODIFF=ON -DCMAKE_C_COMPILER=icc -DCMAKE_CXX_COMPILER=icpc -DMPI_C_COMPILER=mpiicc -DMPI_CXX_COMPILER=mpiicpc -DUSE_SOLVER_PETSC=ON -DUSE_PARTITIONER_PARMETIS=ON -DPARMETIS_DIR="$PETSC_DIR/$PETSC_ARCH" -DCMAKE_CXX_FLAGS="${CMAKE_CXX_FLAGS} -gxx-name=g++-4.8" -DCMAKE_C_FLAGS="${CMAKE_C_FLAGS} -gcc-name=gcc-4.8" ../INMOST-0.1
make all
```
If you are working on h1, you have to add ```-DCMAKE_CXX_FLAGS="${CMAKE_CXX_FLAGS} -gxx-name=g++-4.8" -DCMAKE_C_FLAGS="${CMAKE_C_FLAGS} -gcc-name=gcc-4.8``` options to use old version of gcc to resolve conflicts, because on h1 there is 2017 default version of gcc and 2015 version of icc.