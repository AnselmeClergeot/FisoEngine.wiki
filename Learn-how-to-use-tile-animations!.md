### Let's learn how to animate the tiles of our map!

Now that you know how to manipulate, shade your world, add entities, it may be usefull to know how to animate your map tiles. Ready?

##### Introduction: Where does my animations sheet are stored?

You may be wondering why the tile images in your tileset are vertically-aligned... It's because the horizontal alignment is reserved to the animations. This is how we manage our animations in the tileset:<br/>
<img src="https://github.com/AnselmeClergeot/FisoEngine/blob/master/Wiki-Images/animations.png"></img><br/>
The 1, 2, 3 numbers represents the first, second and third frames.<br/>
Note that you can set different animations lengths for each tile type in the tileset.

##### 1) Setting the speed of our animations
First, you have to know that you need to access the animations interface by doing:
```C++
myMap.animations()//.coolStuff();
```

Then before beggining to set tile animations up, you have to set the speed of the animations in delay between each frame:
```C++
myMap.animations().setSpeed(100); //For example
```
##### 2) Setting a global animation index

If you want to handle global animations (that are supposed to be always playing) corresponding to a specific tile (like the water tile for example), you will have to set a global animation index. Let's imagine the water tile is number 2 and the tile is composed of 6 frames. Then this is how we will do:
```C++
myMap.animations().setAnimation(2, 6);
```
