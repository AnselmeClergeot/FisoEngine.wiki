#### MDrawerLoader class reference
___
*MDrawerLoader class is charged of loading all MDrawer stuff, such as spritesheet, creating sprites, etc.*
##### Public member functions
___
```C++
MDrawerLoader(MDrawer &drawer, MData &data)
```
The only constructor.
```C++
void load()
```
Method to start calculating/loading MDrawer stuff.
```C++
bool fileExists(const std::string path)
```
Method to know if a file path is good.
```C++
void setSpritesheetPath(const std::string path)
```
Method to set the path of the map spritesheet.
```C++
void loadTexture()
```
Method to load the spritesheet from the path.
```C++
void setTilesTex()
```
Method to set the spritesheet to all tiles.
```C++
void setTilesRect()
```
Method to frame all tiles.
```C++
void resizeTileList()
```
Method to resize the tiles list.
##### Private attributes
___
```C++
MDrawer &m_drawer
```
Reference to the MDrawer.
```C++
MData &m_data
```
Reference to the MData.
```C++
std::string m_path
```
Path of the spritesheet image.
##### Detailed description
___
MDrawerLoader class is charged of loading all MDrawer stuff, such as spritesheet, creating sprites, etc. The loading is launched by class interface Map and not directly by the user.
##### Constructor and Destructor documentation
___
```C++
MDrawerLoader(MDrawer &drawer, MData &data)
```
The only constructor available, to set private MData and MDrawer references.
##### Member functions documentation
___
```C++
void load()
```
Method to start calculating/loading MDrawer stuff.
```C++
bool fileExists(const std::string path)
```
Method that returns true if the path is good, otherwise it returns false.
```C++
void setSpritesheetPath(const std::string path)
```
Method to set the path of the map spritesheet.
```C++
void loadTexture()
```
Method to load the spritesheet from the path.
```C++
void setTilesTex()
```
Method to set the spritesheet to all tiles.
```C++
void setTilesRect()
```
Method to frame all tiles from the list.
```C++
void resizeTileList()
```
Method to resize the tiles list.
##### Private attributes documentation
___
```C++
MDrawer &m_drawer
```
Reference to the MDrawer, to send it loaded data.
```C++
MData &m_data
```
Reference to the MData, to get essential data.
```C++
std::string m_path
```
Path of the spritesheet image.