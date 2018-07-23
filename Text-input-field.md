In your game you might need a way to handle text input from the player. In our example we show how to use the [TextField API](https://libgdx.badlogicgames.com/nightlies/docs/api/com/badlogic/gdx/scenes/scene2d/ui/TextField.html) to get a username from the player.

There is only a few things we need to do to make this happen, we need a text field and a stage to attach it to.

Creating the stage is done exactly like we did in the dialog example, #24.

```java
    /**
     * Creates a stage the dialog can be attached to
     */
    private void createStage() {
        // Creates viewport (see Tutorial #23.)
        createFitViewport();
        // New Stage.
        stage = new Stage(viewport, game.getBatch());
    }

    /**
     * FitViewport maintains the aspect-ratio of the original width and height.
     * This may result in black bars.
     */
    private void createFitViewport() {
        // A viewport manages a cameras viewportWidth and viewportHeight.
        // Thus it needs a camera to be supplied the constructor.
        Camera camera = new OrthographicCamera();
        viewport = new FitViewport(game.WIDTH, game.HEIGHT, camera);

        // Applies every render that happens, to the viewport.
        viewport.apply();
    }
```


To create the text field we set the initial text to empty. Furthermore, we set the skin([explained in tutorial #23](https://github.com/strazdinsg/gamelab/wiki/Dialog-without-text-input)) and the "hint" text, telling the user what is expected to be entered.

```java
    // Skin is what determines how the dialog will look.
    private Skin skin;

    // The text field we get input in.
    private TextField textField;
    .......
    /**
     * Creates a text field to enter username in. Gets
     * added to stage.
     */
    private void createTextField() {
        textField = new TextField("", skin);
        textField.setMessageText("Enter username and press enter");

        // Sets position and size of the text field.
        textField.setPosition(game.WIDTH/2 - 150, game.HEIGHT/2);
        textField.setSize(300, 50);

        // We add the text field to the stage.
        stage.addActor(textField);
    }
```

Then we draw the stage to the screen.

```java
    public void render() {
        // Activate the stage and draw it.
        stage.act();
        stage.draw();
    }
```

In our example we also adds the username entered to the game state instance, as an example to how you can handle usernames entered. [This is explaned in more detail in tutorial #17.](https://github.com/strazdinsg/gamelab/wiki/Save-and-load-game-state). We add this handleInput() method to the render() method.

```java
    /**
     * Handles input from user, to add username.
     */
    private void handleInput() {

        // If ENTER key is pressed (see tutorial #3)
        if (Gdx.input.isKeyPressed(Input.Keys.ENTER)) {

            String textInput = textField.getText();

            // If input is not empty
            if (!textInput.isEmpty()) {
                // Sets username in game state instance.
                gameState.set(game.K_USERNAME, textInput);
                stage.dispose();
            }
        }
    }
```

This is how the text field looks when you run the example code.
![Initial look](https://i.imgur.com/qo9fdPc.png)

This is how the text field looks when you have typed something.
![TextField after typing](https://i.imgur.com/0xEVof8.png)

Before you press enter, to set your username, the game state will print this:
```
Current game state: {username:null}
```

When enter is pressed, and the string typed is not empty, the text field will disappear and the game state changes. It will now return this:
```
Current game state: {username:{class:java.lang.String,value:TextInputExampleUsername}}
```

[Source code on this example](https://github.com/strazdinsg/gamelab/tree/master/Tutorials/106%20Dialog%20with%20text%20input%20in%20game%20window). 



