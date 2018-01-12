# Overview
Buffers are [OpenGL buffers](https://www.khronos.org/opengl/wiki/Buffer_Object) in lump containers. The engine abstracts as much buffering as it can, so the same type of lump will be used for transform feedback, VAOs, and texture buffers.
# JSON
All of the buffer functionality is contained in other classes, but the buffer itself still needs a [usage hint](https://www.khronos.org/opengl/wiki/Buffer_Object#Buffer_Object_Usage). Usage hints are stored in the buffer lumps as a string, formatted  like this: `"storedModified"`
Example:
```
{
    "usage": "dynamicCopy"
}
```

This value will most likely be calculated when the lump file is compiled, based on the lumps that bind to it. For example, if it is bound only a VAO, then it will most likely get the usage hint `staticDraw`, because it will be modified once (At loading) and drawn many times (as a VAO). However, this value can be overloaded to a specific value
# Lua
A buffer to Lua is just a string. Because Lua strings are just raw bytes like a buffer, Lua will access buffers just by grabbing a reference to that buffer's string. When that string is overwritten, then that buffer will be marked as dirty and reloaded when that buffer is used.