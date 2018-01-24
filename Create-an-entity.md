## Creating an entity
Entities are the buildingblocks of a game, everything in the game is represented as an entity, from the player to the bullet to the enemies.
An entity is an object containing all information belonging to that thing, and is also responsible for the drawing of the object to the screen, and that is the goal here, to create an entity that draws itself to the screen so that we can see it.

### Textures
A texture is a image in memory ready to be drawn to the screen, this is what is used whenever you want something like an image to be shown onscreen. Most games load all the textures that it will be using while starting up, so we add a Texture object to the main class `Texture entityTexture` and the following function:
```
void loadTextures(){
    entityTexture = new Texture("TestTexture.png");
}
```
Here we load the PNG image called "TestTexture", the function will look in the "asset" folder of the project (core/assets) for the image with that name, and loads it.<br>
We add a call to this function in the "create" function:
```
@Override
public void create () {
    loadTextures();
}
```

### Sprites
Often you want to draw a image with a certain size, at a certain position and with a certain rotation, and maybe you only want to draw a part of the image. This is where sprites come in. While a texture holds an image that can be used by many entities, a sprite represent a single entity. Sprites hold a reference to a texture, as well as what area of the texture, what rotation and size and where on screen it should be drawn. Most often you will be using this for drawing.

### Creating the entity class
We create a new class and call it "MyEntity", and we add the following code to it:
```
public class MyEntity {
    Sprite entitySprite;

    MyEntity(EntityExample mainClass){
        entitySprite = new Sprite(mainClass.entityTexture);
        entitySprite.setSize(150, 150);
        entitySprite.setPosition(50, 50);
    }
}
```
Here we add the Sprite that is going to be what the entity will draw onto the screen, as well as a constructor and a "render" function.<br>
In the constructor we first create the sprite, when creating a sprite you give it the texture that the sprite "belongs" to, in our case this will be the texture we loaded in the main class.<br>
We then set the size of the entity to be 150 pixels by 150 pixels, and move it to the coordinates (50, 50), 50 pixels from the bottom and the left.<br>
The entity is now ready, but it has yet to draw the sprite to the screen, this has to be done every frame, meaning every time the screen is updated. We add a function that can be called every time the screen updates, we call it "render" and it will look like this:
```
void render(SpriteBatch batch){
    entitySprite.draw(batch);
}
```
Here we see a new class, the "SpriteBatch", but all it is, is a kind of list of sprites to be drawn this frame, and with the line `entitySprite.draw(batch)` we add `entitySprite` to the list.<br>
The entity is now ready, when it's created it creates it's sprite, and it has a function that handles it's drawing.<br>
All that is missing now is for the main class to call this function whenever the screen gets updated.<br>

### Drawing
The main class of the project has by default a function `public void render()`, this function is called every time the screen is to be updated, and it is here we will add our drawing.<br>
First we add `SpriteBatch batch;` to our main class, as well as add the line `batch = new SpriteBatch();` to it's "create" function.
We then change the render function to this:
```
@Override
public void render () {
    Gdx.gl.glClearColor(1, 1, 1, 1);
    Gdx.gl.glClear(GL20.GL_COLOR_BUFFER_BIT);

    batch.begin();
    testEntity.render(batch);
    batch.end();
}
```
The two first lines of code simply clears the screen so we have a white background, we then call the "batch.begin" function, this tells the SpriteBatch object that we are now going to start adding sprites, we then call our entity's function "render", followed by the "batch.end", this leads to all sprites added to the batch to be drawn.