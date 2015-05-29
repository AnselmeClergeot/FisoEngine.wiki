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
To animate your sprite, you will need a FrameSet instance : a FrameSet is a class that represents a group of frame that will be played in loop. 
If you want to animate something that is supposed to have multiple animation states (like a character), you will have to set multiple FrameSet : one per animation state. 