
同時，在我的`D:\astra_aoi\AstraAOI\Program.cs`程式中，編輯器出現了以下錯誤:"CS0246	找不到類型或命名空間名稱 'IGrabResult' (是否遺漏了 using 指示詞或組件參考?)	"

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