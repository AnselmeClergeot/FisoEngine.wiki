#### Let's color our tiles !
To decorate your map, coloring tiles may be useful. Let's learn how to do this.

##### 1) The Color class
To define a color, you will need to use the fe::Color class.
It is extremely simple: it contains 4 integers:
* r which represents the red color value (value from 0 to 255)
* g which represents the green color value (value from 0 to 255)
* b which represents the blue color value (value from 0 to 255)
* a which represents the opacity value (value from 0 to 255)

Some examples showing how to use a Color:
```C++
fe::Color(255, 0, 255, 255);
someFunction(fe::Color(23, 158, 128));
//etc.
```
For the precise Color documentation, see the <a href="https://github.com/AnselmeClergeot/FisoEngine/tree/master/Documentation/html">doc</a>.