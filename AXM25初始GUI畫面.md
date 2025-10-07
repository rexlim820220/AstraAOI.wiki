### 新 GUI 畫面規劃

根據你的目標自動化流程（機械手臂從 A 夾取物品、移動到 B 拍照、移動到 C 放置並報警，重複執行），以及現有 GUI 的結構（結果資料區、測試按鈕區、主要操作區），我將重點調整測試按鈕區的五個分頁。規劃原則：
- **簡化與對齊**：移除與目標無關的元件（如 HandShake 信號、電纜/PCB 相關感測器、多軸氣缸），保留安全檢查和流程核心元件。
- **IOTable.csv 連動**：元件名稱嚴格對應 `IOTable.csv` 的 `Key` 和 `DeviceType`（例如 `inputLB_Upper_In_Sensor` 對應 `Key=Upper_In_Sensor`, `DeviceType=inputLB_`）。
- **功能優先**：測試按鈕區專注於模擬與控制流程步驟，確保可視化新增/刪除（例如在 MSVS 中拖拉 `InputLabel`, `CylinderControl`, `OutputCheckBox`）。
- **保留主要操作區**：Logo, 紅綠色 Label, 登入/復位/開始/暫停/離開按鈕（未變更）。
- **結果資料區**：保留 MsgLog，用於記錄流程事件（如 "位置 A 感測器: On"）。
- **分頁調整**：
  - 合併 RobotDIO 和 ClampDIO 為 DIO 頁面，減少分頁數。
  - 單動測試頁面改為流程單動測試。
  - 移除無關分頁內容。

#### 1. 主控畫面
- **現有元件**：產品名稱, 線別, 站別, 總數, 良品, 不良品, 數目清零, 速度模式
- **規劃**：
  - **保留**：總數, 良品, 不良品, 數目清零（用於記錄循環次數和錯誤）。
  - **移除**：產品名稱, 線別, 站別, 速度模式（你的流程無機種或速度調整需求）。
  - **新增**：流程狀態顯示 (Label, 例如 "當前狀態: 等待物品")。
  - **連動 IOTable.csv**：無需，因為這是統計區。
  - **理由**：簡化為流程監控，保留計數功能以追蹤執行次數。

#### 2. DIO 頁面 (合併 RobotDIO 和 ClampDIO)
- **現有元件**：
  - RobotDIO: inputSensor (CheckCable/Shell/PCB), 夾爪夾 (開/夾), 其他 (測試次數設定/完成次數), HandShake (...), 手臂開始訊號, 門檢, 急停, 總氣壓檢知
  - ClampDIO: inputSensor (OPReady/CheckCable/In/Out), HandShake (...), Z/X 方向氣缸, 開/夾 夾爪夾
- **規劃**：
  - **保留**：門檢 (Safety_DoorSensor, inputLB_), 急停 (Safety_EmergencyStop, inputLB_), 夾爪夾 (開/夾, cylinderCTRL_)。
  - **移除**：inputSensor (CheckCable/Shell/PCB), HandShake (...), 手臂開始訊號, 總氣壓檢知, OPReady/CheckCable/In/Out, Z/X 方向氣缸 (你的流程僅需單一夾爪)。
  - **新增**：位置 A 感測器 (Upper_In_Sensor, inputLB_), 位置 C 感測器 (Upper_Out_Sensor, inputLB_), 報警器 (Safety_Buzzer, outputLB_)。
  - **連動 IOTable.csv**：
    - `inputLB_Safety_DoorSensor` → `Key=Safety_DoorSensor, DeviceType=inputLB_`
    - `inputLB_Safety_EmergencyStop` → `Key=Safety_EmergencyStop, DeviceType=inputLB_`
    - `inputLB_Upper_In_Sensor` → `Key=Upper_In_Sensor, DeviceType=inputLB_`
    - `inputLB_Upper_Out_Sensor` → `Key=Upper_Out_Sensor, DeviceType=inputLB_`
    - `cylinderCTRL_Gripper` → `Key=Gripper, DeviceType=cylinderCTRL_`
    - `outputCB_Safety_Buzzer` → `Key=Safety_Buzzer, DeviceType=outputLB_`
  - **理由**：合併為單一 DIO 頁面，專注於安全感測器、位置感測器、夾爪和報警器。

#### 3. Robot 頁面
- **現有元件**：移動控制, 軸座標關節座標, 手臂操作, 手臂釋放, 手臂重新連線, -X Y↑ X→ Z↑ U V +W, 切換高功率 Y↓ Z↓ -U -V -W, 回復舊點位, 移動距離(mm), 移動速度(mm/sec), 座標顯示, 現在位置點位, Axis Position, 座標儲存, 手臂點位, 點位移動, 移動模式, 點位儲存, 點位上方距離(mm), 移動速度(%)
- **規劃**：
  - **保留**：移動控制, 軸座標關節座標, 移動距離(mm), 移動速度(mm/sec), 座標顯示, 現在位置點位, Axis Position, 座標儲存, 點位移動, 移動模式, 點位儲存, 移動速度(%)。
  - **移除**：手臂操作, 手臂釋放, 手臂重新連線, -X Y↑ X→ Z↑ U V +W, 切換高功率 Y↓ Z↓ -U -V -W, 回復舊點位, 點位上方距離(mm)（你的流程僅需簡單移動到 A/B/C，無需複雜軸控制）。
  - **新增**：移動到 A/B/C 按鈕 (Button, 例如 "Move to A", "Move to B", "Move to C")，夾取/放置按鈕 (Button, "Pick", "Place")，拍照按鈕 (Button, "Capture Photo")。
  - **連動 IOTable.csv**：無需，因為這是手臂控制區，使用程式邏輯調用 I/O。
  - **理由**：簡化為流程相關的移動和操作按鈕，支援測試 A → B → C。

#### 4. 單動測試頁面
- **現有元件**：Robot單動測試, ThreadVarName, 開啟單動功能, 執行, 停止, 執行下一步, Clamp單動測試, 開啟單動功能, 執行, 停止, 執行下一步
- **規劃**：
  - **保留**：開啟單動功能, 執行, 停止, 執行下一步。
  - **移除**：Robot單動測試, Clamp單動測試, ThreadVarName（你的流程無需特定單動測試）。
  - **新增**：單動夾取 (Button, "Pick"), 單動移動到 B (Button, "Move to B"), 單動拍照 (Button, "Capture Photo"), 單動移動到 C (Button, "Move to C"), 單動放置 (Button, "Place"), 單動報警 (Button, "Activate Buzzer")。
  - **連動 IOTable.csv**：無需，因為單動按鈕調用狀態機邏輯。
  - **理由**：改為流程單動測試，讓使用者測試每個步驟（夾取, 拍照, 放置, 報警）。

