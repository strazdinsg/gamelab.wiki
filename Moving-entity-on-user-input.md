# Moving an entity on user input
This tutorial builds on the earlier tutorials, [moving an entity properly](https://github.com/strazdinsg/gamelab/wiki/Moving-an-entity-properly) and [input handling](https://github.com/strazdinsg/gamelab/wiki/Input-handling).<br>
We will be using the code from the [moving an entity properly](https://github.com/strazdinsg/gamelab/tree/master/Tutorials/05%20Moving%20an%20entity%20properly).<br>
<br>
Many games will have a "player" entity, this is an entity controlled by the user. Here we will add an entity that can be controlled with the keyboard, and that will rotate towards the mouse cursor.<br>
## Entity movement
First we remove all the old code in the `render`-function in `MyEntity` except `entitySprite.draw(batch);`, as we will add some new code for handling the movement the entity.<br>
For handling movement, we can simply check if a key is being pressed, and if so, we update the position. So we add the following to the `render`-function:
```
if (Gdx.input.isKeyPressed(Input.Keys.W)){
    entitySprite.translateY(100 * dt);
}
if (Gdx.input.isKeyPressed(Input.Keys.S)){
    entitySprite.translateY(-100 * dt);
}
if (Gdx.input.isKeyPressed(Input.Keys.D)){
    entitySprite.translateX(100 * dt);
}
if (Gdx.input.isKeyPressed(Input.Keys.A)){
    entitySprite.translateX(-100 * dt);
}
```
So if the W-key is pressed, then we move upwards, if the A key then we move to the left. We multiply by dt so that the entity will move at a constant speed, so now it will move 100 pixels per second. We also see that if W and S are pressed together, then they will cancel eachother out, and the entity will stand still.<br>

## Entity rotation
We also want the entity to face the mousecursor, in order to do this, we will need to look at two things, the entity's position, and the cursor's position, and then find the angle between them.<br>
First we add the following code:
```
Vector2 entityPosition = new Vector2();
entityPosition.x = entitySprite.getX();
entityPosition.y = entitySprite.getY();

Vector2 mousePosition = new Vector2();
mousePosition.x = Gdx.input.getX();
mousePosition.y = Gdx.input.getY();
```
This will give us two vector objects, one with the entity's position, and one with the mouse's position. The Vector2 class implements a lot of vector maths, and makes working with vectors much easier.<br>
But now we are facing a problem, the entity coordinates are in regards to the lower left corner and with positive Y being upwards on the screen, while the mouse coordinates are in regards to the upper left corner, with positive Y being downwards on the screen. To fix this, we need to take the screen height, and subtract the mouse Y, this will give us the Y position of the mouse, in regards to the lower left corner.<br>
We also have a problem with the entity position, as the position of the entity isn't the coordinates of the center of the sprite, but of the lower left corner of the sprite, so we need to add height/2 to the Y-coordinate and width/2 to the X-coordinate of the entityPosition. We therefore add the following:
```
mousePosition.y = Gdx.graphics.getHeight() - mousePosition.y;

entityPosition.x += entitySprite.getWidth()/2;
entityPosition.y += entitySprite.getHeight()/2;
```
Now we have two vectors, the vector pointing to the mousecursor, and the vector pointing to the center of the entity. if we now subtract the mousecursor-vector from the entity-vector, we get the vector pointing from the entity to the mouse, this vector will be pointing the direction the entity should be pointing in order to look towards the mouse, so we find it's angle like this:
```
Vector2 viewVector = mousePosition.sub(entityPosition);
float viewAngle = viewVector.angle();
```
We set the rotation of the sprite to `viewAngle` with `entitySprite.setRotation(viewAngle)` and if we run the game, we'll see the entity rotating towards the mouse as the mouse or entity moves. To make this more obvious, we've replaced the football-texture with an arrow to make this easier to see.<br>
To see and test the code made in this tutorial, click [here](https://github.com/strazdinsg/gamelab/tree/master/Tutorials/06%20Moving%20on%20user%20input).