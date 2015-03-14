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
Method to set specific tile screen position.
```C++
void frameTile(const Vector2 coord, const unsigned int i)
```
Method to frame specific tile from tilesheet.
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
The tile lists (drawable tiles)
```C++
MData &m_data;
```
Reference to MData to get some essential data.
##### Detailed description
___
MDrawer class is charged of drawing the entire map on the screen. The data of this class is loaded by MDrawerLoader and other functions are called by the interface class Map.
##### Constructor and Destructor documentation
___
```C++
MDrawer(MData &data)
```
The only constructor available, to set private MData link.
##### Member functions documentation
___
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
Method to update appearence of certain tile, in terms of the MData temporary Matrix3d.
```C++
void updatePosition()
```
Method to update the map position.
```C++
void setTilePosition(const Vector3 coord)
```
Method to set a specific tile screen position.
```C++
void frameTile(const Vector2 coord, const unsigned int i)
```
Method to frame a specific tile from tilesheet.
```C++
void draw(sf::RenderTarget& target, sf::RenderStates states) const
```
Method to draw all the tiles, to draw the map. (Called by Map)
```C++
bool tileIsVisible(const Vector3 coord, sf::RenderTarget &target) const
```
Method that returns true if a certain tile is visible on the screen, otherwise it returns false.

##### Private attributes documentation
___
```C++
sf::Texture m_texture
```
The spritesheet texture.
```C++
std::vector<sf::Sprite> m_tileSprites
```
The tile lists, one image per tile.
```C++
MData &m_data;
```
Reference to MData to get some essential data.