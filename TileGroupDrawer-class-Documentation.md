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
bool tileIsVisible(const Vector3 coord, sf::RenderTarget &target) const
```
Method to know if a tile is visible on the screen, taking in account of the global tile-group position.
```C++
void draw(sf::RenderTarget& target, sf::RenderStates states, const unsigned int layer) const
```
Method to draw a layer. (this method takes care of drawing only the tiles visibles on the screen)
##### Private attributes documentation
___
```C++
MData &m_mapData
```
Reference to MData to get essential data.
```C++
TileGroupData &m_data
```
Reference to the TileGroupData, to have access to the tile-list, etc.