# Overview
Lua scripts provide the engine's main scripting functionality. Through three types of [lumps](https://github.com/ShadowlightStudios/shadowlight-engine/wiki/Lumps), Lua can make efficient representations of objects in the game world.
# Types of objects
## Script lumps
A Lua script lump is a piece of Lua code that is compiled and run when that lump is loaded. They should usually define functions that are callable by the rest of the engine.
## Tile lumps
Tiles are Lua tables that exist for the sole purpose of providing a platform for maps to be built off of. They are excluded from the rendering loop, so they don't bog down the engine when it's rendering. They have an initial value when loaded that is set by a Lua script that is compiled and run inside of it's metadata.
## Thing lumps
Things are Lua tables that are iterated upon every render loop. The [standard functions](https://github.com/ShadowlightStudios/shadowlight-engine/wiki/Standard-Functions) manipulate them for common operations like moving things, collision detection between things, collision detection between the map, and other Things.
# Scheduling and timing
See [time manager](https://github.com/ShadowlightStudios/shadowlight-engine/wiki/Time-Manager).