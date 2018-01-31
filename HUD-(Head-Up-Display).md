In a game, it is natural to have a HUD where you provide the player with necessary information. This could be information such as lives left, time left, score, and which level the player is at. In our example we separate this from the game-object. This is done since the HUD uses it's own SpriteBatch, Camera and Viewport. This is done to make sure that the HUD is drawn separately from the rest, and we can control it's scaling differently. If it is necessary. In our example it is implemented a GameState-instance and EventTimer-object from [Tutorial #17](https://github.com/strazdinsg/gamelab/wiki/Save-and-load-game-state), to show how you can manipulate vaiable fields in the HUD. When you run our example, the score will add 100 points, for each passing second. When it reaches 1000 points, it will reset to 0, and the player levels up. Try it for yourself [here.](https://github.com/strazdinsg/gamelab/tree/master/Tutorials/19%20HUD/core/src/com/mygdx/game)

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
