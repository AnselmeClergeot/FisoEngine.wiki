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
```C++
void setSpecificOpacity(const unsigned int index, const unsigned int opacity)
```
To set a specific tile opacity.
```C++
void setGlobalOpacity(const unsigned int tile, const unsigned int opacity)
```
To set a tile-type opacity.
```C++
void setGroupOpacity(const unsigned int opacity)
```
To set tilegroup opacity.
```C++
void applyGroupOpacity()
```
To apply the tilegroup opacity to its tiles.
```C++
unsigned int getTileOpacity(const unsigned int index) const
```
To get the opacity of a particular tile at relative-index.
```C++
unsigned int getGroupOpacity() const
```
To get the tilegroup opacity.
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
```C++
MData &m_mapData
```
A reference to the MData.
```C++
unsigned int m_opacity
```
The tilegroup opacity.

##### Detailed description
___
TileGroupData is the class that contains all the TileGroup data such as tile list, configuration, etc... This class is loaded by TileGroupLoader.
##### Constructor and Destructor documentation
___
```C++
TileGroupData(Matrix3d &config, MData &mapData)
```
The only constructor avalaible, to get a reference to the tilegroup configuration and to the MData.
##### Member functions documentation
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
To update the global tilegroup position, from the position informed by MData.
```C++
void setTilePosition(const Vector3 coord)
```
To cet a certain tile position (relative to position informed by MData).
```C++
void updateTile(const unsigned int index)
```
To update a certain tile appearance from the configuration.
```C++
void frameTile(const unsigned int index, const Vector2 coord)
```
To set a certain tile tileset-coordinates.
```C++
void setSpecificOpacity(const unsigned int index, const unsigned int opacity)
```
To set a specific tile opacity.
```C++
void setGlobalOpacity(const unsigned int tile, const unsigned int opacity)
```
To set a tile-type opacity.
```C++
void setGroupOpacity(const unsigned int opacity)
```
To set tilegroup opacity.
```C++
void applyGroupOpacity()
```
To apply the tilegroup opacity to its tiles.
```C++
unsigned int getTileOpacity(const unsigned int index) const
```
To get the opacity of a particular tile at relative-index.
```C++
unsigned int getGroupOpacity() const
```
To get the tilegroup opacity.

##### Private attributes documentation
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
```C++
MData &m_mapData
```
A reference to the MData, to get some essential data to do certain operations.
```C++
unsigned int m_opacity
```
The tilegroup opacity, value either than -1 and lower that 256.