# Collision detection
This tutorial builds upon ideas and code from the [physics simulation tutorial](https://github.com/strazdinsg/gamelab/wiki/Physics-simulation).<br>
We have seen how we can simulate physics, and interact with this simulation, but we have yet to look at extracting data from it. Collision detection is detecting whenever two bodies touch eachother, and is essential for triggering an event when for example the player touches the goal, or a bullet hits an enemy. <br>
To do this, we need to define a contact listener, which is a class with functions that are called whenever a collision occurs in the simulation. We will use our main class for this, we add an implement to our main class:
```
public class CollisionDetectionExample extends ApplicationAdapter implements ContactListener
```
We now have 4 functions we need to implement in our main class, the `beginContact`, `endContact`, `preSolve` and `postSolve`. We will leave the `preSolve` and `postSolve` functions empty for now, what we are after are the `beginContact` and `endContact` functions, they are called when a collision starts, and when a collision ends respectively. A collision is defined as when two fixtures overlap, so these functions are called when they start overlapping and when they stop overlapping. This will be our `beginContact`-function:
```
public void beginContact(Contact contact) {
    Fixture fixtureA = contact.getFixtureA();
    Fixture fixtureB = contact.getFixtureB();
    if (fixtureA.getBody() == box1){
        box1Sprite.setAlpha(0.5f);
    }
    if (fixtureB.getBody() == box1){
        box1Sprite.setAlpha(0.5f);
    }
}
```
`contact` is the object holding information about the contact, it holds which fixtures were involved, as well as some information like the speed at which they collided and such, what we're doing is checking if one of the fixtures is bound to the box1-body, and if so, we change the [alpha](https://en.wikipedia.org/wiki/RGBA_color_space) of it's sprite to make it slightly transparent. This is simply so that we can see that the collision has happened.<br>
We then add something similar to the `endContact`-function:
```
public void endContact(Contact contact) {
    Fixture fixtureA = contact.getFixtureA();
    Fixture fixtureB = contact.getFixtureB();
    if (fixtureA.getBody() == box1){
        box1Sprite.setAlpha(1);
    }
    if (fixtureB.getBody() == box1){
        box1Sprite.setAlpha(1);
    }
}
```
Except here we set the alpha back to one.<br>
Our main class is now a complete ContactListener, and all that remains is to register it with the `World`-object, so we add this to the end of the `create`-function:
```
world.setContactListener(this);
```
Which means that the world will now use our main class as it's contact listener, and our `beginContact` and `endContact` functions will be called when we run our simulation, and when we run it we can see our box become more transparent when it touches the floor or the other box, and reverts back when it stops touching them.<br>
Click [here](https://github.com/strazdinsg/gamelab/tree/master/Tutorials/12%20Collision%20detection) to get the code to try it yourself.