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
