## Introduction

Most games are based around some sort of timing system, which is often referred to as the game loop. A typical game loop may look something like this:

>Input -> Apply Physics -> Process Collisions - Drawing
>Repeat

Thus, this loop needs to run at rapid, regular intervals throughout the code. Making this process independent from slow browsers, 

## Implementation

Sola adds the `loop` variable to the namespace. Calling `loop.start();` will begin the game loop at the default settings.