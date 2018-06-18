In this example we will show how you can open a dialog in libGDX, with the buttons "yes" and "no".
We create this dialog with the help of [scene2d.](https://github.com/libgdx/libgdx/wiki/Scene2d), by adding a skin to our dialog box. We also create a dialog-instance, stage we attach the dialog to, labels we attach to dialog and buttons we attach to the dialog. Then we set the input processor to the stage (to handle the button input).

This is our create method:
```java
    @Override
    public void create() {

        // Fetches the user interface skin.
        skin = new Skin(Gdx.files.internal("uiskin.json"));

        // Stage we will attach dialog to
        createStage();
        // Label we will add to dialog.
        createLabel();
        // Creating the dialog box (size and position)
        createDialog();
        // Creates buttons we will use in our dialog.
        createButtons();

        // Sets the stage as input. See InputHandler tutorial.
        Gdx.input.setInputProcessor(stage);
    }
```
We need to create a stage. A stage is a way to organize our components to be drawn, in this example it'll be label and buttons. The stage needs a viewport and a batch, to be drawn.

```java
    /**
     * FitViewport maintains the aspect-ratio of the original width and height.
     * This may result in black bars.
     */
    private void createFitViewport() {
        // A viewport manages a cameras viewportWidth and viewportHeight.
        // Thus it needs a camera to be supplied the constructor.
        Camera camera = new OrthographicCamera();
        viewport = new FitViewport(WIDTH, HEIGHT, camera);

        // Applies every render that happens, to the viewport.
        viewport.apply();
    }

   /**
     * Creates a stage the dialog can be attached to
     */
    private void createStage() {
        // Creates viewport (see Tutorial #23.)
        createFitViewport();
        // SpriteBatch for the stage.
        batch = new SpriteBatch();
        // New Stage.
        stage = new Stage(viewport, batch);
    }

```
Creating the dialog label to be used, centering it and giving it a skin.

```java
    /**
     * Creates label for the dialog box.
     */
    private void createLabel() {
        label = new Label("This is my dialog text.", skin);
        label.setWrap(true);
        label.setFontScale(.8f);
        label.setAlignment(Align.center);
    }
```

When creating the dialog we assign it a name "Dialog Box", it's skin and the dialog style name "dialog". The result-method prints to the consol which button was pressed. We set the size of the dialog box, it's position and adds the lavel to our dialog. We also adds the dialog as a component of our stage.
```java
    /**
     * Creates dialog box
     */
    private void createDialog() {
        // New dialog with the "uiskin.json"-skin
        dialog = new Dialog("Dialog Box", skin, "dialog") {
            protected void result(Object object) {
                // Returns the chosen option/button. (true or false)
                System.out.println("Chosen: " + object);
            }
        };

        // Sets the size of the dialog box
        dialog.setSize(200 ,200);
        /*
         Sets the position of the dialog box. You are setting the
         position of the lower left corner of the box. Therefore,
         you need to divide the size by 2, and subtract half the
         box size.
         */
        dialog.setPosition(WIDTH/2-100, HEIGHT/2-100);

        // Sets the dialog text.
        dialog.text(label);

        // Add dialog to the stage.
        stage.addActor(dialog);
    }
```
When we create the buttons, we assign it a name and the skin of the button. Then we add the text buttons as a button to the dialog, with the assigned object value (this is the "result" we get when the button is pressed). 
```java
    /**
     * Creates buttons for the dialog.
     */
    private void createButtons() {
        TextButton button1 = new TextButton("Yes", skin);
        // Dialog returns true, if button 1 is pressed.
        dialog.button(button1, true);

        TextButton button2 = new TextButton("No", skin);
        // Dialog returns false, if button 2 is pressed.
        dialog.button(button2, false);
    }
```

When everything is created and set up, we draw our dialog in the render method.
```java
    @Override
    public void render() {
        // Avoid flickering.
        Gdx.gl.glClearColor(0, 0, 0, 1);
        Gdx.gl.glClear(GL20.GL_COLOR_BUFFER_BIT);

        // Activate the stage and draw it.
        stage.act();
        stage.draw();
    }
```

As an example of the output we get, this is what we see in the console when the "Yes"-button is pressed.
```
Chosen: true
```

[Example code](https://github.com/strazdinsg/gamelab/tree/master/Tutorials/24%20Text%20dialog%20without%20text%20%20input)