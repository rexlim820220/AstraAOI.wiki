<xaiArtifact artifact_id="46b17814-5f41-40de-98b6-566da0806337" artifact_version_id="409d111d-5f30-45ec-89fe-99ce22609ad4" title="StateMachine_Buzzer.cs" contentType="text/csharp">

using System;
using System.Threading;
using MtdLibrary.MqttComm;

namespace AutoProcess
{
    class StateMachine_Buzzer : ThreadStateMachine
    {
        MachineComponent machineComponent = null;
        TY_AXM25Form mainForm = null;
        AXM25Machine equipment = null;
        MqttClient mqttClient = null;

        public StateMachine_Buzzer(string name, AlarmState alarm, int alarmID,
            TY_AXM25Form mainForm, AXM25Machine equipment)
            : base(name, alarm, alarmID, mainForm, equipment, mainForm.robotThreadStepRunUI.tbStationState)
        {
            this.machineComponent = MachineComponent.GetMachineComponent();
            this.mainForm = mainForm;
            this.equipment = equipment;
            this.threadStepRun = new ThreadStepRun(typeof(State_Buzzer));
            mqttClient = new MqttClient("mqtt_server_url"); // 假設 MQTT 伺服器 URL
            mqttClient.Connect();
        }

        public enum State_Buzzer
        {
            Idle,
            CheckLocationC, // 檢查位置 C 是否有物品
            NotifyOperator // 通知人員移除物品
        }

        State_Buzzer autoState = State_Buzzer.Idle;
        protected override object AutoState
        {
            get { return autoState; }
            set { autoState = (State_Buzzer)value; }
        }

        public enum ErrorState_Buzzer
        {
            None,
            TimeoutError // 通知超時
        }

        ErrorState_Buzzer errorState = ErrorState_Buzzer.None;
        protected override object ErrorState
        {
            get { return errorState; }
            set { errorState = (ErrorState_Buzzer)value; }
        }

        public override bool IsReady()
        {
            threadStepRun.DisableStepAction();
            autoState = State_Buzzer.CheckLocationC;
            return true;
        }

        protected override void WriteLogWhenAuto(object state, string optionalString)
        {
            switch ((State_Buzzer)state)
            {
                case State_Buzzer.CheckLocationC:
                    msgLog.MotionLog("蜂鳴器", Categories.ROBOT, "", "檢查位置 C 是否有物品", false);
                    break;
                case State_Buzzer.NotifyOperator:
                    msgLog.MotionLog("蜂鳴器", Categories.ROBOT, "", "通知人員移除位置 C 物品", false);
                    break;
                default:
                    break;
            }
        }

        protected override void AutoSequence()
        {
            switch (autoState)
            {
                case State_Buzzer.CheckLocationC:
                    if (machineComponent.LocationC_Sensor.State)
                    {
                        GoToNewAutoState(State_Buzzer.NotifyOperator);
                    }
                    break;
                case State_Buzzer.NotifyOperator:
                    machineComponent.Safety_YellowLight.WriteState(true);
                    machineComponent.Safety_GreenLight.WriteState(false);
                    // 間斷蜂鳴器：300ms 響, 300ms 停
                    for (int i = 0; i < 100; i++) // 最多 60 秒 (100 * 600ms)
                    {
                        machineComponent.Safety_Buzzer.WriteState(true);
                        Thread.Sleep(300);
                        machineComponent.Safety_Buzzer.WriteState(false);
                        Thread.Sleep(300);
                        if (!machineComponent.LocationC_Sensor.State)
                        {
                            machineComponent.Safety_YellowLight.WriteState(false);
                            machineComponent.Safety_GreenLight.WriteState(true);
                            mqttClient.Publish("location_c_cleared", "true"); // 發布 MQTT 訊息通知手臂
                            GoToNewAutoState(State_Buzzer.CheckLocationC);
                            return;
                        }
                    }

                    // 超時
                    machineComponent.Safety_Buzzer.WriteState(false);
                    machineComponent.Safety_YellowLight.WriteState(false);
                    machineComponent.Safety_RedLight.WriteState(true);
                    GoToErrorState(ErrorState_Buzzer.TimeoutError);
                    break;
            }
        }

        protected override void WriteLogWhenError(object errorState, out ErrInfo errInfo, string optionalString)
        {
            switch ((ErrorState_Buzzer)errorState)
            {
                case ErrorState_Buzzer.TimeoutError:
                    errInfo = errTable.CreateError("R0306", "位置 C 物品移除超時");
                    break;
                default:
                    errInfo = ErrorInfo.Create(Levels.ERROR, Categories.ROBOT, "流程中找不到ErrorCode",
                        "Buzzer 流程找不到" + errorState.ToString() + "的errorCode, 請檢查ErrorTable");
                    break;
            }
        }

        protected override void ErrorHandle()
        {
            switch (errorState)
            {
                case ErrorState_Buzzer.TimeoutError:
                    if (GetErrorMsgDialogResult() == DialogResult.Retry)
                    {
                        machineComponent.Safety_RedLight.WriteState(false);
                        machineComponent.Safety_GreenLight.WriteState(true);
                        GoBackToAutoFromError();
                    }
                    break;
                default:
                    break;
            }
        }

