### **Loading built-in shaders**
First, you will need to use namespace Shaders.

```c#
using PangordsEngine.Shaders;
```

Next, create a shader. In this case, we are going to create a lit shader (see [built-in shaders](https://github.com/Pangords/Pangords-Engine/wiki/Shaders#built-in-shaders) for more information). To get a built-in shader, we will need to use the `ShaderUtilities` class.

```c#
Shader litShader = ShaderUtilities.LitShader();
```

### **Built-in shaders**
There are currently 3 built-in shaders:
* Lit: Receives shadows and lighting.
* Unlit: Receive neither shadows, nor lighting.
* Skybox: Shader used for Skyboxes.

### **Load custom shaders**

To make a custom shader, see [How to write a custom shader](https://github.com/Pangords/Pangords-Engine/wiki/Shaders#how-to-write-a-custom-shader).

### **How to write a custom shader**

Pangords Engine's graphics API is OpenGL. OpenGL's shader language is GLSL (stands for Graphics Library Shader Language). GLSL is similar to C, so it should be easy to create a shader if you are familiar with it.

First, create 2 `.glsl` files. One for the vertex shader and another for the fragment shader.

The 2 must contain the version that is written as follows:

```glsl
#version 330 core
```

And a `main` function:

```glsl
void main()
{

}
```