拖您的福，我已經成功模擬相機，也已被 SDK 掃到，但尚未啟動影像串流或未配置正確的模擬輸出源

我發現錯誤會一直在以下這一行觸發:
```
        public Bitmap GrabOne(int timeoutMs = 5000)
        {
            if (_camera == null || !_camera.IsOpen)
                throw new InvalidOperationException("Camera is not open.");

            using IGrabResult result = _camera.StreamGrabber.RetrieveResult(timeoutMs, TimeoutHandling.ThrowException);
            if (!result.GrabSucceeded)  // System.NullReferenceException: 'Object reference not set to an instance of an object.'
            {
                throw new Exception("Grab failed.");

            }
```

明明我都有正常設定並且啟動Basler Pylon了，為什麼還會這樣?