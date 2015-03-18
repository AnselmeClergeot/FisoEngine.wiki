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
Matrix3d& operator=(const Matrix3d &matrix)
```
Assignment operator

```C++
void resize(const unsigned int w, const unsigned int h, const unsigned int d, const unsigned int fill)
```
Function to resize vector.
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
Function to get global vector position from 3D coordinates.
```C++
unsigned int get2dIter(const unsigned int x, const unsigned int y)
```
Function to get vector position from 2D coordintates.
```C++
Vector2 get2dFromIter(const unsigned int iter)
```
Function to get 2D coordinates from global vector position. (No report with 3D but still usefull)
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
Constructor for setting Matrix 3D size + filling default number.

##### Member functions documentation
___
```C++
Matrix3d& operator=(const Matrix3d &matrix)
```
Assignment operator, returns a reference to *this.
```C++
void resize(const unsigned int w, const unsigned int h, const unsigned int d, const unsigned int fill);
```
Method to resize the matrix with specific dimensions and default filling value.
```C++
void clear();
```
Method to clear the matrix data.

```C++
int &at(const unsigned int x, const unsigned int y, const unsigned int z)
```
Method that returns a reference to the matrix data index concerned by the 3D coordinates (like operator[][][]).
```C++
int &at(const unsigned int index)
```
Method that returns a reference to the matrix data index concerned by the global iterator (like operator[]).
```C++
unsigned int getSize() const
```
Method that returns the matrix data size (number total of cells).
```C++
unsigned int getW() const
```
Method that returns the matrix width.
```C++
unsigned int getH() const
```
Method that returns the matrix height.
```C++
unsigned int getD() const
```
Method that returns the matrix depth.
```C++
unsigned int get3dIter(const unsigned int x, const unsigned int y, const unsigned int z)
```
Method that returns a global vector position from 3D coordinates.
```C++
unsigned int get2dIter(const unsigned int x, const unsigned int y)
```
Method that returns a global vector position from 2D coordinates.
```C++
Vector2 get2dFromIter(const unsigned int iter)
```
Method that returns 2D coordinates corresponding to a global vector position.
```C++
std::vector<int> getData() const
```
Method that returns the entire matrix data.

##### Private attributes documentation
___
```C++
std::vector<int> m_data
```
Vector that contains all the matrix data, and which is emulated by functions like get2dIter().
```C++
unsigned int m_w
```
Width of the array. (for emulating)
```C++
unsigned int m_h
```
Height of the array. (for emulating)
```C++
unsigned int m_d
```
Depth of the array. (for emulating)