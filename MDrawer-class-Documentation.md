#### MDrawer class reference
___
*MDrawer class is charged of drawing the entire map on the screen. These methods are called by interface class Map or by MDrawerLoader when loading.*
##### Public member functions
___
```C++
MDrawer(MData &data)
```
The only constructor.
```C++
sf::Texture &getTexture()
```
Method to get a reference to the spritesheet texture (usefull for MDrawerLoader)
```C++
std::vector<sf::Sprite> &getTileList()
```
Method to get a reference to the tile image lists (usefull for MDrawerLoader)
```C++
void updateAt(const unsigned int i)
```
Method to update appearence of certain tile.
```C++
void updatePosition()
```
Method to update the map position.
```C++
void setTilePosition(const Vector3 coord)
```
Method to set specific tile screen position
```C++
void frameTile(const Vector2 coord, const unsigned int i)
```
Method to frame specific tile from tilesheet
```C++
void draw(sf::RenderTarget& target, sf::RenderStates states) const
```
Method to draw all the tiles, to draw the map. (Called by Map)
```C++
bool tileIsVisible(const Vector3 coord, sf::RenderTarget &target) const
```
Method to know if a certain tile is visible on the screen.
##### Private attributes
___
```C++
sf::Texture m_texture
```
The spritesheet texture.
```C++
std::vector<sf::Sprite> m_tileSprites
```
The tile lists (tiles to draw)
```C++
MData &m_data;
```
Reference to MData to get some essential data.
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
void setTexture(const std::string path)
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
MDrawer m_drawer
```
The drawer of the map.
```C++
MDrawerLoader m_drawerLoader
```
This MDrawerLoader of the map.