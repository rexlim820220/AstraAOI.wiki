謝謝您的確認。為了避免遺漏，我想進一步確認 A/B/C 三點的完整配置：

    A 點與 C 點： 您提到有 DI Sensor 負責檢測物品有無。我會將這兩個點的感測器加入 IOTable.csv，它們的 LinkType 應為 inputLB_ 或類似的數位輸入類型。

    B 點： 由於您說明 B 點僅用於拍照，且未涉及直接的 I/O 控制，因此它無需加入 IOTable.csv。

請問除了我們剛確認的 A 點和 C 點的物品有無感測器之外，是否還有任何需要加入的數位輸入/輸出點位（DI/DO/壓力/氣缸）？

----


接下來，我要進行第二階段的任務，具體來說是「對應IO物件的底層邏輯至狀態機內」。

在前輩給範本專案根目錄的`AutoProcess`路徑底下，有以下的幾個腳本:

```
AutoProcess
│  ThreadCommunicationControl.cs
│  ThreadCommunicationControl.Designer.cs
│  ThreadCommunicationControl.resx
│  ThreadCommunicationVar.cs
│
└─StateMachine
        StateMachine_Clamp.cs
        StateMachine_Robot.cs
```

茲將`StateMachine_Robot.cs`的內容列舉如下，與之對應的`StateMachine_Clamp.cs`內容也類似:

