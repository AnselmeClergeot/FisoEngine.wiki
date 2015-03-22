#### SData class reference
___
*SData  class is the class that warp shading-system global data, such as on/off state, configuration matrix, and that offers some calculating methods concerning calculating shading configuration matrix.*
##### Public member functions
___
```C++
SData(MData &mapData)
```
The only constructor.
```C++
void setOn(bool on)
```
To set the system on/off.
```C++
void setInitialized()
```
To set the system initialized/calculated state to true.
```C++
Matrix3d &getMatrix()
```
To get a reference to the configuration matrix.
```C++
void setNewTile(const Vector3 coord, TileGroup &tilegroup)
```
To update new shadows position from new tile coord.
```C++
bool isOn() const
```
To know if the system is on/off.
```C++
bool isInitialized() const
```
To know if the system is initialized.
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
ShadowsInterface(SLoader &loader, SData &data, TileGroup &tilegroup)
```
The only constructor, used to initialize reference members.
##### Member functions documentation
___
```C++
void setTileset(const std::string path)
```
To set the shadows tileset path, for loading later.
```C++
void init()
```
To start rendering/calculating shadows system stuff. This methods call SLoader methods.
```C++
void setOn(bool on)
```
To set the shading system on/off.
##### Private attributes documentation
___
```C++
SLoader &m_loader
```
Reference to the shadows system loader, to call its methods when loading.
```C++
SData &m_data
```
Reference to the shadows system data.
```C++
TileGroup &m_tilegroup
```
Reference to the shadows system tilegroup.