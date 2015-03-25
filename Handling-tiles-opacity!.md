**For many reasons, it may be necessary to handle the opacity of a particular tile, or of the entire map. So we gonna learn how to do this!**

### 1) Setting all the tile same opacity

To set the map tiles same opacity, you have to call:
```C++
map.setGroupOpacity(200)//The opacity parameter must be either than -1 and lower than 256.
```
And that's all.

### 2) Setting a particular tile-type opacity

To set for example an half opacity for all the tile-type of 1, you have to call:
```C++
map.setGlobalOpacity(1, 128)//The opacity parameter must be either than -1 and lower than 256.
```

### 3) Setting a particular tile opacity
You want to set the opacity of the tile at (20, 40, 0) for example. It is very simple, here is how to do it:
```C++
map.setSpecificOpacity(20, 40, 0, 128)//The opacity parameter must be either than -1 and lower than 256.
```
Note: if the shading system of your map is on, the map tiles opacity will influenced the caused shadow opacity too.

**Well down, you know how to handle the tiles opacity!**