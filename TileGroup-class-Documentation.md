#### TileGroup class reference
___
*TileGroup is a class that load a tileset, create a tile list from the world size and offers many methods such as set global position, drawing a specific layer, etc... (Loading, drawing and stocking stuff is not handled by TileGroup itself but respectively by TileGroupLoader, TileGroupData and TileGroupDrawer).*
##### Public member functions
___
```C++
MData()
```
The default constructor.
```C++
void setSize(const Vector2 size)
```
Method to set map dimensions.
```C++
void setPosition(const Vector2 position)
```
Method to set map position.
```C++
void move(const Vector2 rate)
```
Method to move map position.
```C++
void setTileSize(const Vector2 size)
```
Method to set map tile size.
```C++
void setTileBaseHeight(const unsigned int h)
```
Method to set the map tiles base height.
```C++
Matrix3d &getTempConf()
```
Method to get a reference to the temporary Matrix3d.
```C++
Matrix3d &getPermConf()
```
Method to get a reference to the permanent Matrix3d.
```C++
Vector2 getSize()
```
Method to get map dimensions.
```C++
Vector2 getPosition() const
```
Method to get map positon.
```C++
Vector2 getTileSize() const
```
Method to get tile size.
```C++
unsigned int getTileBaseHeight() const
```
Method to get tile base height.
##### Private attributes
___
```C++
Matrix3d m_tempConf
```
Temporary Matrix3d.
```C++
Matrix3d m_permConf
```
Permanent Matrix3dL
```C++
Vector2 m_size
```
Map dimensions in tiles.
```C++
Vector2 m_position
```
Map position in pixels.
```C++
Vector2 m_tileSize
```
Tile dimensions.
```C++
unsigned int m_tileBaseHeight
```
Tile base height.
##### Detailed description
___
The MData class is the container of all map essential data. It is used by many engine classes that needs these data. MData is loaded by MDataLoader and some setters are used by the interface class Map.
##### Constructor and Destructor documentation
___
```C++
MData::MData()
```
The default constructor.
##### Member functions documentation
___
```C++
void setSize(const Vector2 size)
```
Method to set map dimensions (Width is the same as height so we are using a Vector2d).
```C++
void setPosition(const Vector2 position)
```
Method to set map position in pixels.
```C++
void move(const Vector2 rate)
```
Method to move map position, in pixels rate.
```C++
void setTileSize(const Vector2 size)
```
Method to set tile dimensions in pixels.
```C++
void setTileBaseHeight(const unsigned int h)
```
Method to set the tile base height in pixels.
```C++
Matrix3d &getTempConf()
```
Method to get a reference to the temporary Matrix3d. (Go to private members doc for more explanations)
```C++
Matrix3d &getPermConf()
```
Method to get a reference to the permanent Matrix3d. (Go to private members doc for more explanations)
```C++
Vector2 getSize()
```
Method to get map dimensions in tiles.
```C++
Vector2 getPosition() const
```
Method to get map positon in pixels.
```C++
Vector2 getTileSize() const
```
Method to get tile dimensions in pixels.
```C++
unsigned int getTileBaseHeight() const
```
Method to get tile base height in pixels.
##### Private attributes documentation
___
```C++
Matrix3d m_tempConf
```
This Matrix3d called "temporary" is used for drawing.
```C++
Matrix3d m_permConf
```
This Matrix3d called "permanent" contains the configuration that has to be saved in the configuration files and reload at next program execution.
```C++
Vector2 m_size
```
Map dimensions in tiles.
```C++
Vector2 m_position
```
Map position in pixels.
```C++
Vector2 m_tileSize
```
Tile dimensions in pixels.
```C++
unsigned int m_tileBaseHeight
```
Tile base height in pixels.