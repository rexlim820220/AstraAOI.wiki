我目前還有兩個錯誤，分別在`D:\TestCsharpMotion\TestCsharpMotion\Program.cs`:

```
using SharedLibraries.Core.Data;
using System;
using System.Threading.Tasks;

namespace TestCsharpMotion
{
    public class SensorManager
    {
        private readonly IOManager _ioManager;
        private readonly string _identifier;

        public SensorManager(string identifier, IOManager ioManager)
        {
            _identifier = identifier ?? throw new ArgumentNullException(nameof(identifier));
            _ioManager = ioManager ?? throw new ArgumentNullException(nameof(ioManager));
        }

        public async Task<bool> CheckSensorAsync(string sensorName)
        {
            return await _ioManager.HasItemAtPositionAsync(sensorName);
        }

        public async Task<ErrorCode> TriggerCameraAsync()
        {
            // 模擬相機拍照，實際中應呼叫 SharedLibraries.Vision
            await Task.Delay(500); // 模擬拍照時間
            Console.WriteLine($"Camera triggered for {_identifier}");
            return ErrorCode.Success;
        }
    }
}
```

請幫我修正這些錯誤，並且生成對應的git comment。