## Introduction

Most games are based around some sort of timing system, which is often referred to as the game loop. A typical game loop may look something like this:

>Input -> Apply Physics -> Process Collisions - Drawing
>Repeat

Thus, this loop needs to run at rapid, regular intervals throughout the code. Simply running this loop once every 16 ms may seem simple enough but leaves a lot up to chance, and any physics taking place will ultimately be calculated based on inconsistent values. Therefore, making this process independent from variation in browsers, performance delays in computation, and other hindrances requires a bit more work.

## Implementation

Sola adds the `loop` variable to the namespace. Calling `loop.start();` will begin the game loop at the default settings, calling an `update` function and a `draw` function each iteration.

### Update

Call `loop.setUpdate()` and pass a function to set the update function for the loop. This function will be passed two parameters: `timestamp` and `keys`. The first represents the elapsed milliseconds of that iteration. The second refers to the key presses at the time of the iteration - refer to keyboard for more information.

### Draw

Call `loop.setDraw()` and pass a function to set the draw function for the loop. This function is simply used to draw the game elements to the canvas and is entirely based on the user's implementation.