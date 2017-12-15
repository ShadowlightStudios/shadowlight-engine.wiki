# Overview

This manager stores shaders and programs, tying them together when program lumps are loaded. It compiles each of the shaders individually and keeps them stored, that way multiple programs can use the same shader without having to recompile the shader. It also ties with the render manager to render scenes.

# Format
## Shaders
### JSON

The shader's type is stored in `shaderType`, and must be `vertex`, `fragment`, or `geometry`. Meanings of the shaders are pretty self-explanatory, but if you don't know what these terms mean, look at [this OpenGL wiki page](https://www.khronos.org/opengl/wiki/Rendering_Pipeline_Overview).

For vertex shaders, attribute name bindings can be specified with `attributes`, which is an object with string keys, and string components specifying the attribute binding locations and attribute name, respectfully. Example:
`"attributes": {
"0": "vPosition",
"1": "vNormal",
"2": "vTexCoord1",
"3": "vTexCoord2"
}`

For vertex shaders and geometry shaders, transform feedback can be bound with `xfbVaryings`, an array containing strings of the varying names. Example:
`"xfbVaryings": [
"vNewPosition",
"vNewVelocity",
"fSize"
]
Transform feedback is used through a transform feedback lump, which has not yet been developed.

For fragment shaders, color attachments are bound through `colorAttachments`, which is an object formatted like attributes in the vertex shaders. Example:
`"colorAttachments": {
"0": "vFragColor",
"1": "vGrayscale",
"2": "vLuminance"
}`
Like attributes, the color attachments can be bound in any order.

For programs, you specify the lumps to link in the array "link." Supported linkable lump types are just the three shader types listed above, for now. Example:
`"link": [
"testVert",
"testFrag",
"testGeo"
]`