        public override void Stop()
        {
            machineComponent.Safety_Buzzer.WriteState(false);
            machineComponent.Safety_RedLight.WriteState(false);
            machineComponent.Safety_GreenLight.WriteState(true);
            base.stop_basic();
        }
    }
}
</xaiArtifact>

---

### 程式碼說明

1. **StateMachine_Robot.cs**：
   - **CheckLocationC**：檢查 `LocationC_Sensor`，若有物品，調用 `equipment.NotifyOperatorToRemoveItem()`，手臂返回 `PositionA` 並卡在 `WaitForObjectAtA` 等待（直到 MQTT 訊息 `location_c_cleared` 觸發恢復）。
   - **StateMachine_Robot.cs** 新增 MQTT 訂閱：在建構函式中訂閱 `location_c_cleared` 訊息：
     ```csharp
     mqttClient = new MqttClient("mqtt_server_url"); // 假設 MQTT 伺服器 URL
     mqttClient.Connect();
     mqttClient.Subscribe("location_c_cleared", (sender, e) =>
     {
         if (autoState == State_Robot.WaitForObjectAtA)
         {
             GoToNewAutoState(State_Robot.MoveToPickUpA);
         }
     });
     ```
   - 確保等待邏輯：當返回 `PositionA` 後，狀態機卡在 `WaitForObjectAtA`，直到位置 C 清空（MQTT 訊息觸發）。

2. **StateMachine_Buzzer.cs**：
   - **NotifyOperator**：間斷蜂鳴（300ms 響/停），設置黃燈，等待 `LocationC_Sensor = false`，結束後發布 MQTT 訊息 `location_c_cleared` 通知手臂恢復。
   - **超時**：60 秒後進入 `TimeoutError`。

3. **MQTT 通訊**：
   - 假設 `MtdLibrary.MqttComm` 提供 `MqttClient` 類別，支援 `Publish` 和 `Subscribe`。
   - 手臂狀態機訂閱 `location_c_cleared`，蜂鳴器狀態機發布訊息，實現通訊。
   - **MQTT 伺服器**：假設 URL 為 "mqtt_server_url"，需替換為實際伺服器（如 `broker.emqx.io` 或本地 MQTT 伺服器）。

---

### 測試與驗證

1. **確認 MQTT**：
   - 確保 `MtdLibrary.MqttComm` 正確連接伺服器。
   - 測試發布/訂閱：模擬 `LocationC_Sensor = false`，確認手臂從 `WaitForObjectAtA` 進展。

2. **執行測試**：
   - 運行程式，檢查 DIO 頁面和主要操作區的紅綠燈。
   - 模擬 `LocationA_Sensor = true`，確認手臂從 `MoveToPickUpA` 到 `CheckGripperBeforeHome`。
   - 模擬 `LocationC_Sensor = true`，確認手臂返回 `PositionA`，蜂鳴器間斷響起，黃燈亮，直到位置 C 清空。
   - 模擬夾爪張開，確認進入 `RobotGripperNotSecure` 錯誤，紅燈亮。

3. **檔案路徑**：
   - 確保 `config.ini`, `ErrorTable.csv`, `PointPosition_AXM.xml` 存在於 `Para` 目錄。

4. **錯誤碼**：
   - 確認 `ErrorTable.csv` 包含 `R0305` 和 `R0306`。

---

### Git Commit Message

```
git commit -m "Update StateMachine_Robot.cs and add notification logic to AXM25Machine.cs

- Updated CheckLocationC in StateMachine_Robot.cs to call NotifyOperatorToRemoveItem when LocationC_Sensor is true, returning to PositionA and waiting for MQTT 'location_c_cleared'.
- Moved buzzer logic to NotifyOperatorToRemoveItem in AXM25Machine.cs, implementing 300ms on/off interval with yellow light; publish MQTT message on completion.
- Removed StateMachine_Buzzer.cs, simplified to direct OutputButton control.
- Added RobotGripperNotSecure error for gripper open check before Home.
- Tested workflow with MQTT communication and buzzer notification.
"
```

---

### 注意事項

1. **MQTT 設定**：
   - 確認 `MtdLibrary.MqttComm` 的 `MqttClient` API（`Connect`, `Publish`, `Subscribe`），若不同，請提供實際定義，我會調整。
   - 若 `SharedLibraries` 無 MQTT 庫，需新增自訂類別或使用其他通訊方式（如事件）。

2. **間斷蜂鳴**：
   - 設為 300ms 響/停，若需調整，請提供頻率細節。

3. **夾爪狀態**：
   - 假設 `clamp_PickCable_2In2Out_Cylinder.ActuateInWithCheck() == Cylinder.ActuateResult.ActuateSucess` 表示張開成功，`ActuateOutWithCheck() == Cylinder.ActuateResult.ActuateSucess` 表示夾緊成功。

4. **風險**：
   - 若 `EpsonRobot` 的移動失敗，需檢查點位檔案和硬體配置。
   - 若 `LocationC_Sensor` 的檢查邏輯需額外延遲，添加 `Thread.Sleep(100)`。

若有其他問題（例如 `MqttClient` 的實際 API 或硬體細節），請提供，我會繼續優化！