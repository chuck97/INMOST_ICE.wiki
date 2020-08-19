The next step is making the mesh thicken in an area with a potentially high concentration of ice. For that purpose we will use [SEA ICE CONCENTRATION: NOAA/NSIDC CLIMATE DATA RECORD ](https://climatedataguide.ucar.edu/climate-data/sea-ice-concentration-noaansidc-climate-data-record).

The data is represented as a uniform grid (448 x 304 with 25km step size) in a stereographic projection on a plane passing through 70 latitude.

![](https://github.com/chuck97/INMOST_ICE/blob/master/Images/ssmi_gridmap_arctic.gif)

For more detailed information [visit](https://nsidc.org/data/polar-stereo/ps_grids.html). To perform (longitude, latitude) to stereographic (x, y) coordinates transformation we will use [Mapx: Map Transformations Library](https://nsidc.org/support/42415620-Mapx-Map-Transformations-Library).

The main idea - set the small size of the triangle in areas with high ice concentration and set the large size in areas with low concentration. We set minimal triangle (**min_tr_size**) size as 0.07 in model units that is approximately equal to 11 km on globe. The maximal size (**max_tr_size**) is 5 times larger. If the given ice concentration is 1.0 - local triangle size is **min_tr_size**, if ice concentration is less than 0.15 (**min_conc**) - local triangle size is **max_tr_size**. Intermediate concentrations correspond to the size of the triangle, which depends linearly on the maximum and minimum values. Thus the triangle size function from ice concentration looks like 

tr_size = (min_tr_size - max_tr_size)/(1.0 - min_conc) * (concentration - min_conc) + max_tr_size

To determine concentration for given (lat, lon) point we perform transformation: geographical (lat, lon) -> stereographic (x,y) using mapx library and then make [bilinear interpolation](https://en.wikipedia.org/wiki/Bilinear_interpolation#:~:text=In%20mathematics%2C%20bilinear%20interpolation%20is,again%20in%20the%20other%20direction.) using the values in vertices of the square, in which was placed the point. If point is outside observation rectangle, concentration is set to 0 (there is no ice outside observation rectangle). If the observation grid point is on land, we set the ice concentration at this point equals to 1.

We use maximal concentration values from 2010 to 2019.

Go to ```[INMOST_ICE]/Triangulation/Triangulation_thickening``` and run

```
./mapx-0.10 make
make 
./triangulation.exe
```
It will assemble mapx libray and perform triangulation. The output is ```./ triangulation_thickening.ps``` picture with obtained triangulation

![](https://github.com/chuck97/INMOST_ICE/blob/master/Images/triangulation_thickening.jpg)

and verticies, triangles and boundary edges data in ```./triangulation_output ```.

File  ```./triangulation_output/vrt.txt ``` contains number of verts and all coordinates.

File  ```./triangulation_output/tri.txt ``` contains number of triangles and connectivity list (_example_: i-th row (k l m) means than i-th triangle connects k-th, l-th and m-th node from file ```./triangulation_output/vrt.txt ```. **Enumeration starts from 1!**). 

File  ```./triangulation_output/bnd.txt ``` contains number of boundary edges and connectivity list.

General characteristics of the constructed grid:
1. The minimum size of the triangle is 0.07 in model units, which is approximately 11 km. The maximum size of a triangle is 5 times larger;
2. The grid is based on satellite measurements of ice concentration over the past 10 years;
3. There are 329670 vertices, 642387 triangles and 17049 boundary edges.