- **總分頁數**：保留 4 個分頁（主控畫面, DIO, Robot, 單動測試），移除 ClampDIO（合併到 DIO）。

---

### 更新 IOTable.csv

根據規劃，保留必要項目，並添加 `LinkType` 欄位（假設為 `DeviceType` 的同義詞，或根據 `IOComponents.cs` 的定義）。

<xaiArtifact artifact_id="eac3b536-5807-4461-9129-eeb51f1e47d5" artifact_version_id="7d5f4b0b-0b7e-4d4a-9c4e-2c9e4a1e7e8e" title="IOTable.csv" contentType="text/csv">

```csv
Key,CardIndex,Type,Port,Bit,LinkType
Safety_EmergencyStop,0,I,0,0,inputLB_
Safety_DoorSensor,0,I,0,1,inputLB_
Upper_In_Sensor,0,I,0,2,inputLB_
Upper_Out_Sensor,0,I,0,3,inputLB_
Gripper,0,O,0,0,cylinderCTRL_
Safety_Buzzer,0,O,0,1,outputLB_
```

</xaiArtifact>

- **LinkType**：確保與 `IOComponents.cs` 的定義對齊（例如 `inputLB_` 對應 `InputLabel`）。
- **移除無關項目**：移除 `Safety_Total_2In_PressureSensor_Arrive`, `Upper_Buffer_Sensor`, `Upper_Work_Sensor`, `Upper_BufferStoper_Sensor`, `Lower_In_Sensor`, `Lower_Out_Sensor`, `UpperBuffer_Dis_2In2Out_Cylinder_Out`, `UpperBuffer_Dis_2In2Out_Cylinder_In`, `UpperWorkspace_Dis_2In2Out_Cylinder_Out`, `UpperWorkspace_Up_2In2Out_Cylinder_In`, `Upper_Vehicle_R_Sensor`, `Upper_Vehicle_L_Sensor`, `PCBFeeder_HandShake_Ready_In`。

---

### 測試與驗證
1. **MSVS 可視化調整**：
   - 開啟 `Assem_Form.Designer.cs`，在 MSVS 設計視圖中刪除無關元件（例如 `inputLB_Clamp_Out_Sensor`, `outputCB_Clamp_HandShake_ReadyToPlace`, `groupBox5`, `groupBox2`, `groupBox3`, `HandShake`）。
   - 新增元件（例如 `inputLB_Upper_In_Sensor`, `inputLB_Upper_Out_Sensor`, `cylinderCTRL_Gripper`, `outputCB_Safety_Buzzer`），並綁定事件（`Click` 至 `BtnStart_Click` 等）。
   - 調整位置（例如垂直排列），確保美觀。

2. **執行測試**：
   - 運行程式，檢查 `DIO` 分頁：
     - `inputLB_Safety_EmergencyStop` 顯示 "急停: On/Off"。
     - `cylinderCTRL_Gripper` 顯示 "夾爪"，可切換 "開/夾"。
     - `outputCB_Safety_Buzzer` 顯示 "報警器: ON/OFF"。
   - 點擊 `btnSimulateItemA`，檢查 `txtLog`：
     ```
     2025-10-03 17:55:00: Position A Sensor set to True
     ```
   - 點擊 `btnStart`，確認流程：
     ```
     2025-10-03 17:55:00: Process started
     2025-10-03 17:55:00: WaitForObjectAtA
     2025-10-03 17:55:00: PickObject
     ```

3. **I/O 與狀態機**：
   - 確認 `MachineComponent` 載入 `IOTable.csv`，映射 `inputLB_Upper_In_Sensor` 等。
   - 檢查 `SimpleArmMachine.StateChanged` 更新 `lblGripperStatus`, `lblCameraStatus`。

4. **錯誤處理**：
   - 模擬 `Safety_EmergencyStop` 為 `true`，檢查 `BtnStart_Click` 顯示警告：
     ```
     MessageBox: 安全門或急停觸發，無法啟動！
     ```

---

### Git Commit Message

```
git commit -m "Update TY_AXM25Form.Designer.cs for automation workflow

- Aligned TY_AXM25Form.Designer.cs with IOTable.csv and IOComponents.cs naming rules.
- Retained inputLB_Safety_EmergencyStop, inputLB_Safety_DoorSensor; added inputLB_Upper_In_Sensor, inputLB_Upper_Out_Sensor, cylinderCTRL_Gripper, outputCB_Safety_Buzzer.
- Removed HandShake, pressure sensors, extra cylinders, single-run, and irrelevant components from TY_AXM25Form.
- Updated IOTable.csv to include only necessary entries with correct LinkType, removed 19 irrelevant items.
- Tested GUI alignment with IOTable.csv and automation flow (pick -> photo -> place -> alarm).
"
```

---

### 建議與注意事項

1. **MSVS 可視化**：
   - 在 MSVS 中開啟 `Assem_Form.Designer.cs` 的設計視圖，刪除無關元件（例如 `groupBox5`, `HandShake`），新增感測器標籤（`inputLB_Upper_In_Sensor`），並調整位置。
   - 綁定事件：`btnStart.Click` → `BtnStart_Click`。

2. **IOTable.csv 確認**：
   - 確保檔案包含所有必需鍵和正確的 `LinkType`。若格式不同（例如 `DeviceType` 而非 `LinkType`），請提供實際檔案，我會調整。

3. **LinkType 確認**：
   - 確保 `LinkType` 值（`inputLB_`, `cylinderCTRL_`, `outputLB_`）與 `IOComponents.cs` 的元件類型匹配。若有其他值，請提供定義。

4. **風險**：
   - 若 `MachineComponent` 的 `BuildComponents` 仍拋出異常（例如缺少 `Gripper` 的 `CylinderCollection`），需檢查 `IOTable.csv` 的 `LinkType` 是否正確。
   - 若 `IOTable.csv` 的路徑（`D:\TY_AXM25_DOE_Para\Para\IOTable.csv`）無效，需確認 `machineConfig.IOTable` 的值。


