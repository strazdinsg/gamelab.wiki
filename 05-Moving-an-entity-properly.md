# Moving an entity properly
In the tutorial on [Moving and rotating an entity](https://github.com/strazdinsg/gamelab/wiki/Moving-and-rotating-an-entity) we created an entity that moves a set distance every frame. This is often way to do it, as it would move slower on a slower computer, and faster on a faster computer, while what we want in most cases is to move the entity a set amount every second, regardless of the framerate.<br>
We'll take the [code](https://github.com/strazdinsg/gamelab/tree/master/Tutorials/04%20Moving%20and%20rotating%20an%20entity) from the previous tutorial.<br>
Here we introduce a new term, frametime, which is the time between the last frame and the current. To find the frametime we add the following to the top of the render function
```
float frametime = ((float)(System.currentTimeMillis() - lastFrameMillis))/1000;
lastFrameMillis = System.currentTimeMillis();
```
As well as the field `private long lastFrameMillis;` to the main class, and we add `lastFrameMillis = System.currentTimeMillis();` to the create function in the main class.<br>
Now that we have the frametime, we can use this to move the entity the appropriate amount, so if we wanted to move the entity one pixel every second, and the frametime was 0.25s, then we'll move it 0.25 pixels that frame, and so, regardless of the speed of the computer, the entity will move at the same speed.<br>
<br>
We change the render-function of the entity class to `public void render(SpriteBatch batch, float dt)`, where dt is the frametime, we then add this parameter where we call the entity's renderfunction in the mainclass `testEntity.render(batch, frametime);`<br>
<br>
Now, we'll just have to change the entity movement code to use this frametime in order to move it the correct speed, let us say 100 pixels each second, this is very easy, as we simply have to change the current code:
```
entitySprite.translateX(1);
entitySprite.rotate(-(float) (360 / (2 * 3.14 * spriteRadius)));
```
to
```
float speed = 100;
entitySprite.translateX(speed * dt);
entitySprite.rotate(-(float) (360 / (2 * 3.14 * spriteRadius)) * speed * dt);
```
If the frametime is one second, then the entity will move 100 pixels, if the frametime is half a second, then it will move 50 pixels, so now the entity will always move 100 pixels every second.<br>
To see the resulting code from this tutorial click [here](https://github.com/strazdinsg/gamelab/tree/master/Tutorials/05%20Moving%20and%20entity%20properly).