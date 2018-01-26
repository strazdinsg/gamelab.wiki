In a game, you'll eventually need several states of your game. A main menu, the play screen iself, maybe a pause screen and a end screen. The best implementation of this is to switch between several screen-classes that do what they are intended to. [In the example code](https://github.com/strazdinsg/gamelab/tree/master/Tutorials/22%20Switching%20between%20screens/core/src/com/mygdx/game) it is implemented a menu and a game screen. The menu screen shows a static background, from [tutorial #20](https://github.com/strazdinsg/gamelab/wiki/Static-background). While the game screen shows a loaded tiled map from [tutorial #21](https://github.com/strazdinsg/gamelab/wiki/Tile-maps). When you press "W" in the menu, it changes to the game screen. In the game screen you'll get back to the menu if you press "ESCAPE". This is achieved with a simple if-sentence from [the input handling tutorial.](https://github.com/strazdinsg/gamelab/wiki/Input-handling) The purpose of the tutorial is to show how easy it is to change between screens, and how little you need to do to make sure it will work well. In the example code you can ignore the classes "StaticBackground" and "LoadingTiledMap", these are classes explained in previous tutorials, [loading tile maps](https://github.com/strazdinsg/gamelab/wiki/Tile-maps) and [static background.](https://github.com/strazdinsg/gamelab/wiki/Static-background)

There is a few important things to not: when you change screens you are responsible for disposing them. It would also be wise to store information you want to be accessible in several screens, should obviously be stored in a GameState-class that can be accessed by every class needed.
> NOTE: This game class extens Game, instead of ApplicationAdapter. This is to manage screens easier.

> NOTE: You need to call super.render() for your screens to render as you want them.

```java
public class ScreenExample extends Game {

	private SpriteBatch batch;
	private MenuScreen menuScreen;

	public static final int WIDTH = 800;
	public static final int HEIGHT = 600;

	@Override
	public void create () {
		batch = new SpriteBatch();
		menuScreen = new MenuScreen(this);
		setScreen(menuScreen);
	}

	@Override
	public void render () {
		super.render(); // Very important to call this.
	}

	@Override
	public void dispose () {
		batch.dispose();
	}

	public SpriteBatch getBatch() {
		return batch;
	}

}
```
[Example source code](https://github.com/strazdinsg/gamelab/tree/master/Tutorials/22%20Switching%20between%20screens/core/src/com/mygdx/game)

As you see in the snippet above, we only mention MenuScreen in the game class. This is because you only have to define the screen that is going to be loaded as a start-up screen. The changing of screens later will be handeled in the screen-classes themselves.

```java
public class MenuScreen implements Screen {
    ....
    @Override
    public void render(float delta) {

        // Clear the screen
        Gdx.gl.glClearColor(0, 0, 0.2f, 1);
        Gdx.gl.glClear(GL20.GL_COLOR_BUFFER_BIT);

        // Render background T#20
        staticBackground.renderImg();

        // Set a new screen if W is pressed.
        if (Gdx.input.isKeyPressed(Input.Keys.W)) {
            gameClass.setScreen(new GameScreen(gameClass));
            dispose();
        }
    }
    ....
}
```
[Example source code](https://github.com/strazdinsg/gamelab/tree/master/Tutorials/22%20Switching%20between%20screens/core/src/com/mygdx/game)

As you can see in the snippet above, the MenuScreen implements [the Screen interface.](https://libgdx.badlogicgames.com/nightlies/docs/api/com/badlogic/gdx/Screen.html) In the render-method the screen gets cleared, this is important, in case what previous screens have drawn interferes with your current screen. If the button "W" is pressed, we will change screen. However, it is important that you dispose of the current MenuScreen-object to prevent performance issues. 

[libGDX-developers explanation of the screen management in an example.](https://github.com/libgdx/libgdx/wiki/Extending-the-simple-game)