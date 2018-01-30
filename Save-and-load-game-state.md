Sometimes you want to save game state (such as score, lives, level, etc) to a file or cloud and then load it the next time you launch the game (or have a specific menu for saving and loading game states). 

In general, it is a good idea to store the game state in a separate class. That way you decouple it from any other game components. Any class will be able to read and update any of the state variables. It is probably a good idea to keep the GameState class as a Singleton - one instance for the whole a..

See example for maintaining game state in a [tutorial](https://github.com/strazdinsg/gamelab/tree/master/Tutorials/17%20GameState): [GameState class](https://github.com/strazdinsg/gamelab/blob/master/Tutorials/17%20GameState/core/src/no/ntnu/GameState.java), and it's [application example](https://github.com/strazdinsg/gamelab/blob/master/Tutorials/17%20GameState/core/src/no/ntnu/GameStateExample.java).

