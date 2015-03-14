#### MData class reference
___
*MData is the class that contains all the map data, from dimensions, tile dimensions, to configuration matrices, etc. These methods are called by the interface class Map or by the class loader MDataLoader, not directly by the user.*
##### Public member functions
___
```C++
MData()
```
The default constructor.
```C++
void setSize(const Vector2 size)
```
Method to set map dimensions.
```C++
void setPosition(const Vector2 position)
```
Method to set map position.
```C++
void move(const Vector2 rate)
```
Method to move map position.
```C++
void setTileSize(const Vector2 size)
```
Method to set map tile size.
```C++
void setTileBaseHeight(const unsigned int h)
```
Method to set the map tiles base height.
```C++
Matrix3d &getTempConf()
```
Method to get a reference to the temporary Matrix3d.
```C++
Matrix3d &getPermConf()
```
Method to get a reference to the permanent Matrix3d.
```C++
Vector2 getSize()
```
Method to get map dimensions.
```C++
Vector2 getPosition() const
```
Method to get map positon.
```C++
Vector2 getTileSize() const
```
Method to get tile size.
```C++
unsigned int getTileBaseHeight() const
```
Method to get tile base height.
##### Private attributes
___
```C++
Matrix3d m_tempConf
```
Temporary Matrix3d
```C++
Matrix3d m_permConf
```
Permanent Matrix3d
```C++
Vector2 m_size
```
Map dimensions in tiles
```C++
Vector2 m_position
```
Map position in pixels
```C++
Vector2 m_tileSize
```
Tile dimensions.
```C++
unsigned int m_tileBaseHeight
```
Tile base height.
##### Detailed description
___
The MDataLoader class is charged to load all essential map data including matrices and send these date to MData class. Its methods like load or save are called by the interface class Map and not directly by the user.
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