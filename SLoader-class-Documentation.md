#### SLoader class reference
___
*SLoader class is charged of loading the SData shadows configuration.*
##### Public member functions
___
```C++
SLoader(SData &data, MData &mapData)
```
The only constructor.
```C++
void initialize()
```
To start calculating/filling the confiuguration matrix.
```C++
void resizeMatrix()
```
To resize the shadows configuration matrix.
```C++
void calculateMatrix()
```
To calculate and then fill the shadows configuration matrix.
##### Private attributes
___
```C++
SData &m_data
```
Reference to the SData to load.
```C++
MData &m_mapData
```
Reference to the MData.
##### Detailed description
___
The SLoader class is charged of calculating/loading the shading configuration matrix of SData.
##### Constructor and Destructor documentation
___
```C++
SLoader(SData &data, MData &mapData)
```
The only constructor, used to initialize the SData and MData reference members.
##### Member functions documentation
___
```C++
void initialize()
```
To start calculating/filling the confiuguration matrix.
```C++
void resizeMatrix()
```
To resize the shadows configuration matrix.
```C++
void calculateMatrix()
```
To calculate and then fill the shadows configuration matrix.
##### Private attributes documentation
___
```C++
SData &m_data
```
Reference to the SData to load.
```C++
MData &m_mapData
```
Reference to the MData, to get essential data.