#### TileGroup class reference
___
*TileGroup is a class that from a tileset and an array-configuration creates a ready-to-use isometric group of ready-positioned tiles (for the map itself or its shadows for example).*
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
void setSpecificOpacity(const unsigned int index, const unsigned int opacity)
```
To set a particular tile opacity.
```C++
void setGlobalOpacity(const unsigned int tile, const unsigned int opacity)
```
To set the opacity of particular tile type.
```C++
void setGroupOpacity(const unsigned int opacity)
```
To set all the tile opacity.
```C++
void draw(sf::RenderTarget& target, sf::RenderStates states, const unsigned int layer) const
```
To draw a certain tile-group layer.
```C++
unsigned int getTileOpacity(const unsigned int index) const
```
To get the opacity of a particular tile at relative-index.
```C++
unsigned int getGroupOpacity() const
```
To get the global tilegroup opacity.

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
TileGroup is a class (using TileGroupData, Loader and Drawer) that from a tileset and an array-configuration creates a ready-to-use isometric group of ready-positioned tiles (for the map itself or its shadows for example). It offers methods such as setting a specific tile tileset-coordinates, updating the global position from the Map position, drawing a specific tile-layer, etc... The advantage of a such class is the possibility of handling the screen-map and its shadows as the same way (Because these two elements are in fact group of tiles).
##### Constructor and Destructor documentation
___
```C++
TileGroup(Matrix3d &config, MData &mapData)
```
The only constructor avalaible, to get a reference to the configuration and to the MData.
##### Member functions documentation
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
Method to update the global tile group position form the position informed by MData.
```C++
void updateTile(const unsigned int index)
```
To update the appearance of a specific tile.
```C++
void frameTile(const unsigned int index, const Vector2 coord)
```
To set a specific tile tileset-coordinate (frame).
```C++
void setSpecificOpacity(const unsigned int index, const unsigned int opacity)
```
To set a particular tile opacity.
```C++
void setGlobalOpacity(const unsigned int tile, const unsigned int opacity)
```
To set the opacity of particular tile type.
```C++
void setGroupOpacity(const unsigned int opacity)
```
To set all the tile opacity.
```C++
void draw(sf::RenderTarget& target, sf::RenderStates states, const unsigned int layer) const
```
To draw a certain tile-group layer.
```C++
unsigned int getTileOpacity(const unsigned int index) const
```
To get the opacity of a particular tile at relative-index.
```C++
unsigned int getGroupOpacity() const
```
To get the global tilegroup opacity.

##### Private attributes documentation
___
```C++
TileGroupData m_data
```
The tile-group data, that contains tile list.
```C++
TileGroupLoader m_loader
```
The tile-group loader, that configures the TileGroupData tile lists.
```C++
TileGroupDrawer m_drawer
```
The tile-group drawer, that can draws a specific tile-layer on demand.