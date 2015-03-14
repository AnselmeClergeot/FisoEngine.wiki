#### Map class reference
___
*Map is the class that the user instanciates to handle all Map events.*
```C++
#include <Map.h>
```
##### Public member functions
___
```C++
Map()
```
The default constructor.
```C++
void init()
```
Function to start calculating the Map.
```C++
void save()
```
Function to save the map configuration into the configuration files.
```C++
void addLayerFile(const std::string path)
```
Function to add a layer to the map from its configuration file.
```C++
void setTexture(const std::string path)
```
Function to set the map tilesheet.