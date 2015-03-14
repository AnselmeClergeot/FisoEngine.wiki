#### IsometricMath file reference
___
*IsometricMath is used by the engine for all isometric calculations.*

##### Functions
___
```C++
Vector2 toIsometricPosition(const Vector3 coord, const MData &map_data)
```
Method that returns screen coordinates from tile map-relative position.
##### Functions documentation
___
```C++
Vector2 toIsometricPosition(const Vector3 coord, const MData &map_data)
```
From the coordinates of a tile relatively to the map, this function returns a screen-position in pixels taking into account the map position.