我遇到以下問題了:

https://pan.baidu.com/s/13yhelnxAN1zEXCnrjal99w?pwd=1111

```
PS D:\astra_aoi\AstraAOI> dotnet restore
  正在判斷要還原的專案...
  所有專案都在最新狀態，可進行還原。
PS D:\astra_aoi\AstraAOI> dotnet build
  正在判斷要還原的專案...
  所有專案都在最新狀態，可進行還原。
D:\astra_aoi\AstraAOI\Program.cs(6,17): error CS0017: 程式已定義了一個以上的進入點。請以 /main 進行編譯，以指定包含進入點的類型。 [D:\astra_aoi\AstraAOI\AstraAOI.csproj]

建置失敗。

D:\astra_aoi\AstraAOI\Program.cs(6,17): error CS0017: 程式已定義了一個以上的進入點。請以 /main 進行編譯，以指定包含進入點的類型。 [D:\astra_aoi\AstraAOI\AstraAOI.csproj]
    0 個警告
    1 個錯誤

經過時間 00:00:04.02
PS D:\astra_aoi\AstraAOI>
```

其中，`D:\astra_aoi\AstraAOI\Program.cs`的內容是:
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

<img width="965" height="500" alt="image" src="https://github.com/user-attachments/assets/6b2041c1-9cc5-4c04-a254-4515e035487e" />
