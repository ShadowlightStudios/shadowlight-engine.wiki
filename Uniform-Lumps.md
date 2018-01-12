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

This vertex shader takes vertex attribute and a uniform matrix in, and transforms the vertex.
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
