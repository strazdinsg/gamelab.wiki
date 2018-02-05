In order to progress through your map, you'll need to move the camera relative to the map. In our example we fetched the map-camera (this is the camera that we see our map through), then we move the camera by manipulating it's x-coordinates based on different inputs. 

The viewport is created to scale the map properly, with the use of "UNIT_SCALE" from the LoadingMap-class. 
```java
    /**
     * FitViewport maintains the aspect-ratio of the original width and height.
     * This may result in black bars.
     */
    private void createFitViewport() {
        // A viewport manages a cameras viewportWidth and viewportHeight.
        // Thus it needs a camera to be supplied the constructor.
        camera = map.getGameCamera();
        viewport = new FitViewport(WIDTH * map.UNIT_SCALE
                                   , HEIGHT * map.UNIT_SCALE
                                   , camera);

        // Applies every render that happens, to the viewport.
        viewport.apply();
    }
```


The handleInput-method show how you can manipulate the cameras position.
```java
    /**
     * When Right or Left key is pressed, camera is moved in the
     * corresponding direction.
     */
    private void handleInput() {
        if (Gdx.input.isKeyPressed(Input.Keys.RIGHT)) {
            camera.position.x += 0.1;
        } else if (Gdx.input.isKeyPressed(Input.Keys.LEFT)) {
            camera.position.x -= 0.4;
        }
    }
```

In the render method we clear the screen, render the map, handles input (to move camera), and updates the camera position. Remember that this is the map-camera, since we need to move relative to the map.
```java
    @Override
    public void render() {
        // Avoid flickering.
        Gdx.gl.glClearColor(0, 0, 0, 1);
        Gdx.gl.glClear(GL20.GL_COLOR_BUFFER_BIT);

        // Render map
        map.render();

        // Handles input, as an example to how we can move our
        // camera, relative to the tile map.
        handleInput();

        // Updates camera position, if it has changed in handleInput()
        camera.update();
    }
```

[Example source code](https://github.com/strazdinsg/gamelab/tree/master/Tutorials/104%20Moving%20viewport-camera)
