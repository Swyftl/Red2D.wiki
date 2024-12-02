# Overview
This tutorial will bring you through the standard starting point of using the engine. By getting a window, with a white background, and teaching you to get the main window working and what each part does.

# Tutorial
The first thing to do is import the library.
``` python
import Red2D
```

Now you should initiate the engine
``` python
Engine = Red2D.Engine(1280, 720)
```
You reference the main file, and start the engine, you have to set the resolution of the window that you would like.

``` python
while Engine.running:
    Engine.tick("White")
    # rendering goes below here
    Engine.render_frame()
```
The engine provides a variable called `running`, which will be changed if the player closes out of the game. This can be used for a main loop for the game.

The second part of this is the `Engine.tick("White")`, this function tells the engine to start the next frame being rendered, where it clears the frame to start the next frame's generation. The colour in the brackets `"White"` is the colour of the background.

The next part is the `Engine.render_frame()`, this is the function that tells the engine to finish rendering the frame. The engine will, by default, cap the framerate at 60 frames per second, but can be changed using the `Engine.set_framerate_` function.