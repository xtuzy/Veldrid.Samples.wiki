# What is it?
It provide samples show how to use [Veldrid](https://veldrid.dev/) in Maui project. Veldrid not is a game engine, but you can create game engine base on it (very very hard, i don't advice). What you can do if you use Veldrid in Maui? You can do something that use GPU better than use CPU, such as you can create a library like [android-gpuimage](https://github.com/cats-oss/android-gpuimage)

# Suggest backend
- iOS backend use Metal,
- Android backend use Vulkan, 
- Windows use D3D11.

# Deal with Shader

We know iOS's Metal use msl(Metal shading language), OpenGL use glsl, D3D11 use hlsl, Vulkan use spirv but it is unreadable. We want write shader only use one language, then convert it to others. We can find some solution:
- convert others to spirv: [glsl&hlsl to spirv](https://github.com/KhronosGroup/glslang), [hlsl to spirv](https://github.com/Microsoft/DirectXShaderCompiler). 
- convert spirv to other: [spirv-cross](https://github.com/KhronosGroup/SPIRV-Cross)
- [ShaderConductor](https://github.com/microsoft/ShaderConductor), [naga](https://github.com/gfx-rs/naga)
- ......

[Official Veldrid](https://github.com/mellinoe/veldrid-spirv) use [shaderc](https://github.com/google/shaderc) convert glsl to spirv, then use spirv-cross to convert spirv to other language. You can create your tool chain according to these opensource library.


# Load model

Official Veldrid use Assimp to load model, dotnet community have c# binding. 
- Desktop have https://www.nuget.org/packages/AssimpNet/, 
- Mobile have
https://www.nuget.org/packages/AssimpNet.Mobile/5.0.4-rc4
