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
The source data from GMT is a set of closed and open parts of the area contour. This program connects parts of the same contour and write their rotated coordinates to file. Because of a feature at the pole, we rotate our coordinates to Euler angles (-30, -90, 0) so that the new pole falls on the geographical equator. You can specify Euler angles in file ```coords_rotation.h```. Executable will produce text files ``` arctic_crude_domain_external_parts.txt``` and ```arctic_crude_domain_islands.txt``` in folder ``` [INMOST_ICE_ROOT]/Domain/data ```. Also, executable produces pictures of gained coasts (_external_parts.png_ and _islands.png_) in folder ```[INMOST_ICE_ROOT]/Domain/pictures```. C++ program makes system call of Python scripts to draw pictures. 

![external parts](https://github.com/chuck97/INMOST_ICE/blob/master/Images/external_parts.png)
![islands](https://github.com/chuck97/INMOST_ICE/blob/master/Images/islands.png)

At first picture you can see the contours of the coast. At the second -- the contours of islands.
There are few problems. Firstly, at the first picture the coast of the Russian border is still divided into several parts. Secondly, the contour of Great Britain and Wrangel Island is somehow not closed to the islands. I will fix this bug in the near future, but now we have to do it manually.

Open the file ```[INMOST_ICE_ROOT]/Domain/data/arctic_crude_domain_external_parts.txt```. According to first picture, we have to connect parts 2+4+3 to close Russian coast, close part 4 and 0+1 to make Great Britain and Wrangel Island (after merging you have to put them to file ```[INMOST_ICE_ROOT]/Domain/data/arctic_crude_islands.txt```). **Note, that if the contour is closed -- first and the last point of it should be the same, and when skirting the polygon the ocean should remain on the right side.** 

After you fix files, go to ```[INMOST_ICE_ROOT]/Domain_generator/Merging``` directory and run
 ```
 python plot_external_parts.py
 python plot_islands.py 
 ```
You will obtain ```[INMOST_ICE_ROOT]/Domain/pictures/external_parts.png ``` and ```[INMOST_ICE_ROOT]/Domain/pictures/islands.png```.
![](https://github.com/chuck97/INMOST_ICE/blob/master/Images/external_2.png)
![](https://github.com/chuck97/INMOST_ICE/blob/master/Images/islands_1.png)

You may run ```make clean``` in ```[INMOST_ICE_ROOT]/Domain_generator/Merging``` directory to remove all objectives and executables.


Now we will make closure of external domain. Go to ```[INMOST_ICE_ROOT]/Domain_generator/Closure``` and run
```
 make
 ./closure.exe
```
This code will produce new file ```[INMOST_ICE_ROOT]/Domain/data/arctic_crude_external.txt``` with closed contours of west and east arctic coasts. It simply connects the coasts along latitude 45 with a small margin.

Go to ```[INMOST_ICE_ROOT]/Domain_generator``` and type ```python plot_external.py``` to see the  result in ```[INMOST_ICE_ROOT]/Domain/pictures/external.png ```

![](https://github.com/chuck97/INMOST_ICE/blob/master/Images/external.png)

We will use files ```[INMOST_ICE_ROOT]/Domain/data/arctic_crude_external.txt``` and ```[INMOST_ICE_ROOT]/Domain/data/arctic_crude_islands.txt``` to make triangulation.

