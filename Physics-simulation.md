# Physics simulation
LibGDX comes with an implementation of the box2D physics-engine, this engine allows you to define objects with shapes and properties, called bodies, and then to simulate gravity and the interactions between these bodies. In this tutorial we will see how we can use this to create a simple physics simulation.<br>
## The setup

There are two main classes in box2D, the `World`-class which is the class that holds all the bodies in the simulation, and that does the actual simulating, as well as the `Body`-class, that represents a body in the simulation.<br>
Our project will have three bodies, two of them will be boxes and the third one will be a static floor for the boxes to stand on. So we add the following to our main class:
```
private Body box1, box2;
private Body floor;
private World world;
```
Now, in the `create`-function we need to create these objects and define the bodies, we do this by first creating a `BodyDef`-instance, this object can be used to set a variety of properties, but all we will be setting is the body type, we add the following to the `create`-function:
```
world = new World(new Vector2(0, -98.1f), false);
BodyDef boxBodyDef = new BodyDef();
BodyDef floorBodyDef = new BodyDef();
boxBodyDef.type = BodyType.DynamicBody;
floorBodyDef.type = BodyType.StaticBody;
```
When we create the `world`-object, we specify a vector, this vector tells the direction and magnitude of the gravity the simulation should have.<br>
The two main body types are dynamic and static, a dynamic body is affected by gravity and can be moved by other bodies, while static bodies, as the name implies, isn't affected by gravity and can't be moved by other bodies. We set the bodydef for the boxes as dynamic, while the bodydef for the floor is set to static. We can now tell the `world` to create our bodies:
```
box1 = world.createBody(boxBodyDef);
box2 = world.createBody(boxBodyDef);
floor = world.createBody(floorBodyDef);
```
But all the `world` object knows are what type each of the bodies are, now we need define their shape and physical properties, starting with the shapes:
```
PolygonShape boxShape = new PolygonShape();
PolygonShape floorShape = new PolygonShape();
boxShape.setAsBox(boxTexture.getWidth() / 2, boxTexture.getHeight() / 2);
floorShape.setAsBox(floorTexture.getWidth() / 2, floorTexture.getHeight() / 2);
```
We can create any shape we want using the `PolygonShape`-class, but we will make simple boxes. We set the sizes equal to the size of the textures, note that the `setAsBox`-function doubles the given width and height, think of it as it being the radius width and radius height. We now create a `FixtureDef`-object, the FixtureDef object is used to set different physical properties in bodies, we add the following to the `create`-function:
```
FixtureDef fixtureDef = new FixtureDef();
fixtureDef.density = 1.0f;
fixtureDef.shape = boxShape;
fixtureDef.restitution = 0.5f;
fixtureDef.friction = 1f;

box1.createFixture(fixtureDef);
box2.createFixture(fixtureDef);
fixtureDef.shape = floorShape;
floor.createFixture(fixtureDef);
```
We reuse the fixture object for all the bodies, and as you can see, we have a few properties to toy with, density to increase or decrease the mass of the body, restitution to make the body firm or bouncy, friction to make the body unslippery or slippery, we also add the shape we created earlier. We then call `createFixture` to attach the fixture to the bodies, we will not go into what a fixture is in this tutorial, but know that this function returns a `Fixture`-object that you can store in order to change properties of the object at a later time, we will ignore this object as we won't be using it.

## Manipulating bodies
We want to be able to be able to influence and move things in the simulation, this is done either by applying forces to the bodies or by directly setting the position. We'll add some control to one of our boxes by adding the following to the render function:
```
if (Gdx.input.isKeyPressed(Keys.RIGHT)){
    box1.applyTorque(-3*box1.getInertia(), true);
}
if (Gdx.input.isKeyPressed(Keys.LEFT)){
    box1.applyTorque(3*box1.getInertia(), true);
}
if (Gdx.input.isKeyPressed(Keys.UP)){
    box1.applyForceToCenter(new Vector2(0, 200*box1.getMass()), true);
}
```
When the left or right key is pressed, we apply a rotational torque to box 1, note that we scale the rotation by the inertia of the box, so that we get a rotational acceleration of 3. We do the same when the up key is pressed, but we apply a linear force in the positive y direction, which is twice the magnitude of the gravity in the simulation, and scaled up by the mass of the body, meaning we accelerate upwards with roughtly one g.
## The simulating
Now, in order to progress the simulation, we need to call the `step`-function on the `World` object, this function takes three arguments, the first is how long time to simulate, while the two others say how accurately it should simulate, higher numbers means a more accurate simulation, but also takes more time, so a recommended value is 2 and 6, but can be increased or decreased as needed.<br>
But for the length of time to simulate, we want the simulation to be running at a constant speed, so a simple solution for this is to use the frametime as the simulationtime, so we add the following to the `render`-function:
```
world.step(Gdx.graphics.getDeltaTime(), 6, 2);
```
Now, we can run the program, and the simulation will run, but we don't actually render anything, so we won't see what's happening, however, we can't render the bodies directly, that's why we will create sprites for each of the objects, and before drawing the sprites, we will move the sprites to the same location as their corresponding bodies, as well as their rotation.
```
box1Sprite.setPosition(box1.getPosition().x - box1Sprite.getWidth() / 2, box1.getPosition().y - box1Sprite.getHeight() / 2);
box2Sprite.setPosition(box2.getPosition().x - box2Sprite.getWidth() / 2, box2.getPosition().y - box2Sprite.getHeight() / 2);
floorSprite.setPosition(floor.getPosition().x - floorSprite.getWidth() / 2, floor.getPosition().y - floorSprite.getHeight() / 2);
box1Sprite.setRotation(box1.getAngle() * 180f / 3.14f);
box2Sprite.setRotation(box2.getAngle() * 180f / 3.14f);
floorSprite.setRotation(floor.getAngle() * 180f / 3.14f);
```
What we're doing here is moving the sprites to the same position as the bodies, but translated down and left by half the height and width of the sprite, this is because the position of a body points to the center of the body, while the position of a Sprite points to the lower left corner of the sprite. In addition we set the rotation of the sprites equal to the rotation/angle of the body, but because the sprite measures rotation in degrees, and the box2d engine measures rotation in radians, we have to do a little math to convert the value.<br>
Now we can simply draw these sprites:
```
batch.begin();
box1Sprite.draw(batch);
box2Sprite.draw(batch);
floorSprite.draw(batch);
batch.end();
```
If we now run the program, we will see two boxes fall down, hit a platform and bounce off of each other a bit before coming to a standstill. And if we use the arrow keys, we can make one of the boxes roll around, and fly around. To try this code for yourself, download it [here](https://github.com/strazdinsg/gamelab/tree/master/Tutorials/26%202d%20physics).