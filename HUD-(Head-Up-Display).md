In a game, it is natural to have a HUD where you provide the player with necessary information. This could be information such as lives left, time left, score, and which level the player is at. In our example we separate this from the game-object. This is done since the HUD uses it's own SpriteBatch, Camera and Viewport. This is done to make sure that the HUD is drawn separately from the rest, and we can control it's scaling differently. If it is necessary. In our example it is implemented a GameState-instance and EventTimer-object from [Tutorial #17](https://github.com/strazdinsg/gamelab/wiki/Save-and-load-game-state), to show how you can manipulate vaiable fields in the HUD. When you run our example, the score will add 100 points, for each passing second. When it reaches 1000 points, it will reset to 0, and the player levels up. Try it for yourself [here.](https://github.com/strazdinsg/gamelab/tree/master/Tutorials/19%20HUD/core/src/com/mygdx/game)

In this tutorial, game state will not be explained. [Look at this tutorial](https://github.com/strazdinsg/gamelab/wiki/Save-and-load-game-state), if you haven't seen it before.

### Static HUD
There is a simple recipe to create a HUD like this. First you create batch, stage, viewport and camera. In order to draw and scale the HUD properly. Then you create Labels, both String and int, that will be shown on the HUD. Then we create a table that we apply the labels to. And finally, we attach table to the stage and draw the HUD.

```java

    public Hud(HudExample game) {

        // Initiate game-object
        this.game = game;

        // Initiate HUD-fields.
        initHudFields();

        // Create labels and table containing labels.
        createLabels();
        createTable();

        // Adding table to stage.
        stage.addActor(table);
    }

        /**
     * Renders the HUD.
     */
    public void render() {

        // Draws stage content on it's batch
        // with the view of it's camera.
        stage.draw();
    }

     /**
     * Creates labels to be added to table. (Score, lives, and level)
     */
    private void createLabels() {

        // Sets the label-style. Font and color.
        Label.LabelStyle labelStyle =
                new Label.LabelStyle(new BitmapFont(), Color.WHITE);

        // Create string labels.
        scoreLabel = new Label("SCORE", labelStyle);
        livesLabel = new Label("LIVES", labelStyle);
        levelLabel = new Label("LEVEL", labelStyle);

        // Create int labels. Where "%03d" should be read as 3 digits.
        livesIntLabel = new Label(String.format("%03d", lives), labelStyle);
        scoreIntLabel = new Label(String.format("%03d",score), labelStyle);
        levelIntLevel = new Label(String.format("%02d", level), labelStyle);
    }

    /**
     * Creates table to be added to stage.
     */
    private void createTable() {

        // Sets the table at the top of the screen
        table.top();
        table.setFillParent(true);

        // Adds the first row to the table.
        table.add(scoreLabel).expandX().padTop(10);
        table.add(livesLabel).expandX().padTop(10);
        table.add(levelLabel).expandX().padTop(10);

        // New row
        table.row();

        // Adds the second row to the table.
        table.add(scoreIntLabel).expandX();
        table.add(livesIntLabel).expandX();
        table.add(levelIntLevel).expandX();
    }
```

### Updating HUD values

When you want to update the variables in the HUD, such as lives, score, and level. You need to fetch the current value from the GameState-instance for each render(in order to stay up to date). Therefore, we update our render-method like this.

```java
     /**
     * Renders the HUD.
     */
    public void render() {

        // Draws stage content on it's batch
        // with the view of it's camera.
        stage.draw();

        // Retrieves the game state score and updates it.
        score = gameState.getInt(game.KSCORE);
        scoreIntLabel.setText(String.format("%03d", score));

        // Retrieves the game state lives and updates it.
        lives = gameState.getInt(game.KLIVES);
        livesIntLabel.setText(String.format("%02d", lives));

        // Retrieves the game state level and updates it.
        level = gameState.getInt(game.KLEVEL);
        levelIntLevel.setText(String.format("%03d", level));
    }
```

[Here is the source-code for this tutorial.](https://github.com/strazdinsg/gamelab/tree/master/Tutorials/19%20HUD)
