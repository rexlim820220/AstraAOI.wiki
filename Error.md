
同時，在我的`D:\astra_aoi\AstraAOI\CameraControl\BaslerAdapter.cs`程式中，編輯器出現了以下錯誤:"CS0246	找不到類型或命名空間名稱 'Bitmap' (是否遺漏了 using 指示詞或組件參考?)"

```
// BaslerAdapter.cs
using Basler.Pylon;
using System.Drawing.Imaging;

namespace AstraAOI.CameraControl
{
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
}

```