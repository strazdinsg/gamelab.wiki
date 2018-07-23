In order to change texture of our entity, we create this method in the entity-class.
```java
    /**
     * @param texture to be changed to.
     */
    public void changeEntityTexture(Texture texture) {
        entitySprite.setTexture(texture);
    }
```

Then we use this method based on the input.
```java
    /**
     *  Handles input from player
     */
    private void handleInput() {

        // If "A" is pressed, the texture will change.
        if (Gdx.input.isKeyJustPressed(Input.Keys.A)) {
            // Our new texture
            Texture newTex = new Texture("TestTexture2.png");
            // Set the new texture.
            testEntity.changeEntityTexture(newTex);
        }
    }
```

See our example [here](https://github.com/strazdinsg/gamelab/tree/master/Tutorials/28%20Change%20texture%20of%20entity%20on%20key%20press).

To read more about entities(sprites), go [here.](https://github.com/strazdinsg/gamelab/wiki/Create-an-entity)

