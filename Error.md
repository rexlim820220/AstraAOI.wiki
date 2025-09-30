我目前還有兩個錯誤，分別在`D:\TestCsharpMotion\TestCsharpMotion\Program.cs`:

```
# D:\TestCsharpMotion\TestCsharpMotion\Program.cs
namespace TestCsharpMotion
{
    static class Program
    {
        [STAThread]
        static void Main(string[] args)
        {
            Application.EnableVisualStyles();
            Application.SetCompatibleTextRenderingDefault(false);
            Application.Run(new Assem_Form()); // 未提供任何可對應到 'Assem_Form.Assem_Form(IOManager, ArmController, SensorManager)' 之必要型式參數 'ioManager' 的引數
        }
    }
}
```

和`D:\TestCsharpMotion\TestCsharpMotion\StateMachine.cs`內

```
# D:\TestCsharpMotion\TestCsharpMotion\StateMachine.cs
namespace TestCsharpMotion
{
    public class StateMachine
    {
        public async Task RunAsync(CancellationToken cancellationToken)
        {
            try
            {
                while (!cancellationToken.IsCancellationRequested)
                {
                    switch (_currentState)
                    {
                        case MotionState.TakePhotoAtB:
                            var photoResult = await _sensorManager.TriggerCameraAsync(); //'SensorManager' 未包含 'TriggerCameraAsync' 的定義，也找不到可接受類型 'SensorManager' 第一個引數的可存取擴充方法 'TriggerCameraAsync'

                            if (photoResult != ErrorCode.Success)
                            {
                                _logCallback($"Failed to take photo: {ErrorMessage.GetErrorMessage(photoResult)}");
                                _currentState = MotionState.WaitForObjectAtA;
                                break;
                            }
                            _logCallback("Photo taken at Position B");
                            _currentState = MotionState.MoveToC;
                            break;
        
    }
}
```

請幫我修正這些錯誤，並且生成對應的git comment。