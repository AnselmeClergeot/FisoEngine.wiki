**For many reasons, it may be necessary to handle the opacity of a particular tile, or of the entire map. So we gonna learn how to do this!**

### 1) Setting all the tile same opacity

To set the map tiles same opacity, you have to call:
```C++
map.setMapOpacity(200)//The opacity parameter must be either than -1 and lower than 256.
```
And that's all.

### 2) Setting a particular tile-type opacity

To set for example an half opacity for all the tile-type of 1, you have to call:
```C++
map.setOpacityOfType(1, 128)//The opacity parameter must be either than -1 and lower than 256.
```

### 3) Setting a particular tile opacity
You want to set the opacity of the tile at (20, 40, 0) for example. It is very simple, here is how to do it:
```C++
map.setTileOpacity(20, 40, 0, 128)//The opacity parameter must be either than -1 and lower than 256.
```
Note: if the shading system of your map is on, the map tiles opacity will influenced the caused shadow opacity too.

### 4) Usefull accessors

We have just seen that you can easily set tiles opacity : but you will want to know how to get the opacity of a particular type, etc.

Getting the raw opacity of a particular type:
```C++
Map::getTileOpacity(const unsigned int x, const unsigned int y, const unsigned int z);
//or
Map::getTileOpacity(const Vector3 coord);
```
This will return the raw opacity of the tile at a specific world coordinates.

Getting the map opacity:
```C++
Map::getMapOpacity() const;
```
This will return the map opacity.

Note: if the shadows system is on, the shadows of your map will be modified automatically by the opacity of the tiles.

Get the opacity of a tile type:
```C++
Map::getOpacityOfType(tileNumber);
```

**Well down, you know how to handle the tiles opacity!**