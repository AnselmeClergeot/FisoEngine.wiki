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
void setOpacity(const unsigned int opacity)
```
To set the shadows opacity.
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
void setOpacity(const unsigned int opacity)
```
To set the shadows opacity. (opacity must be either than -1 and lower than 256)
```C++
void init()
```
To start rendering/calculating shadows system stuff. This methods call SLoader methods. While this methods has not been called by the user, the shading system is not available.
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