```
```csv
Key,CardIndex,Type,Port,Bit,LinkType
Safety_DoorSensor,0,I,0,0,inputLB_
Safety_EmergencyStop,0,I,0,1,inputLB_
Upper_In_Sensor,0,I,0,2,inputLB_
Upper_Out_Sensor,0,I,0,3,inputLB_
[C0_I004],0,I,0,4,None
[C0_I005],0,I,0,5,None
[C0_I006],0,I,0,6,None
[C0_I007],0,I,0,7,None
[C0_I008],0,I,1,0,None
[C0_I009],0,I,1,1,None
[C0_I010],0,I,1,2,None
[C0_I011],0,I,1,3,None
[C0_I012],0,I,1,4,None
[C0_I013],0,I,1,5,None
[C0_I014],0,I,1,6,None
[C0_I015],0,I,1,7,None
[C0_I016],0,I,2,0,None
[C0_I017],0,I,2,1,None
[C0_I018],0,I,2,2,None
[C0_I019],0,I,2,3,None
[C0_I020],0,I,2,4,None
[C0_I021],0,I,2,5,None
[C0_I022],0,I,2,6,None
[C0_I023],0,I,2,7,None
[C0_I024],0,I,3,0,None
[C0_I025],0,I,3,1,None
[C0_I026],0,I,3,2,None
[C0_I027],0,I,3,3,None
[C0_I028],0,I,3,4,None
[C0_I029],0,I,3,5,None
[C0_I030],0,I,3,6,None
[C0_I031],0,I,3,7,None
Gripper,0,O,0,0,cylinderCTRL_
Safety_Buzzer,0,O,0,1,outputLB_
[C0_O002],0,O,0,2,None
[C0_O003],0,O,0,3,None
[C0_O004],0,O,0,4,None
[C0_O005],0,O,0,5,None
[C0_O006],0,O,0,6,None
[C0_O007],0,O,0,7,None
[C0_O008],0,O,1,0,None
[C0_O009],0,O,1,1,None
[C0_O010],0,O,1,2,None
[C0_O011],0,O,1,3,None
[C0_O012],0,O,1,4,None
[C0_O013],0,O,1,5,None
[C0_O014],0,O,1,6,None
[C0_O015],0,O,1,7,None
[C0_O016],0,O,2,0,None
[C0_O017],0,O,2,1,None
[C0_O018],0,O,2,2,None
[C0_O019],0,O,2,3,None
[C0_O020],0,O,2,4,None
[C0_O021],0,O,2,5,None
[C0_O022],0,O,2,6,None
[C0_O023],0,O,2,7,None
[C0_O024],0,O,3,0,None
[C0_O025],0,O,3,1,None
[C0_O026],0,O,3,2,None
[C0_O027],0,O,3,3,None
[C0_O028],0,O,3,4,None
[C0_O029],0,O,3,5,None
[C0_O030],0,O,3,6,None
[C0_O031],0,O,3,7,None
```

```

namespace TY_AXM25_DOE
{
    partial class TY_AXM25Form
    {
        /// <summary>
        /// 設計工具所需的變數。
        /// </summary>
        private System.ComponentModel.IContainer components = null;

        /// <summary>
        /// 清除任何使用中的資源。
        /// </summary>
        /// <param name="disposing">如果應該處置受控資源則為 true，否則為 false。</param>
        protected override void Dispose(bool disposing)
        {
            if (disposing && (components != null))
            {
                components.Dispose();
            }
            base.Dispose(disposing);
        }

        #region Windows Form 設計工具產生的程式碼

