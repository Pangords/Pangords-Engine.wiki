**### Loading built-in shaders**
First, you will need to use namespace Shaders.

```c#
using PangordsEngine.Shaders;
```

Next, create a shader. In this case, we are going to create a lit shader (receives lighting and shadows). To get a built-in shader, we will need to use the `ShaderUtilities` class.

```c#
Shader litShader = ShaderUtilities.LitShader();
```

**### Built-in shaders**
There are currently 3 built-in shaders:
* Lit: Receives shadows and lighting.
* Unlit: Receive neither shadows, nor lighting.
* Skybox: Shader used for Skyboxes.


