#### Vector2 class reference
___
*Vector2 is a simple class that contains 2 members x and y. It can be used to stock coordinates for example.*
```C++
#include <Vector2.h>
```
##### Public member functions
___
```C++
Vector2()
```
The default constructor.
```C++
Vector2(const int paramx, const int paramy)
```
Second constructor.
```C++
Vector2(const Vector2 &vec);
```
Copy constructor.
```C++
void operator=(const Vector2 &vec)
```
Assignment operator
```C++
void operator+=(const Vector2 &vec)
```
+= operator
```C++
void operator-=(const Vector2 &vec)
```
-= operator

##### Public attributes
___
```C++
int x
```
x data
```C++
int y
```
y data

##### Outside of class functions
```C++
Vector2 operator+(const Vector2 &v1, const Vector2 &v2)
```
 + operator
```C++
Vector2 operator-(const Vector2 &v1, const Vector2 &v2)
```
 - operator
```C++
bool operator==(const Vector2 &v1, const Vector2 &v2)
```
== operator
___
##### Detailed description
___
Vector2 is a class that contains 2 data x and y. You can use Vector2 to store coordinates.
Usage example:
```C++
Vector2 vc1();
vc1.x = 120;
vc1.y = -100;

Vector2 vc2(100, 100);
vc1+=vc2
//...
```
##### Constructor and Destructor documentation
___
```C++
Vector2::Vector2()
```
This constructor sets x and y to 0.
```C++
Vector2::Vector2(const int paramx, const int paramy)
```
This constructor sets x and y to paramx and paramy.
```C++
Vector2(const Vector2 &vec)
```
This constructor sets x and y as the same of vec x and y.

This constructor instanciates x a
##### Member functions documentation
___
```C++
void init()
```
This function orders to MDataLoader and MDrawerLoader to start loading/creating the map.
Thus, before calling it, you have to informs all data that engine needs to know. Before this function was called, you cannot do certains operations such as drawing it.
```C++
void save()
```
This function orders to MDataLoader to save the map configurations into the files that served to load the map.
```C++
void addLayerFile(const std::string path)
```
For each layer you want to have in your map, you have to call this function by sending the layer-config file path.
A layer config file looks like that (for a map of 10 tile width for example):
```C++
1,1,1,1,1,1,1,1,1,3
1,1,1,1,1,1,1,1,1,1
1,1,1,1,1,1,1,1,1,1
1,1,1,1,1,1,1,1,1,3
1,1,1,1,1,1,1,1,1,3
1,1,1,1,1,1,1,1,1,1
1,1,1,1,1,1,1,1,1,3
1,1,1,1,1,1,1,1,1,1
1,1,1,1,1,1,1,1,1,3
1,1,1,1,1,1,1,1,3,1
```
Do not panic, you can use <a href="http://dambots.com/dame-editor/">DAME</a> to easily edit your map.
```C++
void setTexture(const std::string path)
```
Function to set the map tilesheet path. (Has to be called before init())
```C++
void setTileSize(const Vector2 size)
```
Function to set the global tile size from width and height.
```C++
void setTileBaseHeight(const unsigned int h)
```
Function to set the tile base height.
```C++
void setTileAt(const Vector3 coord, const unsigned int tile, bool modifConf, bool modifDraw)
```
Function to set the tile at a specific map 3D coordinates.

Setting modifyConf true will modify the permanent map configuration matrix, the configuration that is saved when the user call save().

Setting modifyDraw true will modify the map aspect.
```C++
void setPosition(const Vector2 pos)
```
Function to set the map entire position. The position is relative to the top corner of the map.
```C++
void move(const Vector2 rate)
```
Function to move the map relatively from its position.
```C++
void draw(sf::RenderTarget& target, sf::RenderStates states) const
```
This function is called to draw the entire map on the screen.
```C++
Vector3 getDimensions() const
```
Function that returns the map 3D dimensions.
```C++
Vector2 getPosition() const
```
Function that returns the map position.
```C++
Vector2 getTileSize() const
```
Function that returns the size of the tiles of the map.
```C++
unsigned int getTileBaseHeight() const
```
Function that returns the height of the base of the tiles of the map.
```C++
unsigned int getTileAt(const Vector3 coord)
```
Function that returns the tile number at a specific map 3D coordinates.
##### Private attributes documentation
___
```C++
MData m_data
```
The MData class of the map.
```C++
MDataLoader m_dataLoader
```
The MDataLoader class of the map
```C++
MDrawer m_drawer
```
The drawer of the map.
```C++
MDrawerLoader m_drawerLoader
```
This MDrawerLoader of the map.