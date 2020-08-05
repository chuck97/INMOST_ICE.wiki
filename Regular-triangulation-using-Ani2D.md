I assume that you have already done [coarsening procedure](https://github.com/chuck97/INMOST_ICE/wiki/Coarsening).

If you have done all previous steps correctly there will be no problems with grid generation using Ani-2D.

First of all you have to [build Ani2D libraries](https://github.com/chuck97/INMOST_ICE/wiki/Ani2D-building-guide).

**Note: if you use other version of Ani2D not from this repository, most likely triangulation code will not work properly!**

After building libraries go to ```[INMOST_ICE_ROOT]/Triangulation/Triangulation_no_islands``` and run the code
```
make 
./triangulation.exe
```
You may clean objects and executable ```make clean```. In current folder ```no_islands.ps``` will be made
![no islands](https://github.com/chuck97/INMOST_ICE/blob/master/Images/no_islands.png)

If you succeded to make regular triangulation for external boundary you can make triangulation with all islands.
Go to ```[INMOST_ICE_ROOT]/Triangulation/Triangulation_with_islands``` and run

```
make 
./triangulation.exe
```

It will produce ```full.ps``` in current folder

![full](https://github.com/chuck97/INMOST_ICE/blob/master/Images/full.png)

Actually, there is no need to make regular triangulation with small triangles in the entire domain. The ice will never reach the Northern and Southern borders of the domain. Moreover, too large number of computational cells will overload calculations. Therefore, we will make thickening triangulation using Ani-2D the next step.
