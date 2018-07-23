# Input handling
When it comes to handling input, be it from a keyboard, mouse or touchpad, there are two ways to do it.<br>
Polling and events. LibGDX allows both methods, and choosing which to use can be dependent on the task or on personal preferance.<br>

See [Example #3](https://github.com/strazdinsg/gamelab/tree/master/Tutorials/03%20Input%20handling), class [InputHandlingExample](https://github.com/strazdinsg/gamelab/blob/master/Tutorials/03%20Input%20handling/core/src/no/ntnu/InputHandlingExample.java). It shows both approaches - polling and events.

## Polling
Polling means asking the system about the current input, often done every frame or game update. LibGDX has an object, Gdx.Input, that gives the following functions among others to allow your code to ask about different kinds of input:
```
boolean isKeyPressed(int key);
boolean isKeyJustPressed(int key);
boolean isButtonPressed();
```
For a full list see the [documentation](https://libgdx.badlogicgames.com/nightlies/docs/api/com/badlogic/gdx/Input.html)<br>
These functions lets you ask if a key is currently pressed or has been pressed since last update, and if a mousebutton is currently pressed.<br>
Using this we can write the following code to capture events having to do with the W key (put these lines in the render() method - call them on every game frame)
```
if (Gdx.input.isKeyJustPressed(Input.Keys.W)){
    System.out.println("W was just pressed!");
}
if (Gdx.input.isKeyPressed(Input.Keys.W)){
    System.out.println("W is still down!");
}
```
Note that all keys have an integer associated with them, so we use [`Input.Keys`](https://libgdx.badlogicgames.com/nightlies/docs/api/com/badlogic/gdx/Input.Keys.html) which holds these values with comprehensive names.<br>
if you run this code and press and hold W you will get the following output:
```
W was just pressed!
W is still down!
W is still down!
W is still down!
W is still down!
...
```
We can also capture mouseclicks using this, the mouse lacks the justPressed-functionality if `isKeyJustPressed`, but to see if one or both of the mousebuttons is currently down we can do this:
```
if (Gdx.input.isButtonPressed(Input.Buttons.LEFT)){
    System.out.println("The left mousebutton is pressed!");
}
if (Gdx.input.isButtonPressed(Input.Buttons.RIGHT)){
    System.out.println("The right mousebutton is pressed!");
}
```
Similarly to with the keyboard, the mouse too has a class holding all the different kinds of buttons, called [`Input.Buttons`](https://libgdx.badlogicgames.com/nightlies/docs/api/com/badlogic/gdx/Input.Buttons.html).<br>
## Event driven
When the input is event driven, instead of your code asking the hardware about the input, instead the input informs your code whenever something happens. In reality this is handled by LibGDX, and all you have to do is create your own object that can handle these events, and functions in this object will be called when that respective event happens.<br>
In order to do this, your object must implement the `InputProcessor` interface, e.g.
```
public class InputHandler implements InputProcessor {}
```
You will then have a lot of functions that you can either leave empty, or add your own code to, for example, if you wanted to listen to changes for the W key, you could add the following code:
```
@Override
public boolean keyDown(int keycode) {
    if (keycode == Input.Keys.W){
        System.out.println("W was pressed!");
    }
    return true;
}
```
This is much the same as with polling, except we are given the keycode rather than asking for it. This function will also be called for any and all keys, which is why we check that the key that was pressed indeed was W.<br>
It will not yet work though, we must first create an instance of this object, and give it to GDX, we do this like with a call to `Gdx.input.setInputProcessor()`, so we add this in the create-function of our application.
```
public void create () {
    Gdx.input.setInputProcessor(new InputHandler());
}
```
now, whenever something happens, GDX will call the corresponding function in that InputHandler object.

## Mouse position
Knowing where on the screen the mouse currently is can often be very useful in a game, and so the input object also gives us the following functions:
```
int getX();
int getY();
```
These will return the x and y coordinates respectively of the mouse. This is measured in pixels from the top left side of the game screen. We can use this to follow the movement of the mouse with this:
```
System.out.println("Mouse position: " + Gdx.input.getX() + ":" + Gdx.input.getY());
```