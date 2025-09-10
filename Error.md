我成功執行了建置，但在透過`dotnet run`執行專案時遇到了以下的錯誤:

```
PS D:\astra_aoi\AstraAOI> dotnet run
Unhandled exception. System.Runtime.InteropServices.SEHException (0x80004005): External component has thrown an exception.
   at Pylon.CDeviceInfo.{ctor}(CDeviceInfo*)
   at Basler.Pylon.Camera..ctor()
   at Program.Main() in D:\astra_aoi\AstraAOI\Program.cs:line 8
```

其中，D:\astra_aoi\AstraAOI\Program.cs的內容如下:
```
using Basler.Pylon;
using AstraAOI.CameraControl;

class Program
{
    static void Main()
    {
        Camera camera = new Camera();
        camera.Open();
        camera.Parameters[PLCameraInstance.MaxNumBuffer].SetValue(5);
        camera.StreamGrabber.Start(1, GrabStrategy.OneByOne, GrabLoop.ProvidedByStreamGrabber);

        IGrabResult result = camera.StreamGrabber.RetrieveResult(5000, TimeoutHandling.ThrowException);
        if (result.GrabSucceeded)
        {
            Console.WriteLine($"Image Size: {result.Width} x {result.Height}");
        }

        result.Dispose();
        camera.Close();
    }
}

```
---

## 📝 建議的 Git commit 訊息

```plaintext
refactor(project): restructure AstraAOI into modular subfolders

- Moved CameraControl into AstraAOI/CameraControl/
- Updated .csproj Compile paths to reflect new structure
- Verified namespace consistency and build integrity
- Prepared for future modules: ImageProcessing, DefectDetection, UI, etc.
```

---

如果你想，我可以幫你設計一份 `Directory.Build.props`，讓你在多模組架構下統一設定 `TargetFramework`、`Nullable`、`ImplicitUsings` 等屬性，讓每個模組都能無縫編譯。要不要來一波？