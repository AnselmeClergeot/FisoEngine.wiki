### Map class reference

Map is the interface to all map events including others interfaces to others events like animations, etc.<br/>
```C++
#include <Map.h>
```

#### Public methods

```C++ Map(RunEnvironment &environment); ```<br/>
The constructor that takes the RunEnvironment instance<br/>

```C++ void init(); ```<br/>
The method to call map initialization<br/>

```C++ void reload(); ```<br/>
The method to reload the map from new layer files<br/>

```C++ void save(); ```<br/>
To call the map configuration saving into layer files<br/>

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

```C++ SStates m_shadowsStates; ```<br/>
The shadows system states container<br/>

```C++ SInitializer m_shadowsInitializer; ```<br/>
The shadows system initializer<br/>

```C++ ShadowsInterface m_shadowsInterface; ```<br/>
The shadows system interface, for the user<br/>

```C++ DynamicShader m_dynamicShader; ```<br/>
The class that handles dynamic shading<br/>

```C++ EntitiesContainer m_entityContainer; ```<br/>
The entity container that manages adding/deleting objects<br/>

```C++ EntitiesInterposing m_interposing; ```<br/>
The class that interposes objects between tiles<br/>

```C++ Animator m_animator; ```<br/>
The class that animates the tiles and that is also the user accessor