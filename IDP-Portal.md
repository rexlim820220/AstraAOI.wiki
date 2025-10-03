```
using System;
using System.Threading;
using AutoProcess;
using MtdFramework;
using System.Windows.Forms;
using IO;

namespace TestCsharpMotion
{
    public class SimpleArmMachine : ThreadStateMachine
    {
        private readonly MachineComponent _ioManager;
        private readonly SimpleCamera _camera;
        private readonly Assem_Form _mainForm;
        private bool _running;

        public string GripperStatus { get; private set; } = "Unknown";
        public event EventHandler<StateChangeEventArgs> StateChanged;

        public enum State_Arm
        {
            Idle,
            WaitForObjectAtA,
            PickObject,
            MoveToB,
            CapturePhoto,
            MoveToC,
            PlaceObject,
            ActivateBuzzer
        }

        private State_Arm _autoState = State_Arm.Idle;
        protected override object AutoState
        {
            get => _autoState;
            set => _autoState = (State_Arm)value;
        }

        public enum ErrorState_Arm
        {
            None,
            SafetyTriggered,
            GripperError
        }

        private ErrorState_Arm _errorState = ErrorState_Arm.None;
        protected override object ErrorState
        {
            get => _errorState;
            set => _errorState = (ErrorState_Arm)value;
        }

        public SimpleArmMachine(string name, AlarmState alarm, int alarmID, Assem_Form mainForm, MtdEquipmentBaseInterface equipment, MachineComponent ioManager, SimpleCamera camera)
            : base(name, alarm, alarmID, mainForm, equipment, null)
        {
            _ioManager = ioManager;
            _camera = camera;
            _mainForm = mainForm;
            threadStepRun = new ThreadStepRun(typeof(State_Arm));
        }

        public override bool IsReady()
        {
            if (_ioManager.GetInputStatus("Safety_EmergencyStop") || _ioManager.GetInputStatus("Safety_DoorSensor"))
            {
                ShowMessegeBoxForResetError("安全門或急停觸發");
                return false;
            }
            if (!_ioManager.GetOutputStatus("Gripper"))
            {
                _ioManager.GetOutput("Gripper").WriteState(false);
                GripperStatus = "Open";
            }
            _ioManager.GetOutput("Safety_Buzzer").WriteState(false);
            _autoState = State_Arm.WaitForObjectAtA;
            return true;
        }

        protected override void WriteLogWhenAuto(object state, string optionalString)
        {
            switch ((State_Arm)state)
            {
                case State_Arm.WaitForObjectAtA:
                    msgLog.MotionLog("手臂", Categories.ROBOT, "", "等待位置 A 物品", false);
                    break;
                case State_Arm.PickObject:
                    msgLog.MotionLog("手臂", Categories.ROBOT, "", "在位置 A 夾取", false);
                    break;
                case State_Arm.MoveToB:
                    msgLog.MotionLog("手臂", Categories.ROBOT, "", "移動至位置 B", false);
                    break;
                case State_Arm.CapturePhoto:
                    msgLog.MotionLog("手臂", Categories.ROBOT, "", "拍照", false);
                    break;
                case State_Arm.MoveToC:
                    msgLog.MotionLog("手臂", Categories.ROBOT, "", "移動至位置 C", false);
                    break;
                case State_Arm.PlaceObject:
                    msgLog.MotionLog("手臂", Categories.ROBOT, "", "在位置 C 放置", false);
                    break;
                case State_Arm.ActivateBuzzer:
                    msgLog.MotionLog("手臂", Categories.ROBOT, "", "啟動報警器", false);
                    break;
            }
            StateChanged?.Invoke(this, new StateChangeEventArgs(((State_Arm)state).ToString()));
        }

        protected override void AutoSequence()
        {
            switch (_autoState)
            {
                case State_Arm.Idle:
                    break;
                case State_Arm.WaitForObjectAtA:
                    if (_ioManager.GetInputStatus("Upper_In_Sensor"))
                    {
                        GoToNewAutoState(State_Arm.PickObject);
                    }
                    break;
                case State_Arm.PickObject:
                    if (_ioManager.GetInputStatus("Safety_EmergencyStop") || _ioManager.GetInputStatus("Safety_DoorSensor"))
                    {
                        GoToErrorState(ErrorState_Arm.SafetyTriggered);
                        break;
                    }
                    _ioManager.GetOutput("Gripper").WriteState(true);
                    GripperStatus = "Closed";
                    Thread.Sleep(500);
                    GoToNewAutoState(State_Arm.MoveToB);
                    break;
                case State_Arm.MoveToB:
                    if (_ioManager.GetInputStatus("Safety_EmergencyStop") || _ioManager.GetInputStatus("Safety_DoorSensor"))
                    {
                        GoToErrorState(ErrorState_Arm.SafetyTriggered);
                        break;
                    }
                    Thread.Sleep(1000);
                    GoToNewAutoState(State_Arm.CapturePhoto);
                    break;
                case State_Arm.CapturePhoto:
                    _camera.Capture();
                    Thread.Sleep(500);
                    GoToNewAutoState(State_Arm.MoveToC);
                    break;
                case State_Arm.MoveToC:
                    if (_ioManager.GetInputStatus("Safety_EmergencyStop") || _ioManager.GetInputStatus("Safety_DoorSensor"))
                    {
                        GoToErrorState(ErrorState_Arm.SafetyTriggered);
                        break;
                    }
                    Thread.Sleep(1000);
                    GoToNewAutoState(State_Arm.PlaceObject);
                    break;
                case State_Arm.PlaceObject:
                    _ioManager.GetOutput("Gripper").WriteState(false);
                    GripperStatus = "Open";
                    Thread.Sleep(500);
                    GoToNewAutoState(State_Arm.ActivateBuzzer);
                    break;
                case State_Arm.ActivateBuzzer:
                    _ioManager.GetOutput("Safety_Buzzer").WriteState(true);
                    Thread.Sleep(500);
                    _ioManager.GetOutput("Safety_Buzzer").WriteState(false);
                    GoToNewAutoState(State_Arm.WaitForObjectAtA);
                    break;
            }
        }

        protected override void WriteLogWhenError(object errorState, out ErrInfo errInfo, string optionalString)
        {
            switch ((ErrorState_Arm)errorState)
            {
                case ErrorState_Arm.SafetyTriggered:
                    errInfo = errTable.CreateError("A0001", "安全門或急停觸發");
                    break;
                case ErrorState_Arm.GripperError:
                    errInfo = errTable.CreateError("A0002", "夾爪操作異常");
                    break;
                default:
                    errInfo = ErrorInfo.Create(Levels.ERROR, Categories.ROBOT, "未知錯誤", $"找不到 {errorState} 的錯誤碼");
                    break;
            }
        }

        protected override void ErrorHandle()
        {
            switch (_errorState)
            {
                case ErrorState_Arm.SafetyTriggered:
                case ErrorState_Arm.GripperError:
                    if (GetErrorMsgDialogResult() == DialogResult.Retry)
                        GoBackToAutoFromError();
                    break;
            }
        }

        public override void Stop()
        {
            _running = false;
            _ioManager.GetOutput("Gripper").WriteState(false);
            _ioManager.GetOutput("Safety_Buzzer").WriteState(false);
            GripperStatus = "Open";
            _autoState = State_Arm.Idle;
            StateChanged?.Invoke(this, new StateChangeEventArgs("Process stopped"));
            base.stop_basic();
        }
    }

    public class StateChangeEventArgs : EventArgs
    {
        public string Message { get; }
        public StateChangeEventArgs(string message) => Message = message;
    }
}
```