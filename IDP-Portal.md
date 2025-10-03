```
using System;
using System.Threading;
using AutoProcess;

namespace TestCsharpMotion
{
    public class SimpleArmMachine : StateMachine
    {
        private readonly SimpleIOManager _ioManager;
        private readonly SimpleCamera _camera;
        private bool _running;

        public string GripperStatus { get; private set; } = "Unknown";
        public event EventHandler<StateChangeEventArgs> StateChanged;

        public SimpleArmMachine(SimpleIOManager ioManager, SimpleCamera camera)
        {
            _ioManager = ioManager;
            _camera = camera;
        }

        public override void Start()
        {
            _running = true;
            new Thread(() =>
            {
                while (_running)
                {
                    if (_ioManager.GetInputStatus("Safety_EmergencyStop") || _ioManager.GetInputStatus("Safety_DoorSensor"))
                    {
                        StateChanged?.Invoke(this, new StateChangeEventArgs("Safety triggered, stopping"));
                        break;
                    }

                    if (_ioManager.GetInputStatus("Upper_In_Sensor"))
                    {
                        StateChanged?.Invoke(this, new StateChangeEventArgs("Picking at A"));
                        _ioManager.SetOutputStatus("Gripper", true);
                        GripperStatus = "Closed";
                        Thread.Sleep(1000);

                        StateChanged?.Invoke(this, new StateChangeEventArgs("Moving to B"));
                        Thread.Sleep(1000);

                        StateChanged?.Invoke(this, new StateChangeEventArgs("Capturing photo"));
                        _camera.Capture();
                        Thread.Sleep(1000);

                        StateChanged?.Invoke(this, new StateChangeEventArgs("Moving to C"));
                        Thread.Sleep(1000);

                        StateChanged?.Invoke(this, new StateChangeEventArgs("Placing at C"));
                        _ioManager.SetOutputStatus("Gripper", false);
                        GripperStatus = "Open";
                        _ioManager.SetOutputStatus("Safety_Buzzer", true);
                        Thread.Sleep(500);
                        _ioManager.SetOutputStatus("Safety_Buzzer", false);
                    }
                    Thread.Sleep(100);
                }
            }).Start();
        }

        public override void Stop()
        {
            _running = false;
            _ioManager.SetOutputStatus("Gripper", false);
            _ioManager.SetOutputStatus("Safety_Buzzer", false);
            GripperStatus = "Open";
            StateChanged?.Invoke(this, new StateChangeEventArgs("Process stopped"));
        }
    }

    public class StateChangeEventArgs : EventArgs
    {
        public string Message { get; }
        public StateChangeEventArgs(string message) => Message = message;
    }
}
```