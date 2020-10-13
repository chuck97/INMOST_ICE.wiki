It is nice wiki-github compiling documentation [available](https://github.com/INMOST-DEV/INMOST/wiki). We will use Linux version with MPI-gnu Fortran, C and C++ compiler with PETSc and ParMetis support. 

I assume that you are working on h1 node of INM RAS cluster (might be some problems on h2).

Firstly, make sure that you have compiler and cmake installed
```
gfortran --version
gcc --version
g++ --version
mpicc --version
mpicxx --version
cmake --version
```
if everything is ok, you will obtain something like that
![](https://github.com/chuck97/INMOST_ICE/blob/master/Images/gnu-build.png)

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
After that configure and build PETSc source code with additional ParMetis support using gnu compilers (default compilers)

```
cd petsc-3.5.2
export PETSC_DIR="`pwd`"
export PETSC_ARCH=linux-gnu-debug
./configure --download-f2cblaslapack --download-metis --download-parmetis --with-mpi=1  --with-shared-libraries=0 --with-debugging=0 --with-x=0 --with-x11=0
make all
``` 

after that go to ```[INMOST_ROOT]```, make build directory and build INMOST with MPI, ParMetis and PETSc support
```
cd ..
mkdir -p INMOST-gnu-build
cd INMOST-gnu-build
cmake -DUSE_MPI=ON -DUSE_AUTODIFF=ON -DUSE_SOLVER_PETSC=ON -DUSE_PARTITIONER_PARMETIS=ON -DPARMETIS_DIR="$PETSC_DIR/$PETSC_ARCH" ../INMOST-0.1
make all
```
