### Map class reference

Map is the interface to all map events including others interfaces to others events like animations, etc.<br/>
```C++
#include <Map.h>
```

#### Public methods

#### Private members

```C++ RunEnvironment &m_environment; ``` <br/>
Reference to the RunEnvironment instance of the user. <br/>
```C++ MData m_data; ``` <br/>
The data container of the map
```C++ MConfigsLoader m_configsLoader; ```<br/>
The configuration loader<br/>
```C++ MConfigsSaver m_configsSaver; ```<br/>
The configuration saver<br/>
```C++ TileGroup m_tileGroup; ```<br/>
The main tilegroup, containing tiles<br/>
```C++ TileGroup m_shadowsTilegroup; ```<br/>
The shadows tilegroup, containing shadows<br/>
```C++ SStates m_shadowsStates; ```<br/>
The shadows system states container<br/>
```C++ SInitializer m_shadowsInitializer; ```<br/>
The shadows system initializer
```C++ ShadowsInterface m_shadowsInterface; ```
```C++ DynamicShader m_dynamicShader; ```
```C++ EntitiesContainer m_entityContainer; ```
```C++ EntitiesInterposing m_interposing; ```
```C++ Animator m_animator; ```