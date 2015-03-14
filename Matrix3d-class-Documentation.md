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
Matrix3d(const Matrix3d &matrix)
```
Copy constructor.
```C++
void operator=(const Matrix3d &matrix)
```
Assignment operator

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
##### Outside of class functions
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
___
##### Detailed description
___
Vector2 is a class that contains 2 data x and y. You can use Vector2 to store 2D coordinates.
Usage example:
```C++
Vector2 vc1();
vc1.x = 120;
vc1.y = -100;

Vector2 vc2(100, 100);
vc1+=vc2;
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