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
MDataLoader(MData &data)
```
This constructor give a reference to the Map MData, to get some usefull data for the loading.
##### Member functions documentation
___
```C++
bool fileExists(const std::string path)
```
This method returns true if the path informed is good, otherwise it returns false.
```C++
void addLoadFile(const std::string path)
```
This method add a new path to the paths list if the path is good.
```C++
void load()
```
This method, called by Map, starts calculating all the stuff and send data to MData.
```C++
void save()
```
This method save into the files that served for the loading the permanent configuration matrix of MData.
```C++
void resizeMatrices()
```
This method resizes the matrices of MData.
```C++
void loadMapSize()
```
This method calculate from the file the dimensions of the map and send it to MData.
```C++
void loadMatrices()
```
Method to fill the MData permanent matrix from the configuration files.
```C++
void equalizeMatrices()
```
This method set the MData temporary matrix as the same of MData permanent matrix for the start of program.
##### Private attributes documentation
___
```C++
std::vector<std::string> m_paths
```
The list of paths to the configurations files to read.
```C++
MData &m_data
```
The reference to the MData, to send it data when calculated and loaded.