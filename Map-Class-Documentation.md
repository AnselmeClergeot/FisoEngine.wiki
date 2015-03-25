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
void setTileset(const std::string path)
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
Function to set the height of the base of the game tiles.
```C++
void setInvisibleTile(const unsigned int tile)
```
To set the map invisible tile number.
```C++
void addTranslucentTile(const unsigned int tile)
```
To add a translucent tile number.
```C++
void setTileAt(const Vector3 coord, const unsigned int tile, bool modifConf, bool modifDraw)
```
Function to set the tile at a specific map 3D coordinates.
```C++
void setTileAt(const unsigned int x, const unsigned int y, const unsigned int z, const unsigned int tile,bool modifConf, bool modifDraw)
```
Function to set the tile at a specific map 3D coordinates.
```C++
void setSpecificOpacity(const Vector3 coord, const unsigned int opacity)
```
To set a particular tile opacity from its 3D coordinates.
```C++
void setSpecificOpacity(const unsigned int x,const unsigned int y,const unsigned int z,const unsigned int opacity)
```
To set a particular tile opacity from its 3D coordinates.
```C++
void setGlobalOpacity(const unsigned int tile, const unsigned int opacity)
```
To set the opacity of all tiles of a certain type.
```C++
void setGroupOpacity(const unsigned int opacity)
```
To set the opacity of all the map tiles.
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
```C++
void draw(sf::RenderTarget& target, sf::RenderStates states) const
```
Function to draw the map on screen.
```C++
Vector3 getDimensions() const
```
Function to get the map 3D dimensions.
```C++
Vector2 getPosition() const
```
Function to get the map position.
```C++
Vector2 getTileSize() const
```
Function to get the global tile size.
```C++
unsigned int getTileBaseHeight() const
```
Function to get the height of the base of the game tiles.
```C++
unsigned int getInvisibleTile() const
```
To get the map invisible tile number.
```C++
bool isTranslucent(const unsigned int tile) const
```
To know if a tile type is translucent.
```C++
unsigned int getTileAt(const Vector3 coord)
```
Function to get the tile number at a specific map 3D coordinates.
```C++
unsigned int getTileAt(const unsigned int x, const unsigned int y, const unsigned int z)
```
Function to get the tile number at a specific map 3D coordinates.
```C++
unsigned int getGroupOpacity() const
```
To get the map tilegroup opacity.
```C++
unsigned int getTileOpacity(const Vector3 coord)
```
To get a particular tile opacity from its 3D coordinates.
```C++
unsigned int getTileOpacity(const unsigned int x, const unsigned int y, const unsigned int z)
```
To get a particular tile opacity from its 3D coordinates.
```C++
ShadowsInterface &shadows()
```
To get a reference to the shading system interface, for user.

##### Private attributes
___
```C++
MData m_data
```
Relative MData class.
```C++
MDataLoader m_dataLoader
```
Relative MDataLoader class.
```C++
TileGroup m_tileGroup;
```
The map tilegroup.
```C++
SLoader m_shadowsLoader
```
The shading system loader.
```C++
SData m_shadowsData
```
The shading system global data.
```C++
TileGroup m_shadowsTilegroup
```
The shading system tilegroup.
```C++
ShadowsInterface m_shadowsInterface
```
The shading system interface.
##### Detailed description
___
Map class is the class that user manipulated to handles all the map events.
Thus, it is an interface and does not load/calulate/render the Map itself.
Usage example:
```C++
Map map;

map.addLayerFile("layer1.map");

carte.setTexture("texture.png");
carte.setTileSize(Vector2(64, 72));
carte.setTileBaseHeight(32);

carte.setPosition(230, 230);

carte.init();

carte.move(100, 200);

carte.setTileAt(9, 9, 0, 1, true, true);
carte.save();
// And you can use all the usefull getters
```
##### Constructor and Destructor documentation
___
```C++
Map::Map()
```
Just the default constructor.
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
void setInvisibleTile(const unsigned int tile)
```
To set the map invisible tile number.
```C++
void addTranslucentTile(const unsigned int tile)
```
To add a translucent tile number.
```C++
void setTileAt(const Vector3 coord, const unsigned int tile, bool modifConf, bool modifDraw)
```
Function to set the tile at a specific map 3D coordinates.

Setting modifyConf true will modify the permanent map configuration matrix, the configuration that is saved when the user call save().

Setting modifyDraw true will modify the map aspect.
```C++
void setSpecificOpacity(const Vector3 coord, const unsigned int opacity)
```
To set a particular tile opacity from its 3D coordinates. (opacity value must be either than -1 and lower than 256)
```C++
void setSpecificOpacity(const unsigned int x,const unsigned int y,const unsigned int z,const unsigned int opacity)
```
To set a particular tile opacity from its 3D coordinates. (opacity value must be either than -1 and lower than 256)
```C++
void setGlobalOpacity(const unsigned int tile, const unsigned int opacity)
```
To set the opacity of all tiles of a certain type. (opacity value must be either than -1 and lower than 256)
```C++
void setGroupOpacity(const unsigned int opacity)
```
To set the opacity of all the map tiles. (opacity value must be either than -1 and lower than 256)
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
unsigned int getInvisibleTile() const
```
To get the map invisible tile number.
```C++
bool isTranslucent(const unsigned int tile) const
```
To know if a tile type is translucent.
```C++
unsigned int getTileAt(const Vector3 coord)
```
Function that returns the tile number at a specific map 3D coordinates.
```C++
unsigned int getGroupOpacity() const
```
To get the map tilegroup opacity.
```C++
unsigned int getTileOpacity(const Vector3 coord)
```
To get a particular tile opacity from its 3D coordinates.
```C++
unsigned int getTileOpacity(const unsigned int x, const unsigned int y, const unsigned int z)
```
To get a particular tile opacity from its 3D coordinates.
```C++
ShadowsInterface &shadows()
```
To get a reference to the shading system interface, for that user can interact with it.
##### Private attributes documentation
___
```C++
MData m_data
```
Relative MData class.
```C++
MDataLoader m_dataLoader
```
Relative MDataLoader class.
```C++
TileGroup m_tileGroup;
```
The map tilegroup, tilegroup that contains only the map tiles.
```C++
SLoader m_shadowsLoader
```
The shading system loader.
```C++
SData m_shadowsData
```
The shading system global data.
```C++
TileGroup m_shadowsTilegroup
```
The shading system tilegroup, that contais shading tiles only.
```C++
ShadowsInterface m_shadowsInterface
```
The shading system interface.