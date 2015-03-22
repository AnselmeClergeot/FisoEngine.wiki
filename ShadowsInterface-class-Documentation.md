#### ShadowsInterface class reference
___
*ShadowsInterface class is the class used by the user to interact with shading system. (Setting on/off, tileset, etc...)*
##### Public member functions
___
```C++
ShadowsInterface(SLoader &loader, SData &data, TileGroup &tilegroup)
```
The only constructor.
```C++
void setTileset(const std::string path)
```
To set the shadows tileset path.
```C++
void init()
```
To start rendering/calculating shadows system stuff.
```C++
void setOn(bool on)
```
To set the system on/off.
##### Private attributes
___
```C++
SLoader &m_loader
```
Reference to the shadows system loader.
```C++
SData &m_data
```
Reference to the shadows system data.
```C++
TileGroup &m_tilegroup
```
Reference to the shadows system tilegroup.
##### Detailed description
___
The ShadowsInterface class is used by the user to interact with the shading functionality, such as setting the system on/off, initializing the system, etc...
##### Constructor and Destructor documentation
___
```C++
MData::MData()
```
The default constructor.
##### Member functions documentation
___
```C++
void setSize(const Vector2 size)
```
Method to set map dimensions (Width is the same as height so we are using a Vector2d).
```C++
void setPosition(const Vector2 position)
```
Method to set map position in pixels.
```C++
void move(const Vector2 rate)
```
Method to move map position, in pixels rate.
```C++
void setTileSize(const Vector2 size)
```
Method to set tile dimensions in pixels.
```C++
void setTileBaseHeight(const unsigned int h)
```
Method to set the tile base height in pixels.
```C++
Matrix3d &getTempConf()
```
Method to get a reference to the temporary Matrix3d. (Go to private members doc for more explanations)
```C++
Matrix3d &getPermConf()
```
Method to get a reference to the permanent Matrix3d. (Go to private members doc for more explanations)
```C++
Vector2 getSize()
```
Method to get map dimensions in tiles.
```C++
Vector2 getPosition() const
```
Method to get map positon in pixels.
```C++
Vector2 getTileSize() const
```
Method to get tile dimensions in pixels.
```C++
unsigned int getTileBaseHeight() const
```
Method to get tile base height in pixels.
##### Private attributes documentation
___
```C++
Matrix3d m_tempConf
```
This Matrix3d called "temporary" is used for drawing.
```C++
Matrix3d m_permConf
```
This Matrix3d called "permanent" contains the configuration that has to be saved in the configuration files and reload at next program execution.
```C++
Vector2 m_size
```
Map dimensions in tiles.
```C++
Vector2 m_position
```
Map position in pixels.
```C++
Vector2 m_tileSize
```
Tile dimensions in pixels.
```C++
unsigned int m_tileBaseHeight
```
Tile base height in pixels.