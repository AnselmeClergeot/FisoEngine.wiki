### Map class reference

Map is the interface to all map events including others interfaces to others events like animations, etc.<br/>
```C++
#include <Map.h>
```

#### Public methods

```C++ 
Map(RunEnvironment &environment); 
```
The constructor that takes the RunEnvironment instance

```C++ 
void init(); 
```
The method to call map initialization

```C++ 
void reload(); 
```
The method to reload the map from new layer files

```C++ 
void save(); 
```
To call the map configuration saving into layer files

```C++ 
void addLayerFile(const std::string path);
```
To add a layer file to the map

```C++ 
void resetLayerFiles();
```
To reset the layer file list to start a new map configuration

```C++ 
void setTileset(const std::string path);
```
To set the map tileset image

```C++ 
void setTileSize(const Vector2 size);
```
To set the map tile standard dimensions

```C++ 
void setTileSize(const unsigned int w, const unsigned int h);
```
To set the map tile standard dimensions

```C++ ```<br/>
<br/>

```C++ ```<br/>
<br/>

```C++ ```<br/>
<br/>

```C++ ```<br/>
<br/>

```C++ ```<br/>
<br/>

```C++ ```<br/>
<br/>

```C++ ```<br/>
<br/>

```C++ ```<br/>
<br/>

```C++ ```<br/>
<br/>

```C++ ```<br/>
<br/>

```C++ ```<br/>
<br/>

```C++ ```<br/>
<br/>

```C++ ```<br/>
<br/>

```C++ ```<br/>
<br/>

```C++ ```<br/>
<br/>

```C++ ```<br/>
<br/>

```C++ ```<br/>
<br/>

```C++ ```<br/>
<br/>

```C++ ```<br/>
<br/>

```C++ ```<br/>
<br/>

```C++ ```<br/>
<br/>

```C++ ```<br/>
<br/>

```C++ ```<br/>
<br/>

```C++ ```<br/>
<br/>

```C++ ```<br/>
<br/>

```C++ ```<br/>
<br/>

```C++ ```<br/>
<br/>

```C++ ```<br/>
<br/>

```C++ ```<br/>
<br/>

```C++ ```<br/>
<br/>

```C++ ```<br/>
<br/>

```C++ ```<br/>
<br/>
#### Private members

```C++ 
RunEnvironment &m_environment; 
```
Reference to the RunEnvironment instance of the user

```C++ 
MData m_data; 
```
The data container of the map

```C++ 
MConfigsLoader m_configsLoader; 
```
The configuration loader

```C++
MConfigsSaver m_configsSaver; 
```
The configuration saver

```C++ 
TileGroup m_tileGroup; 
```
The main tilegroup, containing tiles

```C++ 
TileGroup m_shadowsTilegroup; 
```
The shadows tilegroup, containing shadows

```C++ 
SStates m_shadowsStates; 
```
The shadows system states container

```C++ 
SInitializer m_shadowsInitializer; 
```
The shadows system initializer

```C++ 
ShadowsInterface m_shadowsInterface; 
```
The shadows system interface, for the user

```C++
DynamicShader m_dynamicShader; 
```
The class that handles dynamic shading

```C++ 
EntitiesContainer m_entityContainer; 
```
The entity container that manages adding/deleting objects

```C++ 
EntitiesInterposing m_interposing; 
```
The class that interposes objects between tiles

```C++ 
Animator m_animator; 
```
The class that animates the tiles and that is also the user accessor