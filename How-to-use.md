# Reference nuget
## Necessary nuget
I advice you reference my [Veldrid.Maui.Controls latest](https://github.com/xtuzy/Veldrid.Samples/pkgs/nuget/Veldrid.Maui.Controls) in your project, it contain librarys that you must reference :
- [Veldrid 4.9.0-beta4](https://github.com/xtuzy/veldrid.maui/pkgs/nuget/Veldrid) ([Source Code](https://github.com/xtuzy/veldrid.maui/tree/maui))(Official is 4.9.0-beta2)
- [NativeLibraryLoader 1.0.13](https://github.com/xtuzy/nativelibraryloader/pkgs/nuget/NativeLibraryLoader) ([Source Code](https://github.com/xtuzy/nativelibraryloader/tree/maui))(Official is 1.0.12)
- [Veldrid.Utilities 4.9.0-beta3](https://github.com/xtuzy/veldrid.maui/pkgs/nuget/Veldrid.Utilities)(Official is 4.9.0-beta2)

These packages at my Github Packages, so you need add source for install they in Command Line:
```
dotnet nuget add source --username USERNAME  --password GITHUB_TOKEN --store-password-in-clear-text --name github "https://nuget.pkg.github.com/xtuzy/index.json"
```
The detail of installing packages in Github Packages see [working-with-the-nuget-registry](https://docs.github.com/en/packages/working-with-a-github-packages-registry/working-with-the-nuget-registry#authenticating-with-github_token-in-github-actions).

**Note**: These packages have little change compare with [Official Veldrid](https://github.com/mellinoe/veldrid), but use same packages name as [Official Veldrid packages](https://www.nuget.org/packages/Veldrid/4.9.0-beta2#dependencies-body-tab), for cover Official Veldrid packages, my packages latest version number is bigger than Official Veldrid packages. **So, you must use latest Veldrid.Maui.Controls to make sure you are using the correct package.**

## Additional nuget
- For convert shader, you can use [Veldrid.SPIRV 1.0.16](https://github.com/xtuzy/veldrid-spirv/pkgs/nuget/Veldrid.SPIRV)(Official is 1.0.15), but it is big (20m), maybe you need convert shader when build, not at runtime.

- For use models, you can use [AssimpNet](https://www.nuget.org/packages/AssimpNet/4.1.0) for desktop, [AssimpNet.Mobile.Native.Android](https://www.nuget.org/packages/AssimpNet.Mobile.Native.Android) for android, [AssimpNet.Mobile.Native.iOS](https://www.nuget.org/packages/AssimpNet.Mobile.Native.iOS) for ios, but AssimpNet is big, maybe you need another library.

- For use Vulkan backend in iOS, you need reference [Vk 1.0.30](https://github.com/users/xtuzy/packages/nuget/package/Vk) and [Veldrid.VK.iOSNativeAsset 1.3.235](https://github.com/users/xtuzy/packages/nuget/package/Veldrid.VK.iOSNativeAsset)

- (i only publish these packages, need run app to verify) For use Vulkan backend in MacCatalyst, you need reference [Vk 1.0.31](https://github.com/users/xtuzy/packages/nuget/package/Vk) and [Veldrid.VK.MacCatalystNativeAsset 1.3.2311](https://github.com/users/xtuzy/packages/nuget/package/Veldrid.VK.MacCatalystNativeAsset)

# How to use VeldridView 
1. Add [`.UseVeldridView()`](https://github.com/xtuzy/Veldrid.Samples/blob/5bfb090d79844682d8750876ee6c5167f46dded7/MauiSample/Veldrid.Maui.Samples/MauiProgram.cs#L12) to your MauiProgram.cs

2. Create a [Drawable](https://github.com/xtuzy/Veldrid.Samples/blob/5bfb090d79844682d8750876ee6c5167f46dded7/MauiSample/Veldrid.Maui.Samples/GettingStarted.cs#L9)

3. Create VeldridView and [set VeldridView.Drawable property](https://github.com/xtuzy/Veldrid.Samples/blob/5bfb090d79844682d8750876ee6c5167f46dded7/MauiSample/Veldrid.Maui.Samples/MainPage.xaml.cs#L79).

Notice: i advice use a Grid as a container of VeldridView, set size of this Grid, not set size of VeldridView directly.

# How to use Veldrid in [Drawable](https://github.com/xtuzy/Veldrid.Samples/blob/5bfb090d79844682d8750876ee6c5167f46dded7/MauiSample/Veldrid.Maui.Samples/GettingStarted.cs#L9)
VeldridView.Drawable like [GraphicsView.Drawable](https://learn.microsoft.com/en-us/dotnet/maui/user-interface/controls/graphicsview?view=net-maui-7.0), but type is BaseGpuDrawable, it provide GraphicsDevice, ResourceFactory, MainSwapchain.
- If you have GPU programming experience, you can learn what are they and how to use they from [veldrid doc](https://veldrid.dev/).
- If you haven't GPU programming experience, first see [learnopengl](https://learnopengl.com/), then see how to realize in veldrid:
  - [LearnOpenGL samples](https://github.com/xtuzy/Veldrid.Samples/tree/master/Veldrid.Maui.Samples/Veldrid.Maui.Samples.Core/LearnOpenGL)

# How to process image/model asset in project
- Preprocess

Considering the low performance when run process raw image, 
Veldrid supply [AssetProcessor](https://github.com/mellinoe/veldrid-samples/tree/master/src/AssetProcessor) to preprocess image. It use ImageSharp to preprocess image to mipmap.

- Store

I advice you create net6.0 project to store assets(have preprocessed) in a folder, you can set these assets as EmbeddedResource:

```
  <ItemGroup>
    <EmbeddedResource Include="TexturedCube\Assets\**">
    </EmbeddedResource>
  </ItemGroup>
```
you can use [BaseGpuDrawableExtension](https://github.com/xtuzy/Veldrid.Samples/blob/master/Veldrid.Maui.Samples/Veldrid.Maui.Samples.Core/TexturedCube/BaseGpuDrawableExtension.cs) to read them as byte[] or stream.

- Read

We need deserialize assets(have preprocessed) to get texture data, veldrid supply [AssetPrimitives](https://github.com/xtuzy/Veldrid.Samples/tree/master/Veldrid.Maui.Samples/Veldrid.Maui.Controls/AssetPrimitives). you can see [sample](https://github.com/xtuzy/Veldrid.Samples/blob/master/Veldrid.Maui.Samples/Veldrid.Maui.Samples.Core/Instancing/InstancingApplication.cs) how to read they.