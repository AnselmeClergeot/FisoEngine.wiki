#### TileGroupData class reference
___
*TileGroupData is the class that contains all the TileGroup data such as tile list, configuration, etc...*
##### Public member functions
___
```C++
TileGroupData(Matrix3d &config, MData &mapData)
```
The only constructor avalaible.
```C++
sf::Texture &getTileset()
```
To get a reference to the tileset texture (for loader).
```C++
std::vector<sf::Sprite> &getTiles()
```
To get a reference to the list of tiles for (loader).
```C++
Matrix3d &getConfig()
```
To get a reference to the tilegroup configuration.
```C++
unsigned int getSize() const
```
To get the tilegroup tile number.
```C++
sf::Sprite &spriteAt(const unsigned int index)
```
To get a reference to a certain tile.
```C++
void updatePosition()
```
To update the global tilegroup position.
```C++
void setTilePosition(const Vector3 coord)
```
To cet a certain tile position.
```C++
void updateTile(const unsigned int index)
```
To update a certain tile appearance.
```C++
void frameTile(const unsigned int index, const Vector2 coord)
```
To set a certain tile tileset-coordinates.

##### Private attributes
___
```C++
sf::Texture m_tileset
```
The tileset texture.
```C++
std::vector<sf::Sprite> m_tiles
```
The list of tiles.
```C++
Matrix3d &m_config
```
A reference to the tilegroup configuration matrix.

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
void draw(sf::RenderTarget& target, sf::RenderStates states, const unsigned int layer) const
```
To draw a certain tile-group layer.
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