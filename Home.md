# Welcome to the voidgen-2.0 wiki!


VoidGEN is a light weight 2D game engine written in C++ with SDL2 which uses LUA for programming games. Written with memory and cpu constraints in mind, VoidGEN is highly-performant and capable of running natively on Windows, _Linux_, and within web browsers.

## Getting Started

VoidGEN can be compiled from source, or obtained from the releases page. The included `pre_init.lua` file defines an update() and a render() function. These functions do nothing and will be called by the engine ~30 times per second and ~60 times per second. Modify the `pre_init.lua` file or create a more advanced one, and you're started.

See _Hello World_ and _Hello Graphics_ for simple examples, and _Hello Tilesets_ and _Hello Levels_ for advanced examples.

