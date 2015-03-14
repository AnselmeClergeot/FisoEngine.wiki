#### Map class reference
___
*Map is the class that the user instanciates to handle all Map events.*
```C++
#include <Map.h>
```
##### Public member functions
___
```C++
Map()
```
The default constructor.
```C++
void init()
```
Function to start calculating the Map.
```C++
void save()
```
Function to save the map configuration into the configuration files.
```C++
void addLayerFile(const std::string path)
```
Function to add a layer to the map from its configuration file.
```C++
void setTexture(const std::string path)
```
Function to set the map tilesheet.
```C++
void setTileSize(const Vector2 size)
```
Function to set global tile dimensions in pixel.
```C++
void setTileSize(const unsigned int w, const unsigned int h)
```
Function to set global tile dimensions in pixel.
```C++
void setTileBaseHeight(const unsigned int h)
```
Function to set the height of the base of the game tiles
```C++
void setTileAt(const Vector3 coord, const unsigned int tile, bool modifConf, bool modifDraw)
```
Function to set the tile at a specific map 3D coordinates.
```C++
void setTileAt(const unsigned int x, const unsigned int y, const unsigned int z, const unsigned int tile,bool modifConf, bool modifDraw)
```
Function to set the tile at a specific map 3D coordinates.
```C++
void setPosition(const Vector2 pos)
```
Function to set map position.
```C++
void setPosition(const unsigned int x, const unsigned int y)
```
Function to set map position.
```C++
void move(const Vector2 rate)
```
Function to move the map.
```C++
void move(const unsigned int rx, const unsigned int ry)
```
Function to move the map.