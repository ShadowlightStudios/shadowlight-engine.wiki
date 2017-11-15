# Overview
These manager classes are the core of the engine. Lua can access most of these functions, and the entire engine depends on them to manage things like sound, textures, shaders, and so on.
# Manager list
## Lua Manager
The Lua manager juggles scripts, creates the main game table, and provides an interface to GLM, the OpenGL math library that also serves for general linear algebra.
## Lump Manager
The lump manager loads lump files, stores them, and just organizes them in general. It also provides a lump template structure that most every other manager uses for it's data types.
## OpenGL Manager
This manager stores constants like implementation-defined constants related to the graphics renderer, and sets up the OpenGL context after GLUT is removed. Until then, it doesn't really do much, but after GLUT is removed so that we can do more advanced stuff with input and window control, we'll have to set something else up. Possibly SDL, platform-dependent, or GLFW.
## Shader Manager
This manager stores shaders and programs, tying them together when program lumps are loaded. It compiles each of the shaders individually and keeps them stored, that way multiple programs can use the same shader without having to recompile the shader. It also ties with the render manager to render scenes.
## Sound Manager
Uses OpenAL, that's really all that I know right now.
## Texture Manager
Loads all of the base OpenGL texture types: 1D, 2D, 3D, rectangle, cube map, texture buffer, 1D array, 2D array, 2D multisampled, and 2D multisampled array. 2D, 1D, 1D array, and rectangle textures are loaded as straight image files. Cube maps, cube map arrays, 2D multisampled, 2D multisampled arrays, and 3D textures are loaded with either video or multiple image files. Texture buffers are basically just texture bindings to buffer lumps.
## Time Manager
Manages the FPS counter, time multiplication, and general timing.
## Font Manager
Loads font lumps, works with the renderer to display text on-screen.