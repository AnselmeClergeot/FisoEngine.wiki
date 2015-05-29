#### Let's learn how to animate a sprite ! 

After animating tiles, you may want to animate your entities or any other sprites. Let's learn how to do this !  

#### Introduction

To animate a tile, you will need a spritesheet. A spritesheet is a frame board that looks like this :

<img src ="http://fc06.deviantart.net/fs70/f/2012/050/9/9/heart_rpg_sprite_sheet_by_dragondude97-d4qbmh5.png"></img>

I advise you to keep this spritesheet layout : one animation frame per line (walk left/walk right/etc.). It will be more convenient. When you have find a simple spritesheet (or the one above) you can go on.

#### 1) Setting up an Animation
The first thing to do is setting up an Animation class. Animation is the class that you will use for each sprite to animate. Let's do this :
```C++
sf::Sprite yourReadySprite;
Animation anim;
anim.setSpriteSheet(yourReadySprite);
```
We have informed which spritesheet will be used to animate the sprite.

#### 2) Setting up FrameSet(s)
**From now, we will use the above spritesheet in the examples.**

To animate your sprite, you will need a FrameSet instance : a FrameSet is a class that represents a group of frame that will be played in loop. 
If you want to animate something that is supposed to have multiple animation states (like a character), you will have to set multiple FrameSet : one per animation state. 

Roughly, a FrameSet is a coordinates container : the class will contain the list of the frames coordinates in the spritesheet. Just before that, we will set the dimension of a frame and the speed of this FrameSet.
```C++
FrameSet walkUp; //Initializing our FrameSet

walkUp.setSpeed(50); //Setting the speed of the FrameSet
walkUp.setFrameSize(31, 48); //Setting the dimensions of one frame (in pixels)
```
let's inform the coordinates of the 4 "walking-up" frames : 
```C++
walkUp.addFrameCoord(30, 34);
walkUp.addFrameCoord(30, 34);
walkUp.addFrameCoord(30, 34);
walkUp.addFrameCoord(30, 34);
```