# Introduction
There is a system in place to render the items that you want in each frame. This means you don't have to individually call for each item to be rendered, and instead the game will deal with it itself.

# Tutorial
```Python
import Red2D

Engine = Red2D.Engine(1280, 720)

Player = Engine.new_player(10, 10, 20, 20)
# The first two arguments are the starting x and y of the player
# The second two are the width and height of the character respectively

while Engine.running:
    Engine.render_frame()
```

It is that easy, you can render a player character with just that. At the moment, that will render a Red Square, 20 pixels each way, at the 10, 10 position on the screen. In the next part, we will get the player moving with the input of the player.