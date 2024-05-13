# Welcome to the voidgen-2.0 wiki!


VoidGEN is a light weight 2D game engine written in C++ with SDL2 which uses LUA for programming games. Written with memory and cpu constraints in mind, VoidGEN is highly-performant and capable of running natively on Windows, _Linux_, and within web browsers.

# Getting Started

VoidGEN can be compiled from source, or obtained from the [releases](https://github.com/lindorffs/voidgen-2.0/releases) page. The included `pre_init.lua` file defines an update() and a render() function. These functions do nothing and will be called by the engine ~30 times per second and ~60 times per second. Modify the `pre_init.lua` file or create a more advanced one, and you're started.

See _Hello World_ and further wiki pages for tutorials.

## Compiling from source

You must have the SDL2 and LUA 5.3 header files and library files to compile VoidGEN. The required SDL libraries are: `SDL_image`, `SDL_mixer`, and `SDL_ttf`, along with the main SDL libraries. The header files for each should be placed within their relevant folders in `./includes/`, and the libraries must be placed within `./libs/.` It is recommend to compile the libraries from source using the same toolchain you are building VoidGEN with. The SDL2 `.dll` files for the main SDL library, the TTF library, the Image library and the Mixer library must be placed in `./runtimes/`.

VoidGEN targets `x86_64-w64-mingw32-g++` by default. VoidGEN has previously been built for Win64 and Emscripten.

Building via `make all` creates a `win64/` directory to build the executable in and copies the directories `./assets/` and `./core/` to the `win64/` directory. It also copies `./pre_init.lua` and the `./runtimes/` directory to the root of `win64/.`

## The `pre_init.lua` file.

This file is called by the engine once LUA is initialized. This file can either contain the entire games resource loading and game logic within itself, or it can use LUAs require function to load other files with the game logic. It is highly advised to use this file for the latter purpose. This file is intended mainly for handling initial resource loading.

As the structure of the file depends on the developers use of it, at a bare minimum, once the file has executed, an update() and render() function must be defined. If the engine can not call either of these functions it will fail.

