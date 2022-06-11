# **What's a shader?**
A shader is a program that determines how an object in a 3D scene should be drawn. Shaders can calculate the way an object is affected by lighting and shadows, change an object's geometry and much more.

# **Built-in shaders**
There are currently 3 built-in shaders:
* Lit: Receives shadows and lighting.
* Unlit: Receives neither shadows, nor lighting.
* Skybox: Shader used for [skyboxes](https://github.com/Pangords/Pangords-Engine/wiki/Lighting#skyboxes).

To load built-in shaders, see [Loading built-in shaders](https://github.com/Pangords/Pangords-Engine/wiki/Shaders#loading-built-in-shaders).

# **Loading built-in shaders**
First, you will need to use Shaders namespace.

```c#
using PangordsEngine.Shaders;
```

Next, create a shader. In this case, we are going to create a lit shader (see [built-in shaders](https://github.com/Pangords/Pangords-Engine/wiki/Shaders#built-in-shaders) for more information). To load a built-in shader, we will need to use the `ShaderUtility` class.

```c#
Shader litShader = ShaderUtility.LitShader();
```

# **Loading custom shaders**

To make a custom shader, see [How to write a custom shader](https://github.com/Pangords/Pangords-Engine/wiki/Shaders#how-to-write-a-custom-shader).

In order to load a custom shader you will need to use Shaders namespace.
```c#
using PangordsEngine.Shaders;
```
Then, create a shader variable with `new Shader()` constructor.

The constructor takes 2 parameters:

* `vertexShaderPath`: The vertex shader's path.

* `fragmentShaderPath`: The fragment shader's path.

Example:
```c#
Shader myShader = new Shader(@"D:\Dev\MyGame\MyVertexShader.glsl", @"D:\Dev\MyGame\MyFragmentShader.glsl");
```

# **How to write a custom shader**

Pangords Engine's graphics API is OpenGL. OpenGL's shader language is GLSL (stands for Graphics Library Shader Language). GLSL is similar to C, so it should be easy to create a shader if you are familiar with it.

First, create 2 `.glsl` files. One for the vertex shader and another for the fragment shader.

Both files must contain the version that is written as follows:

```glsl
#version 330 core
```

And a `main` function:

```glsl
void main()
{

}
```