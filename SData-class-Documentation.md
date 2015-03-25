#### SData class reference
___
*SData  class warps shading-system global data, such as on/off state, configuration matrix.*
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
void setNewTile(const Vector3 coord, TileGroup &mapTg, TileGroup &shadowsTg)
```
To update/add new shadows from updated new tile at a specific coord.
```C++
void setNewTile(const Vector3 coord)
```
To update/add new shadows from updated new tile at a specific coord.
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
MData &m_mapData
```
Reference to the MData.
```C++
Matrix3d m_matrix
```
The shadows configuration matrix.
```C++
bool m_on
```
The on/off system state.
```C++
bool m_initialized
```
The initialized system state.
##### Detailed description
___
The SData class is the container of global shading system data, and the class is charged of calculating/updating the shading configuration matrix when needed.
##### Constructor and Destructor documentation
___
```C++
SData(MData &mapData)
```
The only constructor, used to initialize the MData reference member.
##### Member functions documentation
___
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
To get a reference to the shadows configuration matrix.
```C++
void setNewTile(const Vector3 coord, TileGroup &mapTg, TileGroup &shadowsTg)
```
To update/add new shadows from updated new tile at a specific coord. This setNewTile() implementation takes care of modifying shadow appearence taking in account the tiles opacity.
```C++
void setNewTile(const Vector3 coord)
```
To update/add new shadows from updated new tile at a specific coord. This setNewTile() implementation just modify the configuration matrix, not the appearences.
```C++
void setNewTile(const Vector3 coord, TileGroup &tilegroup)
```
To update/add new shadows from updated new tile at a specific coord.
```C++
bool isOn() const
```
To know if the system is on/off.
```C++
bool isInitialized() const
```
To know if the system is initialized.
##### Private attributes documentation
___
```C++
MData &m_mapData
```
Reference to the MData to get essential data.
```C++
Matrix3d m_matrix
```
The shadows configuration matrix.
```C++
bool m_on
```
The on/off system state.
```C++
bool m_initialized
```
The initialized system state.