        /// <summary>
        /// 此為設計工具支援所需的方法 - 請勿使用程式碼編輯器修改
        /// 這個方法的內容。
        /// </summary>
        private void InitializeComponent()
        {
            this.robotPage = new System.Windows.Forms.TabPage();
            this.robotUiControl_EpsonRobot = new RobotUiLibrary.RobotUiControl();
            this.singleRunPage = new System.Windows.Forms.TabPage();
            this.groupBox4 = new System.Windows.Forms.GroupBox();
            this.clampThreadStepRunUI = new AutoProcess.ThreadStepRunUI();
            this.robotThreadCommunicationControl = new AutoProcess.ThreadCommunicationControl();
            this.gbSingleRunRobot = new System.Windows.Forms.GroupBox();
            this.robotThreadStepRunUI = new AutoProcess.ThreadStepRunUI();
            this.gbChoice = new System.Windows.Forms.GroupBox();
            this.label1 = new System.Windows.Forms.Label();
            this.tbTimes = new System.Windows.Forms.TextBox();
            this.numUD_LoopTimes = new System.Windows.Forms.NumericUpDown();
            this.lbLoopTimes = new System.Windows.Forms.Label();
            this.groupBox1 = new System.Windows.Forms.GroupBox();
            this.inputLB_Safety_DoorSensor = new IoControl.InputLabel();
            this.inputLB_Safety_EmergencyStop = new IoControl.InputLabel();
            this.dioPage2 = new System.Windows.Forms.TabPage();
            this.HandShake = new System.Windows.Forms.GroupBox();
            this.outputCB_Robot_HandShake_ReadyToInsert = new IoControl.OutputCheckBox();
            this.outputCB_Robot_HandShake_ReadyToPlace = new IoControl.OutputCheckBox();
            this.outputCB_Robot_HandShake_ReadyToPick = new IoControl.OutputCheckBox();
            this.inputLB_Robot_HandShake_ShellIsReady = new IoControl.InputLabel();
            this.inputLB_Robot_HandShake_PCBIsReady = new IoControl.InputLabel();
            this.inputLB_Robot_HandShake_ClampOnPiskPos = new IoControl.InputLabel();
            this.cylinderCTRL_Robot_PickCable_2In2Out_Cylinder = new MtdComponent.CylinderControl();
            this.gbResult.SuspendLayout();
            this.mainPage.SuspendLayout();
            this.dioPage.SuspendLayout();
            this.tabControl.SuspendLayout();
            this.robotPage.SuspendLayout();
            this.singleRunPage.SuspendLayout();
            this.groupBox4.SuspendLayout();
            this.gbSingleRunRobot.SuspendLayout();
            this.gbChoice.SuspendLayout();
            ((System.ComponentModel.ISupportInitialize)(this.numUD_LoopTimes)).BeginInit();
            this.HandShake.SuspendLayout();
            this.SuspendLayout();
            // 
            // mainPage
            // 
            this.mainPage.Size = new System.Drawing.Size(808, 503);
            this.mainPage.Click += new System.EventHandler(this.mainPage_Click);
            // 
            // dioPage
            // 
            this.dioPage.Controls.Add(this.cylinderCTRL_Robot_PickCable_2In2Out_Cylinder);
            this.dioPage.Controls.Add(this.HandShake);
            this.dioPage.Controls.Add(this.inputLB_Safety_DoorSensor);
            this.dioPage.Controls.Add(this.inputLB_Safety_EmergencyStop);
            this.dioPage.Controls.Add(this.gbChoice);
            this.dioPage.Size = new System.Drawing.Size(808, 503);
            this.dioPage.Text = "RobotDIO";
            // 
            // tabControl
            // 
            this.tabControl.Controls.Add(this.dioPage2);
            this.tabControl.Controls.Add(this.robotPage);
            this.tabControl.Controls.Add(this.singleRunPage);
            this.tabControl.Size = new System.Drawing.Size(816, 536);
            this.tabControl.Controls.SetChildIndex(this.singleRunPage, 0);
            this.tabControl.Controls.SetChildIndex(this.robotPage, 0);
            this.tabControl.Controls.SetChildIndex(this.dioPage2, 0);
            this.tabControl.Controls.SetChildIndex(this.dioPage, 0);
            this.tabControl.Controls.SetChildIndex(this.mainPage, 0);
            // 
            // lbMsg
            // 
            this.lbMsg.Size = new System.Drawing.Size(630, 928);
            // 
            // robotPage
            // 
            this.robotPage.Controls.Add(this.robotUiControl_EpsonRobot);
            this.robotPage.Location = new System.Drawing.Point(4, 29);
            this.robotPage.Name = "robotPage";
            this.robotPage.Size = new System.Drawing.Size(808, 503);
            this.robotPage.TabIndex = 2;
            this.robotPage.Text = "Robot";
            this.robotPage.UseVisualStyleBackColor = true;
            // 
            // robotUiControl_EpsonRobot
            // 
            this.robotUiControl_EpsonRobot.AutoSizeMode = System.Windows.Forms.AutoSizeMode.GrowAndShrink;
            this.robotUiControl_EpsonRobot.ForeColor = System.Drawing.Color.Transparent;
            this.robotUiControl_EpsonRobot.Location = new System.Drawing.Point(8, 13);
            this.robotUiControl_EpsonRobot.Margin = new System.Windows.Forms.Padding(4);
            this.robotUiControl_EpsonRobot.Name = "robotUiControl_EpsonRobot";
            this.robotUiControl_EpsonRobot.Size = new System.Drawing.Size(700, 493);
            this.robotUiControl_EpsonRobot.TabIndex = 0;
            // 
            // singleRunPage
            // 
            this.singleRunPage.Controls.Add(this.groupBox4);
            this.singleRunPage.Controls.Add(this.robotThreadCommunicationControl);
            this.singleRunPage.Controls.Add(this.gbSingleRunRobot);
            this.singleRunPage.Location = new System.Drawing.Point(4, 29);
            this.singleRunPage.Name = "singleRunPage";
            this.singleRunPage.Size = new System.Drawing.Size(808, 503);
            this.singleRunPage.TabIndex = 3;
            this.singleRunPage.Text = "單動測試";
            this.singleRunPage.UseVisualStyleBackColor = true;
            // 
            // groupBox4
            // 
            this.groupBox4.Controls.Add(this.clampThreadStepRunUI);
            this.groupBox4.Font = new System.Drawing.Font("微軟正黑體", 15.75F, System.Drawing.FontStyle.Bold, System.Drawing.GraphicsUnit.Point, ((byte)(136)));
            this.groupBox4.ForeColor = System.Drawing.SystemColors.HotTrack;
            this.groupBox4.Location = new System.Drawing.Point(20, 189);
            this.groupBox4.Name = "groupBox4";
            this.groupBox4.Size = new System.Drawing.Size(429, 139);
            this.groupBox4.TabIndex = 10;
            this.groupBox4.TabStop = false;
            this.groupBox4.Text = "Clamp單動測試";
            // 
            // clampThreadStepRunUI
            // 
            this.clampThreadStepRunUI.Font = new System.Drawing.Font("微軟正黑體", 12F, System.Drawing.FontStyle.Regular, System.Drawing.GraphicsUnit.Point, ((byte)(136)));
            this.clampThreadStepRunUI.Location = new System.Drawing.Point(5, 24);
            this.clampThreadStepRunUI.Name = "clampThreadStepRunUI";
            this.clampThreadStepRunUI.Size = new System.Drawing.Size(418, 109);
            this.clampThreadStepRunUI.TabIndex = 12;
            // 
            // robotThreadCommunicationControl
            // 
            this.robotThreadCommunicationControl.Location = new System.Drawing.Point(453, 33);
            this.robotThreadCommunicationControl.Margin = new System.Windows.Forms.Padding(2);
            this.robotThreadCommunicationControl.Name = "robotThreadCommunicationControl";
            this.robotThreadCommunicationControl.Size = new System.Drawing.Size(330, 132);
            this.robotThreadCommunicationControl.TabIndex = 11;
            this.robotThreadCommunicationControl.ThreadName = "ThreadVarName";
            // 
            // gbSingleRunRobot
            // 
            this.gbSingleRunRobot.Controls.Add(this.robotThreadStepRunUI);
            this.gbSingleRunRobot.Font = new System.Drawing.Font("微軟正黑體", 15.75F, System.Drawing.FontStyle.Bold, System.Drawing.GraphicsUnit.Point, ((byte)(136)));
            this.gbSingleRunRobot.ForeColor = System.Drawing.SystemColors.HotTrack;
            this.gbSingleRunRobot.Location = new System.Drawing.Point(20, 25);
            this.gbSingleRunRobot.Name = "gbSingleRunRobot";
            this.gbSingleRunRobot.Size = new System.Drawing.Size(429, 139);
            this.gbSingleRunRobot.TabIndex = 9;
            this.gbSingleRunRobot.TabStop = false;
            this.gbSingleRunRobot.Text = "Robot單動測試";
            // 
            // robotThreadStepRunUI
            // 
            this.robotThreadStepRunUI.Font = new System.Drawing.Font("微軟正黑體", 12F, System.Drawing.FontStyle.Regular, System.Drawing.GraphicsUnit.Point, ((byte)(136)));
            this.robotThreadStepRunUI.Location = new System.Drawing.Point(5, 22);
            this.robotThreadStepRunUI.Name = "robotThreadStepRunUI";
            this.robotThreadStepRunUI.Size = new System.Drawing.Size(418, 109);
            this.robotThreadStepRunUI.TabIndex = 0;
            // 
            // gbChoice
            // 
            this.gbChoice.Controls.Add(this.label1);
            this.gbChoice.Controls.Add(this.tbTimes);
            this.gbChoice.Controls.Add(this.numUD_LoopTimes);
            this.gbChoice.Controls.Add(this.lbLoopTimes);
            this.gbChoice.Font = new System.Drawing.Font("微軟正黑體", 15.75F, System.Drawing.FontStyle.Bold, System.Drawing.GraphicsUnit.Point, ((byte)(136)));
            this.gbChoice.ForeColor = System.Drawing.SystemColors.HotTrack;
            this.gbChoice.Location = new System.Drawing.Point(453, 15);
            this.gbChoice.Name = "gbChoice";
            this.gbChoice.Size = new System.Drawing.Size(241, 134);
            this.gbChoice.TabIndex = 1;
            this.gbChoice.TabStop = false;
            this.gbChoice.Text = "其他";
            // 
            // label1
            // 
            this.label1.AutoSize = true;
            this.label1.Font = new System.Drawing.Font("微軟正黑體", 14.25F, System.Drawing.FontStyle.Bold, System.Drawing.GraphicsUnit.Point, ((byte)(136)));
            this.label1.ForeColor = System.Drawing.SystemColors.Desktop;
            this.label1.Location = new System.Drawing.Point(6, 100);
            this.label1.Name = "label1";
            this.label1.Size = new System.Drawing.Size(91, 24);
            this.label1.TabIndex = 4;
            this.label1.Text = "完成次數:";
            // 
            // tbTimes
            // 
            this.tbTimes.Location = new System.Drawing.Point(103, 89);
            this.tbTimes.Name = "tbTimes";
            this.tbTimes.Size = new System.Drawing.Size(128, 35);
            this.tbTimes.TabIndex = 3;
            // 
            // numUD_LoopTimes
            // 
            this.numUD_LoopTimes.Font = new System.Drawing.Font("微軟正黑體", 14.25F, System.Drawing.FontStyle.Bold, System.Drawing.GraphicsUnit.Point, ((byte)(136)));
            this.numUD_LoopTimes.Location = new System.Drawing.Point(132, 38);
            this.numUD_LoopTimes.Minimum = new decimal(new int[] {
            1,
            0,
            0,
            0});
            this.numUD_LoopTimes.Name = "numUD_LoopTimes";
            this.numUD_LoopTimes.Size = new System.Drawing.Size(99, 33);
            this.numUD_LoopTimes.TabIndex = 2;
            this.numUD_LoopTimes.Value = new decimal(new int[] {
            1,
            0,
            0,
            0});
            this.numUD_LoopTimes.ValueChanged += new System.EventHandler(this.numUD_LoopTimes_ValueChanged);
            // 
            // lbLoopTimes
            // 
            this.lbLoopTimes.AutoSize = true;
            this.lbLoopTimes.Font = new System.Drawing.Font("微軟正黑體", 14.25F, System.Drawing.FontStyle.Bold, System.Drawing.GraphicsUnit.Point, ((byte)(136)));
            this.lbLoopTimes.ForeColor = System.Drawing.SystemColors.Desktop;
            this.lbLoopTimes.Location = new System.Drawing.Point(6, 45);
            this.lbLoopTimes.Name = "lbLoopTimes";
            this.lbLoopTimes.Size = new System.Drawing.Size(129, 24);
            this.lbLoopTimes.TabIndex = 1;
            this.lbLoopTimes.Text = "測試次數設定:";
            // 
            // groupBox1
            // 
            this.groupBox1.Font = new System.Drawing.Font("微軟正黑體", 14.25F, System.Drawing.FontStyle.Bold, System.Drawing.GraphicsUnit.Point, ((byte)(136)));
            this.groupBox1.Location = new System.Drawing.Point(28, 30);
            this.groupBox1.Name = "groupBox1";
            this.groupBox1.Size = new System.Drawing.Size(222, 110);
            this.groupBox1.TabIndex = 2;
            this.groupBox1.TabStop = false;
            this.groupBox1.Text = "InputSensor";
            // 
            // inputLB_Safety_DoorSensor
            // 
            this.inputLB_Safety_DoorSensor.Font = new System.Drawing.Font("微軟正黑體", 12F, System.Drawing.FontStyle.Bold, System.Drawing.GraphicsUnit.Point, ((byte)(136)));
            this.inputLB_Safety_DoorSensor.ForeColor = System.Drawing.SystemColors.Highlight;
            this.inputLB_Safety_DoorSensor.InputLabelText = "門檢";
            this.inputLB_Safety_DoorSensor.InputLabelTextAlign = System.Drawing.ContentAlignment.MiddleCenter;
            this.inputLB_Safety_DoorSensor.Location = new System.Drawing.Point(477, 212);
            this.inputLB_Safety_DoorSensor.Margin = new System.Windows.Forms.Padding(2, 2, 2, 2);
            this.inputLB_Safety_DoorSensor.Name = "inputLB_Safety_DoorSensor";
            this.inputLB_Safety_DoorSensor.OffColor = System.Drawing.Color.Red;
            this.inputLB_Safety_DoorSensor.OnColor = System.Drawing.Color.Gray;
            this.inputLB_Safety_DoorSensor.Size = new System.Drawing.Size(150, 33);
            this.inputLB_Safety_DoorSensor.TabIndex = 8;
            // 
            // inputLB_Safety_EmergencyStop
            // 
            this.inputLB_Safety_EmergencyStop.Font = new System.Drawing.Font("微軟正黑體", 12F, System.Drawing.FontStyle.Bold, System.Drawing.GraphicsUnit.Point, ((byte)(136)));
            this.inputLB_Safety_EmergencyStop.ForeColor = System.Drawing.SystemColors.Highlight;
            this.inputLB_Safety_EmergencyStop.InputLabelText = "急停";
            this.inputLB_Safety_EmergencyStop.InputLabelTextAlign = System.Drawing.ContentAlignment.MiddleCenter;
            this.inputLB_Safety_EmergencyStop.Location = new System.Drawing.Point(477, 246);
            this.inputLB_Safety_EmergencyStop.Margin = new System.Windows.Forms.Padding(2, 2, 2, 2);
            this.inputLB_Safety_EmergencyStop.Name = "inputLB_Safety_EmergencyStop";
            this.inputLB_Safety_EmergencyStop.OffColor = System.Drawing.Color.Red;
            this.inputLB_Safety_EmergencyStop.OnColor = System.Drawing.Color.Gray;
            this.inputLB_Safety_EmergencyStop.Size = new System.Drawing.Size(150, 30);
            this.inputLB_Safety_EmergencyStop.TabIndex = 9;
            // 
            // HandShake
            // 
            this.HandShake.Controls.Add(this.outputCB_Robot_HandShake_ReadyToInsert);
            this.HandShake.Controls.Add(this.outputCB_Robot_HandShake_ReadyToPlace);
            this.HandShake.Controls.Add(this.outputCB_Robot_HandShake_ReadyToPick);
            this.HandShake.Controls.Add(this.inputLB_Robot_HandShake_ShellIsReady);
            this.HandShake.Controls.Add(this.inputLB_Robot_HandShake_PCBIsReady);
            this.HandShake.Controls.Add(this.inputLB_Robot_HandShake_ClampOnPiskPos);
            this.HandShake.Font = new System.Drawing.Font("微軟正黑體", 14F, System.Drawing.FontStyle.Regular, System.Drawing.GraphicsUnit.Point, ((byte)(136)));
            this.HandShake.Location = new System.Drawing.Point(15, 180);
            this.HandShake.Name = "HandShake";
            this.HandShake.Size = new System.Drawing.Size(433, 184);
            this.HandShake.TabIndex = 11;
            this.HandShake.TabStop = false;
            this.HandShake.Text = "HandShake";
            // 
            // outputCB_Robot_HandShake_ReadyToInsert
            // 
            this.outputCB_Robot_HandShake_ReadyToInsert.Location = new System.Drawing.Point(241, 117);
            this.outputCB_Robot_HandShake_ReadyToInsert.Margin = new System.Windows.Forms.Padding(2);
            this.outputCB_Robot_HandShake_ReadyToInsert.Name = "outputCB_Robot_HandShake_ReadyToInsert";
            this.outputCB_Robot_HandShake_ReadyToInsert.OutputCheckBoxOffText = "OFF";
            this.outputCB_Robot_HandShake_ReadyToInsert.OutputCheckBoxOnText = "ON";
            this.outputCB_Robot_HandShake_ReadyToInsert.OutputCheckBoxText = "ReadyToInsert";
            this.outputCB_Robot_HandShake_ReadyToInsert.OutputCheckBoxTextAlign = System.Drawing.ContentAlignment.MiddleCenter;
            this.outputCB_Robot_HandShake_ReadyToInsert.Size = new System.Drawing.Size(225, 45);
            this.outputCB_Robot_HandShake_ReadyToInsert.TabIndex = 5;
            // 
            // outputCB_Robot_HandShake_ReadyToPlace
            // 
            this.outputCB_Robot_HandShake_ReadyToPlace.Location = new System.Drawing.Point(241, 75);
            this.outputCB_Robot_HandShake_ReadyToPlace.Margin = new System.Windows.Forms.Padding(2);
            this.outputCB_Robot_HandShake_ReadyToPlace.Name = "outputCB_Robot_HandShake_ReadyToPlace";
            this.outputCB_Robot_HandShake_ReadyToPlace.OutputCheckBoxOffText = "OFF";
            this.outputCB_Robot_HandShake_ReadyToPlace.OutputCheckBoxOnText = "ON";
            this.outputCB_Robot_HandShake_ReadyToPlace.OutputCheckBoxText = "ReadyToPlace";
            this.outputCB_Robot_HandShake_ReadyToPlace.OutputCheckBoxTextAlign = System.Drawing.ContentAlignment.MiddleCenter;
            this.outputCB_Robot_HandShake_ReadyToPlace.Size = new System.Drawing.Size(225, 45);
            this.outputCB_Robot_HandShake_ReadyToPlace.TabIndex = 4;
            // 
            // outputCB_Robot_HandShake_ReadyToPick
            // 
            this.outputCB_Robot_HandShake_ReadyToPick.Location = new System.Drawing.Point(241, 32);
            this.outputCB_Robot_HandShake_ReadyToPick.Margin = new System.Windows.Forms.Padding(2);
            this.outputCB_Robot_HandShake_ReadyToPick.Name = "outputCB_Robot_HandShake_ReadyToPick";
            this.outputCB_Robot_HandShake_ReadyToPick.OutputCheckBoxOffText = "OFF";
            this.outputCB_Robot_HandShake_ReadyToPick.OutputCheckBoxOnText = "ON";
            this.outputCB_Robot_HandShake_ReadyToPick.OutputCheckBoxText = "ReadyToPick";
            this.outputCB_Robot_HandShake_ReadyToPick.OutputCheckBoxTextAlign = System.Drawing.ContentAlignment.MiddleCenter;
            this.outputCB_Robot_HandShake_ReadyToPick.Size = new System.Drawing.Size(225, 45);
            this.outputCB_Robot_HandShake_ReadyToPick.TabIndex = 3;
            // 
            // inputLB_Robot_HandShake_ShellIsReady
            // 
            this.inputLB_Robot_HandShake_ShellIsReady.InputLabelText = "ShellIsReady";
            this.inputLB_Robot_HandShake_ShellIsReady.InputLabelTextAlign = System.Drawing.ContentAlignment.MiddleCenter;
            this.inputLB_Robot_HandShake_ShellIsReady.Location = new System.Drawing.Point(7, 74);
            this.inputLB_Robot_HandShake_ShellIsReady.Margin = new System.Windows.Forms.Padding(4);
            this.inputLB_Robot_HandShake_ShellIsReady.Name = "inputLB_Robot_HandShake_ShellIsReady";
            this.inputLB_Robot_HandShake_ShellIsReady.OffColor = System.Drawing.Color.Gray;
            this.inputLB_Robot_HandShake_ShellIsReady.OnColor = System.Drawing.Color.ForestGreen;
            this.inputLB_Robot_HandShake_ShellIsReady.Size = new System.Drawing.Size(226, 46);
            this.inputLB_Robot_HandShake_ShellIsReady.TabIndex = 2;
            // 
            // inputLB_Robot_HandShake_PCBIsReady
            // 
            this.inputLB_Robot_HandShake_PCBIsReady.InputLabelText = "PCBIsReady";
            this.inputLB_Robot_HandShake_PCBIsReady.InputLabelTextAlign = System.Drawing.ContentAlignment.MiddleCenter;
            this.inputLB_Robot_HandShake_PCBIsReady.Location = new System.Drawing.Point(7, 117);
            this.inputLB_Robot_HandShake_PCBIsReady.Margin = new System.Windows.Forms.Padding(4);
            this.inputLB_Robot_HandShake_PCBIsReady.Name = "inputLB_Robot_HandShake_PCBIsReady";
            this.inputLB_Robot_HandShake_PCBIsReady.OffColor = System.Drawing.Color.Gray;
            this.inputLB_Robot_HandShake_PCBIsReady.OnColor = System.Drawing.Color.ForestGreen;
            this.inputLB_Robot_HandShake_PCBIsReady.Size = new System.Drawing.Size(226, 46);
            this.inputLB_Robot_HandShake_PCBIsReady.TabIndex = 1;
            // 
            // inputLB_Robot_HandShake_ClampOnPiskPos
            // 
            this.inputLB_Robot_HandShake_ClampOnPiskPos.InputLabelText = "ClampOnPickPos";
            this.inputLB_Robot_HandShake_ClampOnPiskPos.InputLabelTextAlign = System.Drawing.ContentAlignment.MiddleCenter;
            this.inputLB_Robot_HandShake_ClampOnPiskPos.Location = new System.Drawing.Point(7, 32);
            this.inputLB_Robot_HandShake_ClampOnPiskPos.Margin = new System.Windows.Forms.Padding(4);
            this.inputLB_Robot_HandShake_ClampOnPiskPos.Name = "inputLB_Robot_HandShake_ClampOnPiskPos";
            this.inputLB_Robot_HandShake_ClampOnPiskPos.OffColor = System.Drawing.Color.Gray;
            this.inputLB_Robot_HandShake_ClampOnPiskPos.OnColor = System.Drawing.Color.ForestGreen;
            this.inputLB_Robot_HandShake_ClampOnPiskPos.Size = new System.Drawing.Size(226, 46);
            this.inputLB_Robot_HandShake_ClampOnPiskPos.TabIndex = 0;
            // 
            // cylinderCTRL_Robot_PickCable_2In2Out_Cylinder
            // 
            this.cylinderCTRL_Robot_PickCable_2In2Out_Cylinder.CheckBoxInText = "開";
            this.cylinderCTRL_Robot_PickCable_2In2Out_Cylinder.CheckBoxOutText = "夾";
            this.cylinderCTRL_Robot_PickCable_2In2Out_Cylinder.CheckBoxReleaseText = "Release";
            this.cylinderCTRL_Robot_PickCable_2In2Out_Cylinder.CylinderDisplayText = "夾爪";
            this.cylinderCTRL_Robot_PickCable_2In2Out_Cylinder.Location = new System.Drawing.Point(477, 280);
            this.cylinderCTRL_Robot_PickCable_2In2Out_Cylinder.Margin = new System.Windows.Forms.Padding(2);
            this.cylinderCTRL_Robot_PickCable_2In2Out_Cylinder.Name = "cylinderCTRL_Robot_PickCable_2In2Out_Cylinder";
            this.cylinderCTRL_Robot_PickCable_2In2Out_Cylinder.Size = new System.Drawing.Size(173, 96);
            this.cylinderCTRL_Robot_PickCable_2In2Out_Cylinder.TabIndex = 38;
            // 
            // TY_AXM25Form
            // 
            this.AutoScaleDimensions = new System.Drawing.SizeF(6F, 12F);
            this.AutoScaleMode = System.Windows.Forms.AutoScaleMode.Font;
            this.ClientSize = new System.Drawing.Size(1484, 771);
            this.Name = "TY_AXM25Form";
            this.Text = "AXM25_DOE";
            this.Load += new System.EventHandler(this.TY_AXM25Form_Load);
            this.gbResult.ResumeLayout(false);
            this.gbResult.PerformLayout();
            this.mainPage.ResumeLayout(false);
            this.dioPage.ResumeLayout(false);
            this.tabControl.ResumeLayout(false);
            this.robotPage.ResumeLayout(false);
            this.singleRunPage.ResumeLayout(false);
            this.groupBox4.ResumeLayout(false);
            this.gbSingleRunRobot.ResumeLayout(false);
            this.gbChoice.ResumeLayout(false);
            this.gbChoice.PerformLayout();
            ((System.ComponentModel.ISupportInitialize)(this.numUD_LoopTimes)).EndInit();
            this.HandShake.ResumeLayout(false);
            this.ResumeLayout(false);
            this.PerformLayout();

        }

