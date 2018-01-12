# Overview
Uniform lumps are an abstraction of OpenGL's shader uniforms. Shaders uniforms are pieces of data that stay uniform (hence their name) throughout geometry. For example, if you had a map-full of data that you want to render, and a camera position, you would set the camera position as a uniform, and then the shader would use that value to transform the map geometry.

Uniform lumps are linked to shaders, they are an attribute of that shader. Also, storing data in a uniform lump changes the uniform in all of the shaders that use it.
# Global uniforms
A [global uniform](https://www.khronos.org/opengl/wiki/Uniform_(GLSL)) is a uniform that is declared outside of a uniform block. For example:

```
#version 130

uniform mat4 camera;
in vec4 vert;

void main()
{
    gl_Position = camera*vert;
}
```

This vertex shader takes a vertex attribute and a uniform matrix in, and transforms the vertex.
## JSON
In the above example, you would create a uniform lump like this:

```
{
    "globalUniforms": ["camera"]
}
```

The array `globalUniforms` is a list of strings representing the names of the uniforms that will be set up. You can have multiple uniforms:


```
{
    "globalUniforms": ["camera", "projection"]
}
```

It doesn't matter which order you put the uniform names in. When a uniform lump is linked to a shader lump, the uniform lump object will create a table entry for that shader. Because different shaders can have different uniform positions even if the name is the same, the table entries need to reflect that and store a uniform location for every shader.
## Lua
Uniform lumps are only really useful when Lua interacts with them. First, Lua grabs a reference to the structure used to store the uniform information. This is represented as a userdatum. However, this userdatum's metatables allow for writing of data to, while also marking that uniform as dirty.
Example:

```
-- uniform contains the uniform lump
-- glm is the LGLM module
uniform.camera = glm.mat4()
uniform.projection = glm.mat4()
```

After this, `uniform.camera` contains the matrix object. However, `uniform` is still a userdatum, and `uniform.camera` is only accessed through it's `__index` metamethod. Also, the `camera` and `projection` uniforms within `uniform` have been marked as dirty, and the next render call will upload the new uniform values to the shaders. However, because global uniforms can have different values in different shaders, the uniform lump will need to keep track of which uniforms in which shaders are dirty.

Arrays are manipulated in the same way, as if that uniform was a normal Lua array. Array indices start at 1, unlike GLSL indices, which start at 0.
Example:

```
uniform.testArrayofVecs[1] = glm.vec2()
uniform.testArrayofVecs[3] = glm.vec2(1.0, 2.0)
uniform.testArrayofVecs = {glm.vec2(2.0, 3.0), glm.vec2(4.0, 5.0), glm.vec2()}
```

In the last line, the entire array is overwritten. However, if the new value is smaller than length than the actual uniform value, then the extra values will be kept, and only the values up to length of the new array will be overwritten.