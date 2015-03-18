#### TileGroupDrawer class reference
___
*TileGroupDrawer is the class that is charged to draw certain layers on user demand.*
##### Public member functions
___
```C++
TileGroupDrawer(MData &mapData, TileGroupData &data)
```
The only constructor.
```C++
bool tileIsVisible(const Vector3 coord, sf::RenderTarget &target) const
```
Method to know if a tile is visible on the screen.
```C++
void draw(sf::RenderTarget& target, sf::RenderStates states, const unsigned int layer) const
```
Method to draw a layer.
##### Private attributes
___
```C++
MData &m_mapData
```
Reference to MData.
```C++
TileGroupData &m_data
```
Reference to the TileGroupData.
##### Detailed description
___
TileGroupDrawer is the class that, using TileGroupData (and some global map data from MData), draw a certain tile-layer, taking in account of each tile visibility, etc.
##### Constructor and Destructor documentation
___
```C++
TileGroupDrawer(MData &mapData, TileGroupData &data)
```
The only constructor, to get a reference to MData and the TileGroupData.
##### Member functions documentation
___
```C++
void init()
```
This function orders to MDataLoader and MDrawerLoader to start loading/creating the map.
Thus, before calling it, you have to informs all data that engine needs to know. Before this function was called, you cannot do certains operations such as drawing it.
```C++
void save()
```
This function orders to MDataLoader to save the map configurations into the files that served to load the map.
```C++
void addLayerFile(const std::string path)
```
For each layer you want to have in your map, you have to call this function by sending the layer-config file path.
A layer config file looks like that (for a map of 10 tile width for example):
```C++
1,1,1,1,1,1,1,1,1,3
1,1,1,1,1,1,1,1,1,1
1,1,1,1,1,1,1,1,1,1
1,1,1,1,1,1,1,1,1,3
1,1,1,1,1,1,1,1,1,3
1,1,1,1,1,1,1,1,1,1
1,1,1,1,1,1,1,1,1,3
1,1,1,1,1,1,1,1,1,1
1,1,1,1,1,1,1,1,1,3
1,1,1,1,1,1,1,1,3,1
```
Do not panic, you can use <a href="http://dambots.com/dame-editor/">DAME</a> to easily edit your map.
```C++
void setTileset(const std::string path)
```
Function to set the map tilesheet path. (Has to be called before init())
```C++
void setTileSize(const Vector2 size)
```
Function to set the global tile size from width and height.
```C++
void setTileBaseHeight(const unsigned int h)
```
Function to set the tile base height.
```C++
void setTileAt(const Vector3 coord, const unsigned int tile, bool modifConf, bool modifDraw)
```
Function to set the tile at a specific map 3D coordinates.

Setting modifyConf true will modify the permanent map configuration matrix, the configuration that is saved when the user call save().

Setting modifyDraw true will modify the map aspect.
```C++
void setPosition(const Vector2 pos)
```
Function to set the map entire position. The position is relative to the top corner of the map.
```C++
void move(const Vector2 rate)
```
Function to move the map relatively from its position.
```C++
void draw(sf::RenderTarget& target, sf::RenderStates states) const
```
This function is called to draw the entire map on the screen.
```C++
Vector3 getDimensions() const
```
Function that returns the map 3D dimensions.
```C++
Vector2 getPosition() const
```
Function that returns the map position.
```C++
Vector2 getTileSize() const
```
Function that returns the size of the tiles of the map.
```C++
unsigned int getTileBaseHeight() const
```
Function that returns the height of the base of the tiles of the map.
```C++
unsigned int getTileAt(const Vector3 coord)
```
Function that returns the tile number at a specific map 3D coordinates.
##### Private attributes documentation
___
```C++
MData m_data
```
The MData class of the map.
```C++
MDataLoader m_dataLoader
```
The MDataLoader class of the map
```C++
TileGroup m_tileGroup;
```
The TileGroup of the map itself, just the map tiles only.
```C++
MDrawerLoader m_drawerLoader
```
This MDrawerLoader of the map.