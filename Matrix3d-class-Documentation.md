#### Matrix3d class reference
___
*Matrix3d is a class which allows user to handle a 3D array simply, using different useful functions.*
```C++
#include <Matrix3d.h>
```
##### Public member functions
___
```C++
Matrix3d()
```
The default constructor.
```C++
Matrix3d(const unsigned int w, const unsigned int h, const unsigned int d)
```
Second constructor.
```C++
Matrix3d(const unsigned int w, const unsigned int h, const unsigned int d, const unsigned int f)
```
Third constructor.
```C++
Matrix3d(const Matrix3d &matrix)
```
Copy constructor.

```C++
void operator=(const Matrix3d &matrix)
```
Assignment operator

```C++
void resize(const unsigned int w, const unsigned int h, const unsigned int d)
```
Function to resize vector
```C++
void clear()
```
Function to clear the entire vector.
```C++
int &at(const unsigned int x, const unsigned int y, const unsigned int z)
```
Function to get reference of the number at specific 3D coordinates.

```C++
int &at(const unsigned int index)
```
Function to get reference of the number at global iterator.

```C++
unsigned int getSize() const
```
Function to get total size in cells.

```C++
unsigned int getW() const
```
Function to get array width.

```C++
unsigned int getH() const
```
Function to get array height.
```C++
unsigned int getD() const
```
Function to get array depth.
```C++
unsigned int get3dIter(const unsigned int x, const unsigned int y, const unsigned int z)
```
Function to get 3D iterator from 3D coordinates.
```C++
unsigned int get2dIter(const unsigned int x, const unsigned int y)
```
Function to get 2D iterator from 2D coordintates. (No report with 3D but still usefull)
```C++
Vector2 get2dFromIter(const unsigned int iter)
```
Function to get 2D coordinates from global iterator. (No report with 3D but still usefull)
```C++
std::vector<int> getData() const
```
Function to get data of the matrix.
##### Private attributes
___
```C++
std::vector<int> m_data
```
The data vector
```C++
unsigned int m_w
```
Array width
```C++
unsigned int m_h
```
Array height
```C++
unsigned int m_d
```
Array depth
##### Detailed description
___
Matrix3d is a class which allows user to simply manage a 3D array. 
The class emulates a simple 1D vector into 3D and offers many simple accessors.
Usage example:
```C++
Matrix3d matrix(10, 10, 5);
matrix.at(9, 9, 4) = 123;
//...
```
##### Constructor and Destructor documentation
___
```C++
Matrix3d::Matrix3d()
```
This is se default constructor.
```C++
Matrix3d(const Matrix3d &matrix)
```
Copy constructor, sets all members same as matrix parameter.
```C++
Matrix3d(const unsigned int w, const unsigned int h, const unsigned int d)
```
Constructor for setting Matrix 3D size.
```C++
Matrix3d(const unsigned int w, const unsigned int h, const unsigned int d, const unsigned int f)
```
Constructor for setting Matrix 3D size + number to fill in.

##### Member functions documentation
___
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
##### Outside of class functions documentation
```C++
Vector2 operator+(const Vector2 &v1, const Vector2 &v2)
```
\+ operator
```C++
Vector2 operator-(const Vector2 &v1, const Vector2 &v2)
```
\- operator
```C++
bool operator==(const Vector2 &v1, const Vector2 &v2)
```
== operator