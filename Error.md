```
using SharedLibraries.Core.Data;
using System;
using System.Threading;
using System.Threading.Tasks;

namespace TestCsharpMotion
{
    public enum MotionState
    {
        WaitForObjectAtA,
        PickFromA,
        MoveToB,
        TakePhotoAtB,
        MoveToC,
        PlaceAtC,
        AlertAndWaitClear
    }

    public class StateMachine
    {
        private MotionState _currentState = MotionState.WaitForObjectAtA;
        private readonly IOManager _ioManager;
        private readonly ArmController _armController;
        private readonly SensorManager _sensorManager;
        private readonly Action<string> _logCallback;

        public StateMachine(IOManager ioManager, ArmController armController, SensorManager sensorManager, Action<string> logCallback = null)
        {
            _ioManager = ioManager ?? throw new ArgumentNullException(nameof(ioManager));
            _armController = armController ?? throw new ArgumentNullException(nameof(armController));
            _sensorManager = sensorManager ?? throw new ArgumentNullException(nameof(sensorManager));
            _logCallback = logCallback ?? (msg => Console.WriteLine(msg));
        }

        public MotionState CurrentState => _currentState;

        public async Task RunAsync(CancellationToken cancellationToken)
        {
            try
            {
                while (!cancellationToken.IsCancellationRequested)
                {
                    // 檢查安全狀態
                    if (await _ioManager.HasItemAtPositionAsync("Safety_EmergencyStop"))
                    {
                        _logCallback("Emergency Stop triggered, halting process");
                        _currentState = MotionState.WaitForObjectAtA;
                        break;
                    }
                    if (await _ioManager.HasItemAtPositionAsync("Safety_DoorSensor"))
                    {
                        _logCallback("Safety Door opened, halting process");
                        _currentState = MotionState.WaitForObjectAtA;
                        break;
                    }

                    switch (_currentState)
                    {
                        case MotionState.WaitForObjectAtA:
                            if (await _ioManager.HasItemAtPositionAsync("Upper_In_Sensor"))
                            {
                                _logCallback("Item detected at Position A");
                                _currentState = MotionState.PickFromA;
                            }
                            else
                            {
                                _logCallback("No item at Position A, waiting...");
                                await Task.Delay(1000, cancellationToken);
                            }
                            break;

                        case MotionState.PickFromA:
                            var pickResult = await _armController.CloseGripperAsync();
                            if (pickResult != ErrorCode.Success)
                            {
                                _logCallback($"Failed to pick from A: {ErrorMessage.GetErrorMessage(pickResult)}");
                                _currentState = MotionState.WaitForObjectAtA;
                                break;
                            }
                            _logCallback("Picked item from A");
                            _currentState = MotionState.MoveToB;
                            break;

                        case MotionState.MoveToB:
                            var moveToBResult = await _armController.MoveToPositionAsync("PositionB");
                            if (moveToBResult != ErrorCode.Success)
                            {
                                _logCallback($"Failed to move to B: {ErrorMessage.GetErrorMessage(moveToBResult)}");
                                _currentState = MotionState.WaitForObjectAtA;
                                break;
                            }
                            _logCallback("Moved to Position B");
                            _currentState = MotionState.TakePhotoAtB;
                            break;

                        case MotionState.TakePhotoAtB:
                            var photoResult = await _sensorManager.TriggerCameraAsync();
                            if (photoResult != ErrorCode.Success)
                            {
                                _logCallback($"Failed to take photo: {ErrorMessage.GetErrorMessage(photoResult)}");
                                _currentState = MotionState.WaitForObjectAtA;
                                break;
                            }
                            _logCallback("Photo taken at Position B");
                            _currentState = MotionState.MoveToC;
                            break;

                        case MotionState.MoveToC:
                            var moveToCResult = await _armController.MoveToPositionAsync("PositionC");
                            if (moveToCResult != ErrorCode.Success)
                            {
                                _logCallback($"Failed to move to C: {ErrorMessage.GetErrorMessage(moveToCResult)}");
                                _currentState = MotionState.WaitForObjectAtA;
                                break;
                            }
                            _logCallback("Moved to Position C");
                            _currentState = MotionState.PlaceAtC;
                            break;

                        case MotionState.PlaceAtC:
                            var placeResult = await _armController.OpenGripperAsync();
                            if (placeResult != ErrorCode.Success)
                            {
                                _logCallback($"Failed to place at C: {ErrorMessage.GetErrorMessage(placeResult)}");
                                _currentState = MotionState.WaitForObjectAtA;
                                break;
                            }
                            _logCallback("Placed item at Position C");
                            _currentState = MotionState.AlertAndWaitClear;
                            break;

                        case MotionState.AlertAndWaitClear:
                            var buzzerResult = await _ioManager.TriggerAlarmAsync("Safety_Buzzer");
                            if (buzzerResult != ErrorCode.Success)
                            {
                                _logCallback($"Failed to trigger buzzer: {ErrorMessage.GetErrorMessage(buzzerResult)}");
                                _currentState = MotionState.WaitForObjectAtA;
                                break;
                            }

                            _logCallback("Buzzer triggered, waiting for item removal at Position C");
                            while (await _ioManager.HasItemAtPositionAsync("Upper_Out_Sensor") && !cancellationToken.IsCancellationRequested)
                            {
                                _logCallback("Item still at Position C, waiting...");
                                await Task.Delay(3000, cancellationToken);
                            }
                            _logCallback("Position C cleared, restarting cycle");
                            _currentState = MotionState.WaitForObjectAtA;
                            break;
                    }
                }
            }
            catch (OperationCanceledException)
            {
                _logCallback("State machine stopped");
            }
            catch (Exception ex)
            {
                _logCallback($"Error in state machine: {ex.Message}");
                _currentState = MotionState.WaitForObjectAtA;
            }
        }
    }
}
```