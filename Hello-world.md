### 01 - Hello World
To start developing with LibGDX you first need to set up the programming environment and create a project:<br>
[LibGDX Setup tutorial](https://libgdx.badlogicgames.com/documentation/)<br>
Note that Android Studio is only necessary if you're developing a mobile game for android.<br>
After completing the setup you should end up with a project similar to [01 Hello world](https://github.com/strazdinsg/gamelab/tree/master/Tutorials/01%20Hello%20world).

LibGDX project has several subprojects:
* Core - this is where all the game code lives. Most of the time you edit the code here
* Desktop, html etc - these are platform-specific wrappers for the core code - launchers for Desktop app, Web app etc. You normally don't have to edit much there

In the Hello World example, the class containing the app logic is [MyGdxGame] (https://github.com/strazdinsg/gamelab/blob/master/Tutorials/01%20Hello%20world/core/src/com/mygdx/game/MyGdxGame.java) in project [core](https://github.com/strazdinsg/gamelab/tree/master/Tutorials/01%20Hello%20world/core), package [com.mygdx.game](https://github.com/strazdinsg/gamelab/tree/master/Tutorials/01%20Hello%20world/core/src/com/mygdx/game)