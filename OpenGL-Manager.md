# Overview

This manager stores constants like implementation-defined constants related to the graphics renderer, and sets up the OpenGL context after GLUT is removed. Until then, it doesn't really do much, but after GLUT is removed so that we can do more advanced stuff with input and window control, we'll have to set something else up. Possibly SDL, platform-dependent, or GLFW.