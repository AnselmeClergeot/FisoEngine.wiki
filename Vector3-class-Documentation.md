#### Vector3 class reference
___
*Vector3 is a simple class that contains 3 members x, y and z. It can be used to stock 3D coordinates for example.*
```C++
#include <Vector3.h>
```
##### Public member functions
___
```C++
Vector3()
```
The default constructor.
```C++
Vector3(const int paramx, const int paramy, const int paramz)
```
Second constructor.
```C++
Vector3(const Vector3 &vec);
```
Copy constructor.
```C++
Vector3& operator=(const Vector3 &vec)
```
Assignment operator
```C++
void operator+=(const Vector3 &vec)
```
+= operator
```C++
void operator-=(const Vector3 &vec)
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
```C++
int z
```
z data

##### Outside of class functions
```C++
Vector3 operator+(const Vector3 &v1, const Vector3 &v2)
```
\+ operator
```C++
Vector3 operator-(const Vector3 &v1, const Vector3 &v2)
```
\- operator
```C++
bool operator==(const Vector3 &v1, const Vector3 &v2)
```
== operator
___
##### Detailed description
___
Vector3 is a class that contains 3 data x,y and z. You can use Vector3 to store 3D coordinates.
Usage example:
```C++
Vector3 vc1();
vc1.x = 120;
vc1.y = -100;
vc1.z = 3;

Vector3 vc2(100, 100, 988);
vc1+=vc2;
//...
```
##### Constructor and Destructor documentation
___
```C++
Vector3::Vector3()
```
This constructor sets x, y and z to 0.
```C++
Vector3::Vector3(const int paramx, const int paramy, const int paramz)
```
This constructor sets x, y and z to paramx, paramy and paramz.
```C++
Vector3(const Vector3 &vec)
```
This constructor sets x, y and z as the same of vec x, y and z.

##### Member functions documentation
___
```C++
Vector3& operator=(const Vector3 &vec)
```
Assignment operator
```C++
void operator+=(const Vector3 &vec)
```
+= operator
```C++
void operator-=(const Vector3 &vec)
```
-= operator
##### Outside of class functions documentation
```C++
Vector3 operator+(const Vector3 &v1, const Vector3 &v2)
```
\+ operator
```C++
Vector3 operator-(const Vector3 &v1, const Vector3 &v2)
```
\- operator
```C++
bool operator==(const Vector3 &v1, const Vector3 &v2)
```
== operator