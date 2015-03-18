#### MDataLoader class reference
___
*TileGroupLoader is the class that calculate/load TileGroupData private members.*
##### Public member functions
___
```C++
TileGroupLoader(TileGroupData &data)
```
The only constructor.
```C++
bool fileExists(const std::string path)
```
Method to know if a file exists.
```C++
void setTilesetPath(const std::string path)
```
Method to set the tileset path.
```C++
void loadTileset()
```
Method to load the tileset texture.
```C++
void resizeTileList()
```
Method to resize the tile lists.
```C++
void setTilesTileset()
```
Method to set the same tileset to all the tiles.
```C++
void setTilesRect()
```
Method to set all the tiles good tileset coordinates.
```C++
void initialize()
```
Method to start calculating/loading all the stuff.
##### Private attributes
___
```C++
std::string m_tilesetPath
```
The tileset path.
```C++
TileGroupData &m_data
```
Reference to the TileGroupData.

##### Detailed description
___
The TileGroupLoader class calculates/initializes all the TileGroupData stuff. Till this class has not start loading the stuff, the TileGroup classes can't do anything such as drawing, or calling specific methods like updating a specific tile.
##### Constructor and Destructor documentation
___
```C++
TileGroupLoader(TileGroupData &data)
```
This constructor give a reference to the TileGroupData, the classes that have to be loaded.
##### Member functions documentation
___
```C++
bool fileExists(const std::string path)
```
Method to know if a file exists.
```C++
void setTilesetPath(const std::string path)
```
Method to set the tileset path, to load the tileset later.
```C++
void loadTileset()
```
Method to load the tileset texture from the tileset path.
```C++
void resizeTileList()
```
Method to resize the tile lists of TileGroupData.
```C++
void setTilesTileset()
```
Method to set the same tileset to all the tiles in the list.
```C++
void setTilesRect()
```
Method to set all the tiles good starting tileset-coordinates. (for appearance)
```C++
void initialize()
```
Method to start calculating/loading all the stuff using the above functions.
##### Private attributes documentation
___
```C++
std::string m_tilesetPath
```
The tileset path for later loading.
```C++
TileGroupData &m_data
```
Reference to the TileGroupData to load/send calculated stuff.