I assume that you have already generated coastline data from GMT. Otherwise, you have to [build GMT](https://github.com/chuck97/INMOST_ICE/wiki/Generation-of-contour-banks-relief) and [generate data](https://github.com/chuck97/INMOST_ICE/wiki/GMT-Resolution-selection).

We have different resolution data in ```/Coastline``` folder: ```arctic_crude.txt```, ```arctic_low.txt```, ```arctic_intermediate.txt```, ```arctic_high.txt```. Here we will use ```arctic_crude.txt``` because we don't need to generate mesh with the border is too detailed. **Most likely the written code will not work with a different resolution!**

Go to the root directory of project. And type 
```
cd Domain_generator/Merging
```
Then build code.
```
make 
```
It will produce an executable. Type 
```
./merging.exe
```
to run the code.
