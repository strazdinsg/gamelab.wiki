The best way of playing a looping background music, is by streaming music from your harddrive. This is demanding, which means you should not stream several audio files at the same time. When there is no need of the music anymore, it must be disposed of. It is recommended using OGG files, since they are capable of playing a smooth loop. When you set looping to true it will loop until it gets stopped by by music.stop() or music.dispose()

You can read more about streaming music [here](https://github.com/libgdx/libgdx/wiki/Streaming-music).

```java
package com.mygdx.tutorial.Music;

import com.badlogic.gdx.Gdx;
import com.badlogic.gdx.audio.Music;
import com.badlogic.gdx.audio.Sound;

/**
 * Plays audio when the play-methods are called. 
 * If a looping audio is set, one must dispose it when the process is done.
 */
public class PlayAudio {
    
    private Music music;
    private Sound sound;

    public PlayAudio() {

    }

    /**
     * Plays music
     * @param isLooping     Whether the music should be looping or played once.
     * @param filepath      The filepath of the audio file. 
     */
    public void playMusic(boolean isLooping, String filepath) {
        music = Gdx.audio.newMusic(Gdx.files.internal(filepath));
        music.setLooping(isLooping);
        music.play();
    }

    /**
     * Disposes of the audio-loop when the method is called.
     */
    public void stopLoopingMusic() {
        if (music != null) {
            music.dispose();
            music = null;
        }
    }

    /**
     * Plays sound based on the given filepath.
     * @param filepath      The filepath of the audio file.
     */
    public void playSound(String filepath) {
        sound = Gdx.audio.newSound(Gdx.files.internal(filepath));
        sound.play();
    }
}
```

You can find the example for this tutorial [here](https://github.com/strazdinsg/gamelab/tree/feature/wiki-links/Tutorials/14%20Playing%20background%20music).