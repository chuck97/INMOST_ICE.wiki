If you have not installed **GMT** command line interface [follow instructions](https://github.com/chuck97/INMOST_ICE/wiki/Generation-of-contour-banks-relief).

**GMT** uses _.nc_ (netcdf) files contains worldmap coastines, political boundaries and river maps. These files have different resolutions and as a result the size. There are 4 different types of resolution: crude, low, intermediate and high.

Run:
```
gmt coast -R-180/180/45/90 -Js0/90/71/1:60000000 -Bafg -Dc -W0.25p -Gchocolate -A3000/0/1 -pdf arctic_crude
```

_coast_ stands for access to shoreline database, _-R/lon1/lon2/lat1/lat2_ syntax stands for domain longitude/latitude interval, _-Js/..._ stands for conical projection, _-B_ specifies basemap, _-Dc_ stands for resolution quality (c = crude), _-W_ sets lines width, _-G[color]_ - fill all ground domains with chocolate. _-A3000/0/1_ means that we don't need rivers (we plot only coasline - it is 1 hierarchical level) and we don't plot islands that are less than 3000 km^2 in area. _-pdf_ means that result output file (arctic_crude) has _.pdf_ extension. See [documentation](http://gmt.soest.hawaii.edu/doc/5.3.2/index.html) for more details.

This script will produce the file _arctic_crude.pdf_:
![](https://github.com/chuck97/INMOST_ICE/blob/master/Images/arctic_crude.jpg?raw=true)

Here we will consider all possible resolutions. 
```
gmt coast -R-180/180/45/90 -Js0/90/71/1:60000000 -Bafg -Dl -W0.25p -Gchocolate -A3000/0/1 -pdf arctic_low
```
![](https://github.com/chuck97/INMOST_ICE/blob/master/Images/arctic_low.jpg?raw=true)

```
gmt coast -R-180/180/45/90 -Js0/90/71/1:60000000 -Bafg -Di -W0.25p -Gchocolate -A3000/0/1 -pdf arctic_intermediate
```
![](https://github.com/chuck97/INMOST_ICE/blob/master/Images/arctic_intermediate.jpg?raw=true)

```
gmt coast -R-180/180/45/90 -Js0/90/71/1:60000000 -Bafg -Di -W0.25p -Gchocolate -A3000/0/1 -pdf arctic_high
```
![](https://github.com/chuck97/INMOST_ICE/blob/master/Images/arctic_high.jpg?raw=true)

You can choose the appropriate resolution, but note - better resolution means harder grid generation.

To obtain coastline information in file **arctic_[res].txt** just run
```
gmt pscoast -R-180/180/45/90 -A3000/0/1 -Dc -W -M > arctic_crude.txt
```
You can change the parameter _-D[res_param]_ to gain other resolution.

You can take **arctic_[res].txt** files from folder [Coastline](https://github.com/chuck97/INMOST_ICE/tree/master/Coastline), but I advise you to generate them yourself to avoid errors.
