手臂需要將放在位置A的物品夾起來, 移動到位置B,  相機拍照後, 再移動到位置C, 把物品放下，接著報警請人員拿走位置C上的物品, 重複上述動作直到完成。

```
using SharedLibraries.Core.Data;
using System;
using System.Threading.Tasks;

namespace TestCsharpMotion
{
    public class ArmController
    {
        private readonly IOManager _ioManager;
        private bool _isGripperClosed;

        public ArmController(IOManager ioManager)
        {
            _ioManager = ioManager ?? throw new ArgumentNullException(nameof(ioManager));
            _isGripperClosed = false;
        }

        public async Task<ErrorCode> MoveToPositionAsync(string position)
        {
            // 模擬手臂移動，實際中應呼叫 SharedLibraries.Motion
            await Task.Delay(1000); // 模擬移動時間
            Console.WriteLine($"Moved to {position}");
            return ErrorCode.Success;
        }

        public async Task<ErrorCode> CloseGripperAsync()
        {
            var result = await _ioManager.TriggerAlarmAsync("Gripper"); // 假設 Gripper 是輸出點
            if (result == ErrorCode.Success)
                _isGripperClosed = true;
            return result;
        }

        public async Task<ErrorCode> OpenGripperAsync()
        {
            var result = await _ioManager.TriggerAlarmAsync("Gripper");
            if (result == ErrorCode.Success)
                _isGripperClosed = false;
            return result;
        }

        public bool IsGripperClosed => _isGripperClosed;
    }
}
```