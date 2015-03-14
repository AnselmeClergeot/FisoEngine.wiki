#### MData class reference
___
*MData is the class that contains all the map data, from dimensions, tile dimensions, to configuration matrices, etc. These methods are called by the interface class Map or by the class loader MDataLoader.*
##### Public member functions
___
```C++
MDataLoader(MData &data)
```
The only constructor.
```C++
bool fileExists(const std::string path)
```
Method to know if a file exists.
```C++
void addLoadFile(const std::string path)
```
Method to add a layer-config file.
```C++
void load()
```
Method to start calculating and setting data to MData.
```C++
void save()
```
Method to save the map-configuration into the loading files.
```C++
void resizeMatrices()
```
Method to resize the MData two matrices.
```C++
void loadMapSize()
```
Method to calculate and set the map dimensions.
```C++
void loadMatrices()
```
Method to fill the MData matrices from the loading files.
```C++
void equalizeMatrices()
```
Method to equalize the MData two matrices.

##### Private attributes
___
```C++
std::vector<std::string> paths
```
Container of the loading files paths.
```C++
MData &m_data
```
Reference to the Map MData.

##### Detailed description
___
The MDataLoader class is charged to load all essential map data including matrices and send these date to MData class. Its methods like load or save are called by the interface class Map and not directly by the user.
##### Constructor and Destructor documentation
___
```C++
MDataLoader(MData &data)
```
This constructor give a reference to the Map MData, to get some usefull data for the loading.
##### Member functions documentation
___
```C++
bool fileExists(const std::string path)
```
This method returns true if the path informed is good, otherwise it returns false.
```C++
void addLoadFile(const std::string path)
```
This method add a new path to the paths list if the path is good.
```C++
void load()
```
This method, called by Map, starts calculating all the stuff and send data to MData.
```C++
void save()
```
This method save into the files that served for the loading the permanent configuration matrix of MData.
```C++
void resizeMatrices()
```
This method resizes the matrices of MData.
```C++
void loadMapSize()
```
This method calculate from the file the dimensions of the map and send it to MData.
```C++
void loadMatrices()
```
Method to fill the MData permanent matrix from the configuration files.
```C++
void equalizeMatrices()
```
This method set the MData temporary matrix as the same of MData permanent matrix for the start of program.
##### Private attributes documentation
___
```C++
std::vector<std::string> m_paths
```
The list of paths to the configurations files to read.
```C++
MData &m_data
```
The reference to the MData, to send it data when calculated and loaded.