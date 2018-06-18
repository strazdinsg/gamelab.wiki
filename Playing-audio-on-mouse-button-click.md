All you need for implementing audio on mouse/button click, is how you handle the input and playing sounds that are not looping. In this example it is shown how to play sound with both inputs methods, with the help of our [PlayAudio](https://github.com/strazdinsg/gamelab/blob/master/Tutorials/15%20Playing%20sound%20on%20event%20trigger/core/src/no/ntnu/PlayAudio.java) class.

Learn more about input handling [here.](https://github.com/strazdinsg/gamelab/wiki/Input-handling)

Learn more about playing sound in libGDX [here.](https://github.com/libgdx/libgdx/wiki/Sound-effects)

The example that implements both these methods of input handling is located here. When you press W, one sound will play. If you press your mouse, another audio-clip will be played.

Approach 1: 
```java
    // Play sound if W is pressed.
    if (Gdx.input.isKeyJustPressed(Input.Keys.W)){
        playAudio.playSound("nine.ogg");
    }
``` 

Approach 2:
```java
   @Override
    public boolean touchDown(int screenX, int screenY, int pointer, int button) {
        // Play sound when mouse pressed.
        playAudio = new PlayAudio();
        playAudio.playSound("crow.ogg");
        return true;
    }
```

The example related to this tutorial is located [here](https://github.com/strazdinsg/gamelab/tree/master/Tutorials/15%20Playing%20sound%20on%20event%20trigger).