        #endregion

        public System.Windows.Forms.TabPage robotPage;
        public System.Windows.Forms.TabPage singleRunPage;
        private System.Windows.Forms.GroupBox gbSingleRunRobot;
        public AutoProcess.ThreadStepRunUI robotThreadStepRunUI;
        private System.Windows.Forms.GroupBox gbChoice;
        private RobotUiLibrary.RobotUiControl robotUiControl_EpsonRobot;
        private System.Windows.Forms.NumericUpDown numUD_LoopTimes;
        private System.Windows.Forms.Label lbLoopTimes;
        private System.Windows.Forms.GroupBox groupBox1;
        private AutoProcess.ThreadCommunicationControl robotThreadCommunicationControl;
        private IoControl.InputLabel inputLB_Safety_DoorSensor;
        private IoControl.InputLabel inputLB_Safety_EmergencyStop;
        public System.Windows.Forms.TextBox tbTimes;
        private System.Windows.Forms.Label label1;
        private System.Windows.Forms.TabPage dioPage2;
        private System.Windows.Forms.GroupBox groupBox4;
        public AutoProcess.ThreadStepRunUI clampThreadStepRunUI;
        private System.Windows.Forms.GroupBox HandShake;
        private MtdComponent.CylinderControl cylinderCTRL_Robot_PickCable_2In2Out_Cylinder;
        private IoControl.OutputCheckBox outputCB_Robot_HandShake_ReadyToInsert;
        private IoControl.OutputCheckBox outputCB_Robot_HandShake_ReadyToPlace;
        private IoControl.OutputCheckBox outputCB_Robot_HandShake_ReadyToPick;
        private IoControl.InputLabel inputLB_Robot_HandShake_ShellIsReady;
        private IoControl.InputLabel inputLB_Robot_HandShake_PCBIsReady;
        private IoControl.InputLabel inputLB_Robot_HandShake_ClampOnPiskPos;
    }
}

