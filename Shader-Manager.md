# Overview

This manager stores shaders and programs, tying them together when program lumps are loaded. It compiles each of the shaders individually and keeps them stored, that way multiple programs can use the same shader without having to recompile the shader. It also ties with the render manager to render scenes.