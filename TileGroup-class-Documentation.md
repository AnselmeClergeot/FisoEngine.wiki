#### TileGroup class reference
___
*TileGroup is a class that from a tileset and a matrix configuration creates a ready-to-use isometric group of ready-positioned tiles (for the map itself or its shadows for example).*
##### Public member functions
___
```C++
TileGroup(Matrix3d &config, MData &mapData)
```
The only constructor avalaible.
```C++
void setTilesetPath(const std::string path)
```
To set the TileGroup tileset image path.
```C++
void initialize()
```
To start creating/configurating the tile group.
```C++
void updatePosition()
```
Method to update the global tile group position.
```C++
void updateTile(const unsigned int index)
```
To update the appearance of a specific tile.
```C++
void frameTile(const unsigned int index, const Vector2 coord)
```
To set a specific tile tileset-coordinate.
```C++
void draw(sf::RenderTarget& target, sf::RenderStates states, const unsigned int layer) const
```
To draw a certain tile-group layer.

##### Private attributes
___
```C++
TileGroupData m_data
```
The tile-group data.
```C++
TileGroupLoader m_loader
```
The tile-group loader
```C++
TileGroupDrawer m_drawer
```
The tile-group drawer.

##### Detailed description
___
TileGroup is a class (using TileGroupData, Loader and Drawer) that from a tileset and a matrix configuration creates a ready-to-use isometric group of ready-positioned tiles (for the map itself or its shadows for example). It offers methods such as setting a specific tile tileset-coordinates, updating the global position from the Map position, drawing a specific tile-layer... The advantage of a such class is the possibility of handling the map drawing and its shadows as the same way (Because these two elements are "roughly" group of tiles).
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