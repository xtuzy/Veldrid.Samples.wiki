## Reference nuget
If you use Maui, i advice you reference my Veldrid.Maui.Control in your project, it contain librarys that you must reference :
- [Veldrid.Maui](https://www.nuget.org/packages/Veldrid.Maui/)
- [Veldrid.Maui.NativeLibraryLoader](https://www.nuget.org/packages/Veldrid.Maui.NativeLibraryLoader/)
- [Veldrid.Maui.Utilities](https://www.nuget.org/packages/Veldrid.Maui.Utilities/)

you can create yourself view base on them, or use VeldridView of Veldrid.Maui.Control

## How to use VeldridView 
1. Add [`.UseVeldridView()`](https://github.com/xtuzy/Veldrid.Samples/blob/5bfb090d79844682d8750876ee6c5167f46dded7/MauiSample/Veldrid.Maui.Samples/MauiProgram.cs#L12) to your MauiProgram.cs

2. Create a [Drawable](https://github.com/xtuzy/Veldrid.Samples/blob/5bfb090d79844682d8750876ee6c5167f46dded7/MauiSample/Veldrid.Maui.Samples/GettingStarted.cs#L9)

3. Create VeldridView and [set VeldridView.Drawable property](https://github.com/xtuzy/Veldrid.Samples/blob/5bfb090d79844682d8750876ee6c5167f46dded7/MauiSample/Veldrid.Maui.Samples/MainPage.xaml.cs#L79).

Notice: i advice use a Grid as a container of VeldridView, set size of this Grid, not set size of VeldridView directly.

## How to Create [Drawable](https://github.com/xtuzy/Veldrid.Samples/blob/5bfb090d79844682d8750876ee6c5167f46dded7/MauiSample/Veldrid.Maui.Samples/GettingStarted.cs#L9)
VeldridView.Drawable like [GraphicsView.Drawable](https://learn.microsoft.com/en-us/dotnet/maui/user-interface/controls/graphicsview?view=net-maui-7.0), but type is BaseGpuDrawable, it provide GraphicsDevice, ResourceFactory, MainSwapchain, you can learn how to use them from [veldrid doc](https://veldrid.dev/)