# Welcome to the voidgen-2.0 wiki!


VoidGEN is a light weight 2D game engine written in C++ with SDL2 which uses LUA for programming games. Written with memory and cpu constraints in mind, VoidGEN is highly-performant and capable of running natively on Windows, _Linux_, and within web browsers.

# Getting Started

VoidGEN can be compiled from source, or obtained from the [releases](https://github.com/lindorffs/voidgen-2.0/releases) page. The included `pre_init.lua` file defines an update() and a render() function. These functions do nothing and will be called by the engine ~30 times per second and ~60 times per second. Modify the `pre_init.lua` file or create a more advanced one, and you're started.

See _Hello World_ and further wiki pages for tutorials.

## The `pre_init.lua` file.

This file is called by the engine once LUA is initialized. This file can either contain the entire games resource loading and game logic within itself, or it can use LUAs require function to load other files with the game logic. It is highly advised to use this file for the latter purpose. This file is intended mainly for handling initial resource loading. This file can also do literally nothing, if that so pleases you.

As the structure of the file depends on the developers use of it, at a bare minimum, once the file has executed, an update() and render() function must be defined. If the engine can not call either of these functions it will fail.

