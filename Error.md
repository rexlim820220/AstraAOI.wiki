在你降低對 Basler 型別的耦合、提升可測試性後，我的編輯器示警了以下的錯誤:


```
// BaslerAdapter.cs
using Basler.Pylon;
using System.Drawing.Imaging;

namespace AstraAOI.CameraControl
{
    public class BaslerAdapter : ICameraController // 錯誤:CS0535 'BaslerAdapter' 未實作介面成員 'IDisposable.Dispose()'
    // 錯誤:CS0535 'BaslerAdapter' 未實作介面成員 'ICameraController.IsOpen'
    // 錯誤:CS0535 'BaslerAdapter' 未實作介面成員 'ICameraController.GrabOne(int)'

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
                    //Bitmap bitmap = new Bitmap(result.Width, result.Height, PixelFormat.Format24bppRgb);
                    //bitmap.Save(savePath);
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