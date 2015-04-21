### Animator class reference

Animator is the class used by user to interact with animations system, and this class also animates the tile anims data vector and then the tilegroups.<br/>
```C++
#include <Map.h>
```
**With SFML binding:** Class inherited from sf::Drawable.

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

```C++ 
void setTileBaseHeight(const unsigned int h);
```
To set the height of the base of the standard tile

```C++ 
void setInvisibleTile(const unsigned int tile);
```
To set the tile number corresponding to the invisible tile

```C++ 
void addTranslucentTile(const unsigned int tile);
```
To add a translucent tile type to the list

```C++ 
void removeTranslucentTile(const unsigned int tile);
```
To remove a translucent tile type from the list

```C++ 
void setTileAt(const Vector3 coord, const unsigned int tile, bool modifConf, bool modifDraw);
```
To set the tile at specific coordinates

```C++ 
void setTileAt(const unsigned int x, const unsigned int y, const unsigned int z, const unsigned int tile,                  bool modifConf, bool modifDraw);
```
To set the tile at specific coordinates

```C++ 
void setSpecificOpacity(const Vector3 coord, const unsigned int opacity);
```
To set the opacity of a specific tile

```C++ 
void setSpecificOpacity(const unsigned int x,const unsigned int y,const unsigned int z, const unsigned int opacity);
```
To set the opacity of a specific tile

```C++ 
void setTypeOpacity(const unsigned int tile, const unsigned int opacity);
```
To set the opacity of all tiles of same number

```C++ 
void setGroupOpacity(const unsigned int opacity);
```
To set the opacity of all map tiles

```C++ 
void setPosition(const Vector2 pos);
```
To set the position of the map

```C++ 
void setPosition(const unsigned int x, const unsigned int y);
```
To set the position of the map

```C++ 
void move(const Vector2 rate);
```
To move the map relatively

```C++ 
void move(const unsigned int rx, const unsigned int ry);
```
To move the map relatively

```C++ 
void draw(sf::RenderTarget& target, sf::RenderStates states) const;
```
To draw the map and wanted entities

```C++ 
Vector3 getDimensions() const;
```
To get the dimensions of the map

```C++ 
Vector2 getPosition() const;
```
To get the position of the map

```C++ 
Vector2 getTileSize() const;
```
To get the map standard tile size

```C++ 
unsigned int getTileBaseHeight() const;
```
To get the standard map-tile base height

```C++ 
unsigned int getInvisibleTile() const;
```
To get the map invisible tile number

```C++ 
bool isTranslucent(const unsigned int tile) const;
```
To know if a tile number corresponds to a translucent tile

```C++ 
unsigned int getTileAt(const Vector3 coord);
```
To get the tile number at specific coordinates

```C++ 
unsigned int getTileAt(const unsigned int x, const unsigned int y, const unsigned int z);
```
To get the tile number at specific coordinates

```C++ 
unsigned int getGroupOpacity() const;
```
To get the map set-opacity

```C++ 
unsigned int getTileOpacity(const Vector3 coord);
```
To get the opacity of a tile at specific coordinates

```C++ 
unsigned int getTileOpacity(const unsigned int x, const unsigned int y, const unsigned int z);
```
To get the opacity of a tile at specific coordinates

```C++ 
Vector2 getTileCoordAtPixels(const Vector2 pixels, const unsigned int layer) const;
```
To get the tile coordinates pointed by 2D screen coordinates

```C++ 
ShadowsInterface &shadows();
```
To access the shadows interface

```C++ 
EntitiesContainer &entities();
```
To access the entity container to add/remove/access entities

```C++ 
Animator &animator();
```
To access the tile animator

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