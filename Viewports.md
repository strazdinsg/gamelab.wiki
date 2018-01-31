When you are creating a game, there is a lot of issues to consider. One issue you never avoid, is that your players is going to use different screen sizes. As the game developer, you need to take into consideration how this affects the gameplay and pick the best solution for your particular game. LibGDX provides several different solutions for us, that make it easier to optimize our game to every device. These solutions are viewports, that manages a cameras width and height. Whenever the screen size changes, the viewport needs to be informed and updated. The viewport will recalculate it's parameters and update the camera. At the bottom of this wiki, you will find our own example on how to use viewports, aswell as LibGDX-developers own examples. For now, we will go into each of the different viewports to explain their differences, strength, and weaknesses.

### Update viewport
```java
    @Override
    public void resize(int width, int height) {
        // When the game window gets resized, the viewport must me told.
        viewport.update(width, height);
    }
```



### FitViewport 
The FitViewport ([API](http://libgdx.badlogicgames.com/nightlies/docs/api/com/badlogic/gdx/utils/viewport/FitViewport.html)) ([source](https://github.com/libgdx/libgdx/blob/master/gdx/src/com/badlogic/gdx/utils/viewport/FitViewport.java)) supports a virtual screen height, and width. It will always maintain the original aspect ratio. This means it will scale the view to fit the screen, with the games original aspect ratio. Which may result in black bars. 

```java
    // Viewport and camera fields.
    private Viewport viewport;
    private Camera camera;

    // The virtual screen width and height.
    private final static int HEIGHT = 600;
    private final static int WIDTH = 800;

   /**
     * FitViewport maintains the aspect-ratio of the original width and height.
     * This may result in black bars.
     */
    private void useFitViewport() {
        // A viewport manages a cameras viewportWidth and viewportHeight.
        // Thus it needs a camera to be supplied the constructor.
        camera = new OrthographicCamera();
        viewport = new FitViewport(WIDTH, HEIGHT, camera);

        // Applies every render that happens, to the viewport.
        viewport.apply();
    }
```



### Stretch viewport
The StretchViewport (API) (SOURCE) also supports a virtual screen width and height. But, in this case, the image will always be stretched to fit the screen. There will not occur black bars. However, the aspect ratio will be different on different size screens.

```java
    // Viewport and camera fields.
    private Viewport viewport;
    private Camera camera;

    // The virtual screen width and height.
    private final static int HEIGHT = 600;
    private final static int WIDTH = 800;

    /**
     * Stretch viewport maintains the original width and height, but not the
     * aspect-ratio.
     * This will result in textures looking stretched on some screens.
     */
    private void useStretchViewport() {
        // A viewport manages a cameras viewportWidth and viewportHeight.
        // Thus it needs a camera to be supplied the constructor.
        camera = new OrthographicCamera();
        viewport = new StretchViewport(WIDTH, HEIGHT, camera);

        // Applies every render that happens, to the viewport.
        viewport.apply();
    }
```



### Fill viewport
The FillViewport (API) (source) as the FitViewport, maintains the original aspect ratio. However, it always fills the screen. Which will result in different gameplay on different screens, for example on some screens it will result in a large part of the game world will be cut out. While one other screens they might see the full picture.

```java
    // Viewport and camera fields.
    private Viewport viewport;
    private Camera camera;

    // The virtual screen width and height.
    private final static int HEIGHT = 600;
    private final static int WIDTH = 800;

    /**
     * Fill viewport maintains the original aspect-ratio, but fills the screen.
     * This results
     * in some of the viewport might not show on screen, depending on it's size.
     */
    private void useFillViewport() {
        // A viewport manages a cameras viewportWidth and viewportHeight.
        // Thus it needs a camera to be supplied the constructor.
        camera = new OrthographicCamera();
        viewport = new FillViewport(WIDTH, HEIGHT, camera);

        // Applies every render that happens, to the viewport.
        viewport.apply();
   }
```



### Extend viewport
The ExtendViewport (API) (source) keeps the original aspect ratio, without black bars. This is done by extending the game world in one direction.

```java
    // Viewport and camera fields.
    private Viewport viewport;
    private Camera camera;

    // The virtual screen width and height.
    private final static int HEIGHT = 600;
    private final static int WIDTH = 800;

    /**
     * Extend viewport maintains aspect ratio without black bars, by extending
     * the world in one direction.
     */
    private void useExtendViewport() {
        // A viewport manages a cameras viewportWidth and viewportHeight.
        // Thus it needs a camera to be supplied the constructor.
        camera = new OrthographicCamera();
        viewport = new ExtendViewport(WIDTH, HEIGHT, camera);

        // Applies every render that happens, to the viewport.
        viewport.apply();
    }
```



### Screen viewport
The ScreenViewport doesn't use a virtual width, and height. It will always match the screen size, which results in no scaling or black bars. However, this results in the game looking different on each different type of screen. That again can result in a unfair advantage for some players.

```java
    // Viewport and camera fields.
    private Viewport viewport;
    private Camera camera;

    /**
     * Screen viewport doesn't have virtual width or height. Therefore, no
     * scaling or black bars appear.
     * This results in the game looking entirely different, on different
     * screens.
     */
    private void useScreenViewport() {
        // A viewport manages a cameras viewportWidth and viewportHeight.
        // Thus it needs a camera to be supplied the constructor.
        camera = new OrthographicCamera();
        viewport = new ScreenViewport(camera);

        // Applies every render that happens, to the viewport.
        viewport.apply();
    }
```

### Examples

[In our example](https://github.com/strazdinsg/gamelab/blob/master/Tutorials/23%20Viewports/core/src/com/mygdx/game/ViewportExample.java), you can test for yourselves how the viewports work. Just uncomment the viewport you want to try. The application will draw a static background "sky1.png", which will allow us to see black bars, slightly stretched image, or missing parts of the image. (Notice the upper right sky changes in most viewports)

[Examples from LibGDX developers.](https://github.com/libgdx/libgdx/wiki/Viewports#examples)

[ Read more about viewports at LibGDX Wiki.](https://github.com/libgdx/libgdx/wiki/Viewports)





