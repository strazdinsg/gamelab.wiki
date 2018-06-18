To make a dialog that takes text input, we can  use the built in TextInputListener. In our main-class we open a new instance of the input listener, and sets the input processor to the listener. When we set the input processor we also sets the title, text and hint.

```java
import com.badlogic.gdx.Game;
import com.badlogic.gdx.Gdx;

/**
 * This example shows how to create a dialog box with text input in LibGDX.
 */
public class TextDialogExample extends Game {
    @Override
    public void create() {
        // Creates a text input listener.
        TextInputListener listener = new TextInputListener();
        // Gets the text input from listener, sets title and hint of dialog.
        Gdx.input.getTextInput(listener, "Enter Username", "", "username");
    }

    @Override
    public void render() {
    }

    @Override
    public void resize(int width, int height) {
    }

    @Override
    public void dispose() {
    }
}
```

In our listener-class we implement the TextInputListener. And use it's override-methods.
```java
import com.badlogic.gdx.Input;

public class TextInputListener implements Input.TextInputListener {
    @Override
    public void input(String text) {
        System.out.println("Username: " + text);
    }

    @Override
    public void canceled() {
        System.out.println("Username not entered.");
    }
}
```

[Example code](https://github.com/strazdinsg/gamelab/tree/master/Tutorials/25%20dialog%20with%20text%20input)