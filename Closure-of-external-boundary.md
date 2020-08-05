If you haven't make merging, please do [it](https://github.com/chuck97/INMOST_ICE/wiki/Raw-GMT-contours-merging).

Now we will make closure of external domain. Go to ```[INMOST_ICE_ROOT]/Domain_generator/Closure``` and run
```
 make
 ./closure.exe
```

This code will produce new file ```[INMOST_ICE_ROOT]/Domain/data/arctic_crude_external.txt``` with closed contours of west and east arctic coasts. It simply connects the coasts along latitude 45 with a small margin. Also new picture _[INMOST_ICE_ROOT]/Domain/pictures/external.png_ is available now.

![](https://github.com/chuck97/INMOST_ICE/blob/master/Images/external.png)

As always you may run ```make clean``` to get rid of objectives and executables.

We will use files ```[INMOST_ICE_ROOT]/Domain/data/arctic_crude_external.txt``` and ```[INMOST_ICE_ROOT]/Domain/data/arctic_crude_islands.txt``` for coarsening.