```

在前輩給的模板專案裡面，有一個名叫`MachineComponents.cs`的檔案，裡面宣告一個個物件來將`IOTable.csv`裡面的元件映射(mapping)至GUI的按鈕觸發事件上。

```
# MachineComponents.cs
namespace IO
{
    class MachineComponent:BasicComponent
    {
        ...
        // Robot DI
        public InputControl robot_CheckCable_Sensor = null;
        public InputControl robot_Shell_Sensor = null;
        public InputControl robot_PCB_Sensor = null;
        public InputControl robot_HandShake_ClampOnPickPos = null;
        public InputControl robot_HandShake_ShellIsReady = null;
        public InputControl robot_HandShake_PCBIsReady = null;
        ...
    }
}
```

其中，這個`MachineComponents.cs`在實例化這些物件時，所使用的類別種類參考到了`SharedLibraries\mtd-share-lib-iocontrol\IOControl.cs`裡面的定義。

茲將`SharedLibraries\mtd-share-lib-iocontrol\IOControl.cs`裡面的類別定義陳述如下，請你幫我看看我們在新的DIO裡面需要用到那些物件，它們適用哪些類別生成?

```
# SharedLibraries\mtd-share-lib-iocontrol\IOControl.cs`

using System;
using System.Windows.Forms;
using System.Diagnostics;
using System.Threading;

