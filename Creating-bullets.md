Sometimes you want to create temporary entities, such as bullets, which appear, move and then disappear again when either hitting an obstacle or getting out of the screen. In general, that is simple: create new entities, assign sprite to them, rotate and move as necessary, and then dispose. However, there are several things to keep in mind:
* You should maintain a list of all renderable entities in some kind of collection
* In the main game loop (rander() method of the game) call render() method for each entity: bullets, enemies, etc.
* Remove all the references to the bullet entity, when you want to dispose it. It means also removing it from the renderable entity list.
* Caution with removing entities from the list while you iterate over it! 

See [Tutorial 11](https://github.com/strazdinsg/gamelab/tree/master/Tutorials/11%20Spawn%20bullets) as an example. It shows how to use a generic Entity interface for all renderable objects. Both Player and Bullet classes are entities, and the game keeps a list of all the entities. When a bullet goes out of the screen, it is removed from the list.

Positioning and rotating the bullets is a challenging issue. You have to keep track of the coordinate system (in LibGDX, y axis goes from bottom up, not from top down as it normally is on the screen), and manage rotation equations.