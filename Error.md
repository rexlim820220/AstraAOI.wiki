我遇到以下問題了:
```
Compiler Error CS1514
09/15/2021
{ expected

The compiler expected an opening curly brace ({) that was not found.

The following sample generates CS1514:

C#

Copy
// CS1514.cs  
namespace x  
```

其中，`D:\astra_aoi\AstraAOI\CameraControl\BaslerAdapter.cs`的內容是:
```
// BaslerAdapter.cs
using Basler.Pylon;
using System.Drawing.Imaging;

namespace AstraAOI.CameraControl;

public class BaslerAdapter : ICameraController
{
    private Camera? _camera;

    public void Open()
    {
        _camera = new Camera();
        if (_camera != null)
        {
            _camera.Open();
        }
    }

    public void CaptureImage(string savePath)
    {
        if (_camera != null)
        {
            var result = _camera.StreamGrabber.GrabOne(5000);
            if (result.GrabSucceeded)
            {
                Bitmap bitmap = new Bitmap(result.Width, result.Height, PixelFormat.Format24bppRgb);
                bitmap.Save(savePath);
            }
        }
    }

    public void Close()
    {
        if (_camera != null)
        {
            _camera.Close();
        }
    }
}

```

D:\astra_aoi\AstraAOI\AstraAOI.csproj : error  : 無法開啟專案檔。 .NET SDK 的版本 8.0.413 至少需要版本為 17.8.3 的 MSBuild。目前可用的 MSBuild 版本為 16.11.6.22506。請將 global.json 中指定的 .NET SDK 變更為較舊的版本，以符合目前可用的 MSBuild 版本。

