# What is it?
It provide samples show how to use [Veldrid](https://veldrid.dev/) in Maui,macOS,WPF project. 

 *What you can do if you use Veldrid in Maui?*

Veldrid use some same class and method wrap OpenGL, Metal, D3D11, and Vulkan, so you can get consistent experience when operate GPU on different platform. You can use Veldrid to do things that when use GPU better than use CPU in Maui, such as you can create a library like [android-gpuimage](https://github.com/cats-oss/android-gpuimage), or create [cool dynamic background](https://www.shadertoy.com/), or show a 3D model.

# Supported backend in Maui
- iOS backend use Metal(bug)/OpenGLES(bug)/Vulkan, **Vulkan is better**
- Maccatalyst backend (need test Vulkan),
- Android backend use Vulkan/OpenGLES, 
- Windows use D3D11.

 Notice: 
- From [Samples Run Result](https://github.com/xtuzy/Veldrid.Samples/issues/1) to know which backend meets your needs.
- samples not run on Maccatalyst, because samples use Veldrid.SPIRV and Assimp.Net, they not support Maccatalyst.
# Process Shader

We know iOS's Metal use msl(Metal shading language), OpenGL use glsl, D3D11 use hlsl, Vulkan use spirv but it is unreadable. We want write shader only use one language, then convert it to others. We can find some solution:
- convert others to spirv: [glsl&hlsl to spirv](https://github.com/KhronosGroup/glslang), [hlsl to spirv](https://github.com/Microsoft/DirectXShaderCompiler). 
- convert spirv to other: [spirv-cross](https://github.com/KhronosGroup/SPIRV-Cross)
- [ShaderConductor](https://github.com/microsoft/ShaderConductor), [naga](https://github.com/gfx-rs/naga)
- ......

[Official Veldrid](https://github.com/mellinoe/veldrid-spirv) use [shaderc](https://github.com/google/shaderc) convert glsl to spirv, then use spirv-cross to convert spirv to other language. You can create your tool chain according to these opensource library.


# Process model

Official Veldrid use Assimp to load model, dotnet community have c# binding. 
- Desktop have [AssimpNet](https://www.nuget.org/packages/AssimpNet/), 
- Mobile have [AssimpNet.Mobile](https://www.nuget.org/packages/AssimpNet.Mobile/5.0.4-rc4)

[glTF](https://github.com/KhronosGroup/glTF) model you can use:
- [glTF-CSharp-Loader](https://github.com/KhronosGroup/glTF-CSharp-Loader)
- [SharpGLTF](https://github.com/vpenades/SharpGLTF)