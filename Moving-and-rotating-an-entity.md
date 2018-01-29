# Moving and rotating an entity
Moving an entity is as simple as drawing the entity in a different location on the screen every frame, here we'll try to make a ball across the screen. We start out with the code from the previous tutorial on [creating an entity](https://github.com/strazdinsg/gamelab/wiki/Create-an-entity), and change the render-function of the entity to the following:
```
public void render(SpriteBatch batch) {
    entitySprite.translateX(1);
    float spriteRadius = entitySprite.getWidth()/2;
    entitySprite.rotate( -(float)(360/(2*3.14*spriteRadius)) );
    if (entitySprite.getX() > Gdx.graphics.getWidth()){
        entitySprite.setX(0);
    }
    entitySprite.draw(batch);
}
```
While we previously simply drew the sprite in the same location every time, we now move it by one pixel every time we render it, as well as rotate it by the proportional amount, this is done with the `translateX` function, which simply adds a number to the x-position of the sprite, as well as the `rotate` function which simply adds to the sprites rotation.<br>
We also add a little check to check if the ball has moved out of the screen, and if so, we move it back.<br>
However, if we try to run it now, then we'll see that the ball will curve out of the screen, this is because we haven't specified the point around which the sprite should be rotated. The point around which the sprite is rotated is called the origin, and we want the origin to be dead center of the sprite, so that it looks like the ball is rolling when we rotate it, so we add the following line to the create-function of the entity:
```
entitySprite.setOriginCenter();
```
And all this does is change the origin of the sprite to be in the middle of the sprite, meaning it will now be rotated around it's center.<br>
If we now run the program, we will see the ball roll across the screen, move out of view on the right side, then get teleported back to the left side in a neverending loop.<br>
To see the resulting code, click [here](https://github.com/strazdinsg/gamelab/tree/master/Tutorials/04%20Moving%20and%20rotating%20an%20entity)