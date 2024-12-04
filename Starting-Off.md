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
    Engine.render_frame()
```

And that is it, that's all that you need to get the window to run. Obviously there is more needed to have other objects be rendered to the screen. But for now, that is all you need for a starting window.