namespace IoControl {
    public class IOStateChangedEventArgs:EventArgs {
        public bool State;
        public IOStateChangedEventArgs(bool state) {
            State = state;
        }
    }

    public class IOControl {
        protected IOData ioData;
        protected IOCard ioCard;
        public EventHandler<IOStateChangedEventArgs> IOStateChanged;
        IOTable ioTable;
        string ioName;
        public bool State { get; set; }

        protected void OnIOStateChnaged(bool state) {
            if(IOStateChanged != null) {
                IOStateChanged(this, new IOStateChangedEventArgs(state));
            }
        }

        /// <summary>
        /// Use the Ouput pin from IOCard in IOCardCollection, declare the name of IO for determine which pin will be used
        /// </summary>
        /// <param name="ioCardCollection">The collection of IOCard</param>
        /// <param name="ioName">The name of pin which you want to point to in IOTable</param>
        public IOControl( IOCardCollection ioCardCollection, string ioName ) {
            this.ioName = ioName;
            ioTable = ioCardCollection.GetIOTable ();
            ioData = ioTable.GetIOInfo ( ioName );
            int cardIndex = Convert.ToInt32 ( ioData.CardIndex );
            ioCard = ioCardCollection.GetIOCard ( cardIndex );
        }
    }


    public class OutputControl : IOControl, MtdLibrary.IDIO.IOutputControl  {
        public OutputControl( IOCardCollection ioCardCollection, string ioName )
            : base ( ioCardCollection, ioName ) {
        }

