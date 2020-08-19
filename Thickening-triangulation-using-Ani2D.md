The next step is making the mesh thicken in an area with a potentially high concentration of ice. For that purpose we will use [SEA ICE CONCENTRATION: NOAA/NSIDC CLIMATE DATA RECORD ](https://climatedataguide.ucar.edu/climate-data/sea-ice-concentration-noaansidc-climate-data-record).

The data is represented as a uniform grid (448 x 304 with 25km step size) in a stereographic projection on a plane passing through 70 latitude.

![](https://github.com/chuck97/INMOST_ICE/blob/master/Images/ssmi_gridmap_arctic.gif)

For more detailed information [visit](https://nsidc.org/data/polar-stereo/ps_grids.html). To perform (longitude, latitude) to stereographic (x, y) coordinates transformation we will use [Mapx: Map Transformations Library](https://nsidc.org/support/42415620-Mapx-Map-Transformations-Library).

The main idea - set the small size of the triangle in areas with high ice concentration and set the large size in areas with low concentration. We set minimal triangle (**min_tr_size**) size as 0.07 in model units that is approximately equal to 11 km on globe. The maximal size (**max_tr_size**) is 5 times larger. If the given ice concentration is 1.0 - local triangle size is **min_tr_size**, if ice concentration is less than 0.15 (**min_conc**) - local triangle size is **max_tr_size**. Intermediate concentrations correspond to the size of the triangle, which depends linearly on the maximum and minimum values. Thus

tr_size = (min_tr_size - max_tr_size)/(1.0 - min_conc) * (concentration - min_conc) + max_tr_size

