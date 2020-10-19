For building parallel version of netCDF library using intel compilers, follow next steps
(h1 node of INM RAS cluster).

1) Make working directories
```
mkdir PnetCDF
cd PnetCDF
mkdir pnetcdf-intel-build
```

2) Download latest version of PnetCDF library (1.12.1) and unzip it
```
wget https://parallel-netcdf.github.io/Release/pnetcdf-1.12.1.tar.gz
tar zxf pnetcdf-1.12.1.tar.gz
cd pnetcdf-1.12.1
```

3) Export intel compilers and compiler flags
```
export CC=mpiicc
export CXX=mpiicpc
export F77=mpiifort
export F90=mpiifort
export CFLAGS='-gcc-name=gcc-4.8 -g -O2'
export CXXFLAGS='-gxx-name=g++-4.8 -g -O2'
export FFLAGS='-g -O2'
```

4) Configure current properties, and build static libraries
```
./configure --prefix=[absolute path for pnetcdf-intel-build directory]
make
make install
```