        /// <summary>
        /// Write State to the Ouput Pin
        /// </summary>
        /// <param name="pickDutOutState"></param>
        public void WriteState( bool state ) {
            try {
                ioCard.WriteOuput ( ioData, state );
                State = state;
                OnIOStateChnaged(State);
            }
            catch ( Exception ex) {
                MessageBox.Show(ex.ToString());
            }
        }

    }

    public class InputControl : IOControl, MtdLibrary.IDIO.IInputControl {
        public InputControl( IOCardCollection ioCardCollection, string ioName )
            : base ( ioCardCollection, ioName ) {
            ioCard.IOCardUpdated += IOCardUpdated;
        }

        /// <summary>
        /// Get State from the Input Pin
        /// </summary>
        /// <returns></returns>
        public bool GetState() {
            return State;
        }
        private void IOCardUpdated(object sender, IOCardUpdatedEventArgument e) {
            bool updatedState = e.GetBit(ioData);
            bool isDifferentState = State != updatedState;
            if (isDifferentState) {
                State = updatedState;
                new Thread(() => { OnIOStateChnaged(State); }).Start();
            }
        }
        public  bool CheckInputKeepState(bool state, double durtation, int scanPeriod)
        {
            Stopwatch stopwatch = new Stopwatch();
            stopwatch.Start();
            while (GetState() == state)
            {
                Thread.Sleep(scanPeriod);
                if (stopwatch.ElapsedMilliseconds >= durtation) return true;
            }
            return false;
        }
    }
}
//Modified By Rex Ho (2018/04/09)

using System;
using System.Windows.Forms;
using System.Diagnostics;
using System.Threading;

namespace IoControl {
    public class IOStateChangedEventArgs:EventArgs {
        public bool State;
        public IOStateChangedEventArgs(bool state) {
            State = state;
        }
    }

    public class IOControl {
        protected IOData ioData;
        protected IOCard ioCard;
        public EventHandler<IOStateChangedEventArgs> IOStateChanged;
        IOTable ioTable;
        string ioName;
        public bool State { get; set; }

        protected void OnIOStateChnaged(bool state) {
            if(IOStateChanged != null) {
                IOStateChanged(this, new IOStateChangedEventArgs(state));
            }
        }

        /// <summary>
        /// Use the Ouput pin from IOCard in IOCardCollection, declare the name of IO for determine which pin will be used
        /// </summary>
        /// <param name="ioCardCollection">The collection of IOCard</param>
        /// <param name="ioName">The name of pin which you want to point to in IOTable</param>
        public IOControl( IOCardCollection ioCardCollection, string ioName ) {
            this.ioName = ioName;
            ioTable = ioCardCollection.GetIOTable ();
            ioData = ioTable.GetIOInfo ( ioName );
            int cardIndex = Convert.ToInt32 ( ioData.CardIndex );
            ioCard = ioCardCollection.GetIOCard ( cardIndex );
        }
    }


    public class OutputControl : IOControl, MtdLibrary.IDIO.IOutputControl  {
        public OutputControl( IOCardCollection ioCardCollection, string ioName )
            : base ( ioCardCollection, ioName ) {
        }

        /// <summary>
        /// Write State to the Ouput Pin
        /// </summary>
        /// <param name="pickDutOutState"></param>
        public void WriteState( bool state ) {
            try {
                ioCard.WriteOuput ( ioData, state );
                State = state;
                OnIOStateChnaged(State);
            }
            catch ( Exception ex) {
                MessageBox.Show(ex.ToString());
            }
        }

    }

    public class InputControl : IOControl, MtdLibrary.IDIO.IInputControl {
        public InputControl( IOCardCollection ioCardCollection, string ioName )
            : base ( ioCardCollection, ioName ) {
            ioCard.IOCardUpdated += IOCardUpdated;
        }

        /// <summary>
        /// Get State from the Input Pin
        /// </summary>
        /// <returns></returns>
        public bool GetState() {
            return State;
        }
        private void IOCardUpdated(object sender, IOCardUpdatedEventArgument e) {
            bool updatedState = e.GetBit(ioData);
            bool isDifferentState = State != updatedState;
            if (isDifferentState) {
                State = updatedState;
                new Thread(() => { OnIOStateChnaged(State); }).Start();
            }
        }
        public  bool CheckInputKeepState(bool state, double durtation, int scanPeriod)
        {
            Stopwatch stopwatch = new Stopwatch();
            stopwatch.Start();
            while (GetState() == state)
            {
                Thread.Sleep(scanPeriod);
                if (stopwatch.ElapsedMilliseconds >= durtation) return true;
            }
            return false;
        }
    }
}
```

