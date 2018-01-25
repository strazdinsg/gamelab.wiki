Libgdx features a generic maps API. All map related classes can be found in the [maps](http://libgdx.badlogicgames.com/nightlies/docs/api/index.html?com/badlogic/gdx/maps/package-use.html) package. A map in libGDX have several properties that can be used to develop your game. Maps have several attributes, that depenends on the map format. Map-editors like [Tiled](http://www.mapeditor.org/) and [Tide](http://tide.codeplex.com/) are used to design tile maps for libGDX-games, the integrated map-loaders that support both of their formats makes it very easy. In this tutorial we will cover basics of tile maps, how to render tile maps, and how to load maps from Tiled and Tide. You can read more in detail about how the maps API work [here](https://github.com/libgdx/libgdx/wiki/Tile-maps). [Here](https://www.youtube.com/watch?v=qik60F5I6J4) is a youtube-tutorial on how Tiled maps work and how to create them yourselves.

[My source code with example for loading and rendering tiled maps.](https://github.com/strazdinsg/gamelab/tree/master/Tutorials/21%20Tile%20Maps/core/src/com/mygdx/game)

### Tiled Map Layers
Map layers are ordered and indexed, which means you can retrieve them and manipulate their attributes. You can for example get a layer based on its index and get a specific [cell](https://github.com/libgdx/libgdx/wiki/Tile-maps#cells) and manipulate it. This could be used to remove a texture when a player hits it. [Read more.](https://github.com/libgdx/libgdx/wiki/Tile-maps#tiled-map-layers)

### Tiled Map Cell
Is a container for a [tile](https://github.com/libgdx/libgdx/wiki/Tile-maps#tilesets--tiles), which the tiled maps are buildt by. A cell holds a reference to a tile and it's attributes, usually severel tiles are held by a cell. [Read more.](https://github.com/libgdx/libgdx/wiki/Tile-maps#cells)

### Rendering Tiled Maps
The specialized tiled map renders, [OrthogonalTiledMapRenderer](http://libgdx.badlogicgames.com/nightlies/docs/api/com/badlogic/gdx/maps/tiled/renderers/OrthogonalTiledMapRenderer.html) and the [IsometricTiledMapRenderer](http://libgdx.badlogicgames.com/nightlies/docs/api/com/badlogic/gdx/maps/tiled/renderers/IsometricTiledMapRenderer.html), allows us to render tiled maps of supported formats in our game. Before you can render to the screen you need to set the view on your map. This is achieved by telling the renderer to use a [orthographic camera.](https://github.com/libgdx/libgdx/wiki/Orthographic-camera) 

Rendering orthogonal map.
```java
    // Used to render our orthogonal map to the screen.
    private OrthogonalTiledMapRenderer mapRenderer;    
    .............
    /**
     * Create new map renderer.
     */
    private void createRenderer() {
        mapRenderer = new OrthogonalTiledMapRenderer(map, unitScale);
    }
    .............
    /**
     * Renders map.
     */
    public void render() {
        mapRenderer.setView(gameCamera);
        mapRenderer.render();
    }
```

Rendering isometric map.
```java
    // Used to render our isometric map to the screen.
    private IsometricTiledMapRenderer mapRenderer;   
    .............
    /**
     * Create new map renderer.
     */
    private void createRenderer() {
        mapRenderer = new IsometricTiledMapRenderer(map, unitScale);
    }
    .............
    /**
     * Renders map.
     */
    public void render() {
        mapRenderer.setView(gameCamera);
        mapRenderer.render();
    }
```

You can also have more control over what layers you render, this is explained [here.](https://github.com/libgdx/libgdx/wiki/Tile-maps#map-renderer)

An example of scaling your renderer: Let's say you have a map where tiles are 16x16 pixels wide. In your logical representation of the world, you want these to map to 1x1 unit squares. You'd specify 1/16f as your unit scale. You can now setup your camera to also operate on that unit scale. Say you want to view 20x13 tiles of your map on screen. Then you can set up like below. <source code>

```java
    // Since each tile is 16px, and we want each tile to represent a unit we scale it down by 1/16f.
    final static float unitScale = 1/16f;
    ....
    /**
     * Create new map renderer.
     */
    private void createRenderer() {
        mapRenderer = new OrthogonalTiledMapRenderer(map, unitScale);
    }
    ....
    /**
     * Create new camera.
     */
    private void createCamera() {
        gameCamera = new OrthographicCamera();
        // Sets the camera up to 20 units with and 13 unit height. (Read Wiki)
        gameCamera.setToOrtho(false, 20, 13);
    }
```

Isometric maps are the same way, you only change your renderer to OrthogonalTiledMapRenderer.


### Loading tiled maps from [Tiled](http://www.mapeditor.org/) and [Tide](http://tide.codeplex.com/)

Loading a map from Tiled is done with the TmxMapLoader. 

```java
    // This is used to load our map
    private TmxMapLoader mapLoader;

    // Used as a reference to our map
    private TiledMap map;
     ....
    /**
     * Loads map.
     * @param filepath Filepath of the map.
     */
    private void loadMap(String filepath) {
        // Loads map
        mapLoader = new TmxMapLoader();
        map = mapLoader.load(filepath);
    }
```

> Note: if you want to use TMX maps with the GWT backend, you need to make sure the map is saved with pure base64 encoding. The compressed TMX formats will not work due to limitations in GWT. [-libGDX Wiki](https://github.com/libgdx/libgdx/wiki/Tile-maps#loading-tmxtiled-maps)

With Tide you use the TideMapLoader:
```java
        map = new TideMapLoader().load("level1.tide")
```

[Read about performance considerations.](https://github.com/libgdx/libgdx/wiki/Tile-maps#performance-considerations)

[Exampels from libGDX developers.](https://github.com/libgdx/libgdx/wiki/Tile-maps#examples)

[My source code with example for loading and rendering tiled maps.](https://github.com/strazdinsg/gamelab/tree/master/Tutorials/21%20Tile%20Maps/core/src/com/mygdx/game)