```
namespace AutoProcess
{
    class StateMachine_Robot : ThreadStateMachine
    {
        ThreadCommunicationVar threadCommunicationVar = null;
        MachineComponent machineComponent = null;
        FloatingMessage windowMsg = null;
        TY_AXM25Form mainForm = null;
        AXM25Machine equipment = null;

        EpsonRobot epsonRobot = null;
        RobotSpeed highRobotSpeed = null;
        RobotSpeed midRobotSpeed = null;
        RobotSpeed slowRobotSpeed = null;
        string errorMsg = "";
        int autoRetryTimes = 0;

        public StateMachine_Robot(string name, AlarmState alarm, int alarmID,
            TY_AXM25Form mainForm, AXM25Machine equipment)
            : base(name, alarm, alarmID, mainForm, equipment, mainForm.robotThreadStepRunUI.tbStationState)
        {
            this.threadCommunicationVar = equipment.threadCommunicationVar;
            this.machineComponent = MachineComponent.GetMachineComponent();
            this.equipment = equipment;
            this.mainForm = mainForm;

            // Robot
            this.epsonRobot = equipment.epsonRobot;
            this.highRobotSpeed = new RobotSpeed(50, 50, 50);
            this.midRobotSpeed = new RobotSpeed(30, 30, 30);
            this.slowRobotSpeed = new RobotSpeed(10, 30, 30);

            threadStepRun = new ThreadStepRun(typeof(State_Robot));
        }

        enum EnumRobotPos
        {
            Home,
            PickUp,
            Pick,
            Wait,
            PlaceUp,
            Place,
            InsertUp,
            Insert,
            Wait1,
        }
        public enum State_Robot
        {
            Idle,
            WaitCableAndClamp,             // 等待排線確認夾爪位置
            MoveToPickPos,                // 移動至取料位 
            Pick,                         // 取料
            MoveUpAfterPick,              // 取料後上升
            MoveToWaitPos,                // 移動至放料等待位
            WaitShellReady,               // 等待機殼到位
            MoveToPlacePos,               // 移動至放料位
            WaitPCB,                      // 等待PCB就位
            Insert,                       // 做插入動作
            Place,                        // 放料
            MoveUpAfterPlace,             // 放料後上升
            MoveToHome,                   // 回手臂原點
        }

        State_Robot autoState = State_Robot.Idle;
        protected override object AutoState
        {
            get { return autoState; }
            set { autoState = (State_Robot)value; }
        }

        public enum ErrorState_Robot
        {
            None,                                                     // 無
            RobotConnectError,                                        // 手臂連線失敗
            RobotControlError,                                        // 手臂控制移動異常
            RobotPickError,                                        // 電爪取料異常
            RobotPlaceError,                                       // 電爪放料異常
        }
        ErrorState_Robot errorState = ErrorState_Robot.None;
        protected override object ErrorState
        {
            get { return errorState; }
            set { errorState = (ErrorState_Robot)value; }
        }

        public override bool IsReady()
        {
            threadStepRun.DisableStepAction();

            // ***** Check Gripper state first *****
            threadCommunicationVar.robotTimes = 0;
            equipment.OnTimesUpdate();
            if (!SafetyGoHome())
            {
                return ShowMessegeBoxForResetError("手臂回Home失敗");
            }

            if (machineComponent.robot_PickCable_2In2Out_Cylinder.ActuateInWithCheck() == Cylinder.ActuateResult.ActuateSucess)
            {
                autoState = State_Robot.WaitCableAndClamp;
            }
            else
                GoToErrorState(ErrorState_Robot.RobotPlaceError);

            return true;
        }

        protected override void WriteLogWhenAuto(object state, string optionalString)
        {
            switch ((State_Robot)state)
            {
                case State_Robot.WaitCableAndClamp:
                    msgLog.MotionLog("機械手臂", Categories.ROBOT, "", "等待排線入料", false);
                    break;
                case State_Robot.MoveToPickPos:
                    msgLog.MotionLog("機器手臂", Categories.ROBOT, "", "移動至取料位", false);
                    break;
                case State_Robot.Pick:
                    msgLog.MotionLog("機器手臂", Categories.ROBOT, "", "手臂取軟排", false);
                    break;
                case State_Robot.MoveUpAfterPick:
                    msgLog.MotionLog("機器手臂", Categories.ROBOT, "", "取料完成向上移動", false);
                    break;
                case State_Robot.MoveToWaitPos:
                    msgLog.MotionLog("機器手臂", Categories.ROBOT, "", "移動至放料等待位", false);
                    break;
                case State_Robot.WaitShellReady:
                    msgLog.MotionLog("機器手臂", Categories.ROBOT, "", "等待機殼就位", false);
                    break;
                case State_Robot.MoveToPlacePos:
                    msgLog.MotionLog("機器手臂", Categories.ROBOT, "", "移動至放料位", false);
                    break;
                case State_Robot.WaitPCB:
                    msgLog.MotionLog("機器手臂", Categories.ROBOT, "", "等待PCB放置完成", false);
                    break;
                case State_Robot.Insert:
                    msgLog.MotionLog("機器手臂", Categories.ROBOT, "", "執行插線動作", false);
                    break;
                case State_Robot.Place:
                    msgLog.MotionLog("機器手臂", Categories.ROBOT, "", "手臂開夾爪", false);
                    break;
                case State_Robot.MoveUpAfterPlace:
                    msgLog.MotionLog("機器手臂", Categories.ROBOT, "", "放料完成向上移動", false);
                    break;
                case State_Robot.MoveToHome:
                    msgLog.MotionLog("機器手臂", Categories.ROBOT, "", "回Home點", false);
                    break;
                default:
                    break;
            }
        }

        protected override void AutoSequence()
        {
            autoRetryTimes = mainForm.autoRetryTimes;
            switch (autoState)
            {
                case State_Robot.Idle:
                    break;
                case State_Robot.MoveToPickPos:
                    if (!epsonRobot.Fcn04_MoveToPoint(highRobotSpeed, EpsonRobot.MoveMode.Go, (int)EnumRobotPos.PickUp, 0.0).IsSuccess ||
                        !epsonRobot.Fcn04_MoveToPoint(slowRobotSpeed, EpsonRobot.MoveMode.Move, (int)EnumRobotPos.Pick, 0.0).IsSuccess)
                        GoToErrorState(ErrorState_Robot.RobotControlError);
                    else
                        GoToNewAutoState(State_Robot.Pick);
                    break;
                case State_Robot.Pick:
                    if (machineComponent.robot_PickCable_2In2Out_Cylinder.ActuateOutWithCheck() == Cylinder.ActuateResult.ActuateSucess)
                    {
                        Thread.Sleep(500);
                        GoToNewAutoState(State_Robot.MoveUpAfterPick);
                    }
                    else
                        GoToErrorState(ErrorState_Robot.RobotPickError);
                    break;
                case State_Robot.MoveUpAfterPick:
                    if (epsonRobot.Fcn04_MoveToPoint(slowRobotSpeed, EpsonRobot.MoveMode.Move, (int)EnumRobotPos.PickUp, 0.0).IsSuccess)
                    {
                        GoToNewAutoState(State_Robot.MoveToWaitPos);
                    }
                    else
                    {
                        GoToErrorState(ErrorState_Robot.RobotControlError);
                    }
                    break;
                case State_Robot.MoveToWaitPos:
                    int[] pointList = new int[] { (int)EnumRobotPos.Wait1, (int)EnumRobotPos.Wait };
                    EpsonRobot.MoveMode[] moveArr = new EpsonRobot.MoveMode[] { EpsonRobot.MoveMode.Go, EpsonRobot.MoveMode.Go };
                    RobotPosition offset = new RobotPosition();

                    if (epsonRobot.Fcn05_MoveToPointCP(highRobotSpeed, moveArr, pointList, offset, 0.0).IsSuccess)
                    {
                        GoToNewAutoState(State_Robot.WaitShellReady);
                    }
                    else
                    {
                        GoToErrorState(ErrorState_Robot.RobotControlError);
                    }
                    break;
                case State_Robot.MoveToPlacePos:
                    if (!epsonRobot.Fcn04_MoveToPoint(highRobotSpeed, EpsonRobot.MoveMode.Go, (int)EnumRobotPos.PlaceUp, 0.0).IsSuccess||
                        !epsonRobot.Fcn04_MoveToPoint(slowRobotSpeed, EpsonRobot.MoveMode.Move, (int)EnumRobotPos.Place, 0.0).IsSuccess)
                    {
                        GoToErrorState(ErrorState_Robot.RobotControlError);
                    }
                    break;
                case State_Robot.Insert:
                    if (!epsonRobot.Fcn04_MoveToPoint(slowRobotSpeed, EpsonRobot.MoveMode.Move, (int)EnumRobotPos.InsertUp, 0.0).IsSuccess||
                        !epsonRobot.Fcn04_MoveToPoint(slowRobotSpeed, EpsonRobot.MoveMode.Go, (int)EnumRobotPos.Insert, 0.0).IsSuccess)
                    {
                        GoToErrorState(ErrorState_Robot.RobotControlError);
                    }
                    else
                    {
                        GoToNewAutoState(State_Robot.Place);
                    }
                    break;
                case State_Robot.Place:
                    if (machineComponent.robot_PickCable_2In2Out_Cylinder.ActuateInWithCheck() == Cylinder.ActuateResult.ActuateSucess)
                    {
                        Thread.Sleep(500);
                        GoToNewAutoState(State_Robot.MoveUpAfterPlace);
                    }
                    else
                        GoToErrorState(ErrorState_Robot.RobotPlaceError);
                    break;
                case State_Robot.MoveUpAfterPlace:
                    if (epsonRobot.Fcn04_MoveToPoint(slowRobotSpeed, EpsonRobot.MoveMode.Go, (int)EnumRobotPos.InsertUp, 0.0).IsSuccess)
                    {
                        GoToNewAutoState(State_Robot.MoveToHome);
                    }
                    else
                    {
                        GoToErrorState(ErrorState_Robot.RobotControlError);
                    }
                    break;
                case State_Robot.MoveToHome:
                    GoToErrorState(ErrorState_Robot.RobotControlError);
                    break;
            }
        }

        protected override void WriteLogWhenError(object errorState, out ErrInfo errInfo, string optionalString)
        {
            switch ((ErrorState_Robot)errorState)
            {
                case ErrorState_Robot.RobotConnectError:
                    errInfo = errTable.CreateError("R0301");
                    break;
                case ErrorState_Robot.RobotControlError:
                    errInfo = errTable.CreateError("R0302");
                    break;
                case ErrorState_Robot.RobotPickError:
                    errInfo = errTable.CreateError("C0301", errorMsg);
                    break;
                case ErrorState_Robot.RobotPlaceError:
                    errInfo = errTable.CreateError("C0302", errorMsg);
                    break;

                default:
                    errInfo = ErrorInfo.Create(Levels.ERROR, Categories.ROBOT, "流程中找不到ErrorCode",
                        "Robot 流程找不到" + errorState.ToString() + "的errorCode, 請檢查ErrorTable");
                    break;
            }
        }

        protected override void ErrorHandle()
        {
            switch (errorState)
            {
                case ErrorState_Robot.RobotConnectError:
                    if (GetErrorMsgDialogResult() == DialogResult.Retry)
                        GoBackToAutoFromError();
                    break;
                case ErrorState_Robot.RobotControlError:
                    if (GetErrorMsgDialogResult() == DialogResult.Retry)
                        GoBackToAutoFromError();
                    break;
                case ErrorState_Robot.RobotPickError:
                    if (GetErrorMsgDialogResult() == DialogResult.Retry)
                        GoBackToAutoFromError();
                    break;
                case ErrorState_Robot.RobotPlaceError:
                    if (GetErrorMsgDialogResult() == DialogResult.Retry)
                        GoBackToAutoFromError();
                    break;
                default:
                    break;
            }
        }

        public override void Stop()
        {
            if (windowMsg != null)
            {
                mainFormBase.Invoke((MethodInvoker)delegate
                {
                    windowMsg.Close();
                    windowMsg.Dispose();
                    windowMsg = null;
                });
            }
            base.stop_basic();
        }

        public bool SafetyGoHome()
        {
            RobotPosition currPos = epsonRobot.Position.Clone();
            int safetyIndex = currPos.GetSafePoint(epsonRobot.GetPointList()).PointIndex;
            switch (safetyIndex)
            {
                case (int)EnumRobotPos.Home:
                    if (!epsonRobot.Fcn04_MoveToPoint(slowRobotSpeed, EpsonRobot.MoveMode.Go, (int)EnumRobotPos.Home, 0.0).IsSuccess)
                    {
                        return false;
                    }
                    break;
                case (int)EnumRobotPos.Pick:
                case (int)EnumRobotPos.PickUp:
                    // Check Gripper State Before Move up
                    if (!epsonRobot.Fcn04_MoveToPoint(slowRobotSpeed, EpsonRobot.MoveMode.Move, (int)EnumRobotPos.PickUp, 0.0).IsSuccess)
                    {
                        return false;
                    }
                    if (!epsonRobot.Fcn04_MoveToPoint(midRobotSpeed, EpsonRobot.MoveMode.Go, (int)EnumRobotPos.Home, 0.0).IsSuccess)
                    {
                        return false;
                    }
                    break;
                case (int)EnumRobotPos.Place:
                case (int)EnumRobotPos.PlaceUp:
                    // Check Gripper State Before Move up
                    if (!epsonRobot.Fcn04_MoveToPoint(slowRobotSpeed, EpsonRobot.MoveMode.Move, (int)EnumRobotPos.PlaceUp, 0.0).IsSuccess)
                    {
                        return false;
                    }
                    if (!epsonRobot.Fcn04_MoveToPoint(midRobotSpeed, EpsonRobot.MoveMode.Go, (int)EnumRobotPos.Home, 0.0).IsSuccess)
                    {
                        return false;
                    }
                    break;
                case (int)EnumRobotPos.Insert:
                case (int)EnumRobotPos.InsertUp:
                    if (!epsonRobot.Fcn04_MoveToPoint(slowRobotSpeed, EpsonRobot.MoveMode.Move, (int)EnumRobotPos.InsertUp, 0.0).IsSuccess)
                    {
                        return false;
                    }
                    if (!epsonRobot.Fcn04_MoveToPoint(midRobotSpeed, EpsonRobot.MoveMode.Go, (int)EnumRobotPos.Home, 0.0).IsSuccess)
                    {
                        return false;
                    }
                    break;
                case (int)EnumRobotPos.Wait:
                case (int)EnumRobotPos.Wait1:
                    if (!epsonRobot.Fcn04_MoveToPoint(midRobotSpeed, EpsonRobot.MoveMode.Go, (int)EnumRobotPos.Home, 0.0).IsSuccess)
                    {
                        return false;
                    }
                    break;
            }
            return true;
        }
    }
}
```

如果我的理解沒有錯誤，我注意到這隻程式似乎有定義「手臂在不同位置要做的事情」。我要如何根據我們的目標重新設計這些階段(將放在位置A的物品夾起來, 移動到位置B,  相機拍照後, 再移動到位置C, 把物品放下。接著報警請人員拿走位置C上的物品)，並移除不會用到的部分?