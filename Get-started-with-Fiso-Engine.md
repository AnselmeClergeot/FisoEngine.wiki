### Let's get started with Fiso Engine!
This tutorial is made for learning the basics.

##### 1) Including Fiso Engine to your project
To use Fiso Engine, you have to put src, include and ExternClasses folders next to your project folder and add theses files in your project. Then you are ready to use Fiso Engine!

##### 2) Instanciate our map!
First, you have to include the Map header to can instanciate a Map.
```C++
#include "Map.h"
```
Then, we have to instanciate a Map:
```C++
#include "Map.h"

int main()
{
    Map myMap;
    
    return 0;
}
```
##### 3) Editing our map!
Before start coding, let's begin editing our map. We have to create **layer files**.<br/>
If you have a map of 4 floors, you have to create 4 layer files.<br/>
Let's start editing a map of one floor only. Takes your favourite text-editor and create a file named layer1.map, or whatever extension you want. <br/>
*_Wait, what did I have to put in my file?*
Let me show you an example layer file for a map of 10 tile width:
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