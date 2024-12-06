# Introduction
The main thing I aimed for with character movement in the game is to make the player Input as easy as possible to manage and use. Therefore, the creation of player input is quite easy, and is one line of code per input method that you want the player to use.

# Tutorial
We are going to start off with what we ended the rendering items tutorial with
```
import Red2D

Engine = Red2D.Engine(1280, 720)

Player = Engine.new_player(10, 10, 20, 20)
# The first two arguments are the starting x and y of the player
# The second two are the width and height of the character respectively

while Engine.running:
    Engine.render_frame()
```
This will be the base for our next step. We are going to add WASD controls for the players. You can spice this up however you please.

The first thing we must do is import the Input module from the package.
```python
import Red2D.Input
```
Now we specify the inputs that we want. This can go anywhere between the start of the game loop and the Initialisation of the Engine.

```python
move_left = Red2D.Input.Input("a")
move_right = Red2D.Input.Input("d")
move_up = Red2D.Input.Input("w")
move_down = Red2D.Input.Input("s")
```

Now we tell the engine what to do when these inputs are pressed
```python
while Engine.running:
    # Character Movement
    if move_up.is_key_down():
        Player.position.y -= 100 * Engine.delta
    elif move_down.is_key_down():
        Player.position.y += 100 * Engine.delta
    if move_left.is_key_down():
        Player.position.x -= 100 * Engine.delta
    elif move_right.is_key_down():
        Player.position.x += 100 * Engine.delta
    Engine.render_frame()
```

Now that you have done this, the player should move when you press WASD.

Another thing to note is my use of Engine.delta. This is something I added in, as it means that lag in the game won't cause the character to slow down. And means that the player doesn't have to lock the framerate at 60.