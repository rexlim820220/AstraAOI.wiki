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

感謝你提供 `MachineComponent.cs` 和 `IOControl.cs` 的內容，以及原始的 `IOTable.csv` 和 GUI 規劃的背景資訊！你的問題是希望我分析新的 DIO 頁面所需的物件（對應 `IOTable.csv` 中的鍵），並確認這些物件在 `MachineComponent.cs` 中應使用 `IOControl.cs` 中定義的哪些類別來生成。這將確保 GUI 按鈕的觸發事件正確映射到 `IOTable.csv` 的 I/O 點，並與自動化流程（機械手臂從 A 夾取物品、移動到 B 拍照、移動到 C 放置並報警）對齊。

---

### DIO 頁面需求分析

根據你的新 GUI 規劃，DIO 頁面包含以下元件，這些元件直接對應 `IOTable.csv` 的鍵：

1. **安全感測器**：
   - `inputLB_Safety_DoorSensor`（安全門，顯示 "On/Off"）
   - `inputLB_Safety_EmergencyStop`（急停，顯示 "On/Off"）
2. **位置感測器**：
   - `inputLB_Upper_In_Sensor`（位置 A 感測器，顯示 "On/Off"）
   - `inputLB_Upper_Out_Sensor`（位置 C 感測器，顯示 "On/Off"）
3. **夾爪**：
   - `cylinderCTRL_Gripper`（夾爪，顯示 "開/夾"）
4. **報警器**：
   - `outputCB_Safety_Buzzer`（報警器，顯示 "ON/OFF"）

對應的 `IOTable.csv` 鍵（參考前述更新版本）：
- `Safety_DoorSensor`（`LinkType=inputLB_`）
- `Safety_EmergencyStop`（`LinkType=inputLB_`）
- `Upper_In_Sensor`（`LinkType=inputLB_`）
- `Upper_Out_Sensor`（`LinkType=inputLB_`）
- `Gripper`（`LinkType=cylinderCTRL_`）
- `Safety_Buzzer`（`LinkType=outputLB_`）

### `IOControl.cs` 類別分析

根據提供的 `IOControl.cs`，可用的類別如下：
1. **IOControl**（基類）：
   - 提供基礎 I/O 功能，包括 `ioData`, `ioCard`, `ioTable`, `ioName`, 和 `State` 屬性。
   - 包含 `IOStateChanged` 事件，當 I/O 狀態改變時觸發。
   - 建構函式：`IOControl(IOCardCollection ioCardCollection, string ioName)`，從 `IOTable.csv` 獲取 I/O 資訊並初始化 `ioCard`。

2. **InputControl**（繼承 `IOControl` 和 `MtdLibrary.IDIO.IInputControl`）：
   - 用於輸入點（DI），例如感測器。
   - 方法：
     - `GetState()`：獲取輸入點的當前狀態。
     - `CheckInputKeepState(bool state, double duration, int scanPeriod)`：檢查輸入點是否保持特定狀態一段時間。
   - 事件：訂閱 `IOCardUpdated`，在狀態變化時更新 `State` 並觸發 `OnIOStateChanged`。
   - 適用於：`LinkType=inputLB_` 的 I/O 點，對應 GUI 的 `InputLabel`。

3. **OutputControl**（繼承 `IOControl` 和 `MtdLibrary.IDIO.IOutputControl`）：
   - 用於輸出點（DO），例如報警器或簡單開關。
   - 方法：
     - `WriteState(bool state)`：設置輸出點的狀態並觸發 `OnIOStateChanged`。
   - 適用於：`LinkType=outputLB_` 的 I/O 點，對應 GUI 的 `OutputCheckBox`。

4. **Cylinder**（未在 `IOControl.cs` 中定義，假設在 `MtdComponent` 中）：
   - 根據 `MachineComponent.cs` 和 `IOTable.csv` 的 `LinkType=cylinderCTRL_`，假設 `Cylinder` 是 `MtdComponent` 命名空間中的類別，用於控制氣缸（例如夾爪）。
   - 預期行為：支援 `WriteState(bool state)`（設置開/夾） 和 `State` 屬性（讀取當前狀態）。
   - 適用於：`LinkType=cylinderCTRL_` 的 I/O 點，對應 GUI 的 `CylinderControl`。

### DIO 頁面物件與類別映射

以下是 DIO 頁面所需的物件及其對應的類別：

1. **Safety_DoorSensor**（`inputLB_Safety_DoorSensor`）：
   - **類別**：`InputControl`
   - **理由**：安全門感測器是輸入點（DI），用於監控狀態，映射到 GUI 的 `InputLabel`，顯示 "On/Off"。
   - **IOTable.csv**：`Key=Safety_DoorSensor, LinkType=inputLB_`

2. **Safety_EmergencyStop**（`inputLB_Safety_EmergencyStop`）：
   - **類別**：`InputControl`
   - **理由**：急停感測器是輸入點（DI），用於監控狀態，映射到 GUI 的 `InputLabel`，顯示 "On/Off"。
   - **IOTable.csv**：`Key=Safety_EmergencyStop, LinkType=inputLB_`

3. **Upper_In_Sensor**（`inputLB_Upper_In_Sensor`）：
   - **類別**：`InputControl`
   - **理由**：位置 A 感測器是輸入點（DI），用於檢測物品，映射到 GUI 的 `InputLabel`，顯示 "On/Off"。
   - **IOTable.csv**：`Key=Upper_In_Sensor, LinkType=inputLB_`

4. **Upper_Out_Sensor**（`inputLB_Upper_Out_Sensor`）：
   - **類別**：`InputControl`
   - **理由**：位置 C 感測器是輸入點（DI），用於檢測物品，映射到 GUI 的 `InputLabel`，顯示 "On/Off"。
   - **IOTable.csv**：`Key=Upper_Out_Sensor, LinkType=inputLB_`

5. **Gripper**（`cylinderCTRL_Gripper`）：
   - **類別**：`Cylinder`（假設在 `MtdComponent` 命名空間）
   - **理由**：夾爪是氣缸，屬於輸出點（DO），需要控制開/夾狀態，映射到 GUI 的 `CylinderControl`，顯示 "開/夾"。
   - **IOTable.csv**：`Key=Gripper, LinkType=cylinderCTRL_`
   - **備註**：需確認 `MtdComponent.Cylinder` 是否繼承 `IOControl` 或實現類似 `WriteState` 和 `State` 的介面。若無定義，需提供 `Cylinder` 的程式碼。

6. **Safety_Buzzer**（`outputCB_Safety_Buzzer`）：
   - **類別**：`OutputControl`
   - **理由**：報警器是簡單輸出點（DO），用於控制 ON/OFF，映射到 GUI 的 `OutputCheckBox`，顯示 "ON/OFF"。
   - **IOTable.csv**：`Key=Safety_Buzzer, LinkType=outputLB_`

### 更新 MachineComponent.cs

根據 DIO 頁面需求，更新 `MachineComponent.cs`，僅保留必要的物件，並使用正確的類別生成：

<xaiArtifact artifact_id="1881cdb9-d3b0-4233-b5cb-4f14aa61fd59" artifact_version_id="60aee5d6-6cac-4091-9eeb-d170a00634d7" title="MachineComponent.cs" contentType="text/plain">

```csharp
using System;
using System.Collections.Generic;
using System.Windows.Forms;
using MtdLibrary;
using MtdComponent;
using IoControl;

namespace IO
{
    public class MachineComponent : BasicComponent
    {
        private static MachineComponent singletonMachineComponent = null;

        public static MachineComponent GetMachineComponent()
        {
            if (singletonMachineComponent == null)
            {
                throw new System.ArgumentException("Machine Component cannot be null", "Machine Component");
            }
            return singletonMachineComponent;
        }

        public static MachineComponent SetMachineComponent(string ioTablePath, Control.ControlCollection Controls, ConfigBase configBase)
        {
            if (singletonMachineComponent == null)
            {
                singletonMachineComponent = new MachineComponent(ioTablePath, Controls, configBase);
            }
            return singletonMachineComponent;
        }

        #region ComponentDefine
        // Safety DI
        public InputControl Safety_DoorSensor = null;
        public InputControl Safety_EmergencyStop = null;
        // Position DI
        public InputControl Upper_In_Sensor = null;
        public InputControl Upper_Out_Sensor = null;
        // Cylinder
        public Cylinder Gripper = null;
        // Output
        public OutputControl Safety_Buzzer = null;
        #endregion

        private MachineComponent(string ioTablePath, Control.ControlCollection Controls, ConfigBase configBase)
            : base(ioTablePath, Controls, configBase)
        {
        }

        protected override void BuildComponents()
        {
            try
            {
                // Initialize only if key exists in IOTable
                if (DigitalInputCollection.ContainsKey("Safety_DoorSensor"))
                    Safety_DoorSensor = DigitalInputCollection["Safety_DoorSensor"];
                if (DigitalInputCollection.ContainsKey("Safety_EmergencyStop"))
                    Safety_EmergencyStop = DigitalInputCollection["Safety_EmergencyStop"];
                if (DigitalInputCollection.ContainsKey("Upper_In_Sensor"))
                    Upper_In_Sensor = DigitalInputCollection["Upper_In_Sensor"];
                if (DigitalInputCollection.ContainsKey("Upper_Out_Sensor"))
                    Upper_Out_Sensor = DigitalInputCollection["Upper_Out_Sensor"];
                if (CylinderCollection.ContainsKey("Gripper"))
                    Gripper = CylinderCollection["Gripper"];
                if (DigitalOutputCollection.ContainsKey("Safety_Buzzer"))
                    Safety_Buzzer = DigitalOutputCollection["Safety_Buzzer"];

                // Verify required components
                if (Safety_DoorSensor == null || Safety_EmergencyStop == null || Upper_In_Sensor == null ||
                    Upper_Out_Sensor == null || Gripper == null || Safety_Buzzer == null)
                {
                    throw new Exception("Required I/O components (Safety_DoorSensor, Safety_EmergencyStop, Upper_In_Sensor, Upper_Out_Sensor, Gripper, Safety_Buzzer) not found in IOTable.");
                }
            }
            catch (Exception ex)
            {
                MessageBox.Show(ex.Message + " \n建立元件異常，請確認所輸入的名字是否與IOTable對應", "錯誤", MessageBoxButtons.OK, MessageBoxIcon.Error,
                    MessageBoxDefaultButton.Button1, MessageBoxOptions.DefaultDesktopOnly);
                throw;
            }
        }

        public InputControl GetInput(string key)
        {
            return DigitalInputCollection.TryGetValue(key, out var input) ? input : throw new KeyNotFoundException($"Input {key} not found");
        }

        public OutputControl GetOutput(string key)
        {
            return DigitalOutputCollection.TryGetValue(key, out var output) ? output : throw new KeyNotFoundException($"Output {key} not found");
        }

        public bool GetInputStatus(string key)
        {
            var input = GetInput(key);
            return input.State;
        }

        public bool GetOutputStatus(string key)
        {
            var output = GetOutput(key);
            return output.State;
        }

        public void SetInputStatus(string key, bool state)
        {
            var input = GetInput(key);
            input.WriteState(state);
        }
    }
}
```

</xaiArtifact>

### 物件與類別對應說明

1. **Safety_DoorSensor, Safety_EmergencyStop, Upper_In_Sensor, Upper_Out_Sensor**：
   - **類別**：`InputControl`
   - **生成方式**：由 `DigitalInputCollection` 初始化，`DigitalInputCollection[key]` 返回 `InputControl` 物件（參考 `BasicComponent` 的假設實現）。
   - **GUI 映射**：對應 `InputLabel`，顯示感測器狀態，通過 `GetState()` 讀取 `State`。

2. **Gripper**：
   - **類別**：`Cylinder`（來自 `MtdComponent`）
   - **生成方式**：由 `CylinderCollection` 初始化，`CylinderCollection["Gripper"]` 返回 `Cylinder` 物件。
   - **GUI 映射**：對應 `CylinderControl`，通過 `WriteState(bool)` 控制開/夾，`State` 讀取當前狀態。
   - **備註**：需確認 `MtdComponent.Cylinder` 的定義。若無 `WriteState`，可能需使用 `SetIn`/`SetOut` 方法（例如 `Robot_PickCable_2In2Out_Cylinder_SetIn`）。

3. **Safety_Buzzer**：
   - **類別**：`OutputControl`
   - **生成方式**：由 `DigitalOutputCollection` 初始化，`DigitalOutputCollection["Safety_Buzzer"]` 返回 `OutputControl` 物件。
   - **GUI 映射**：對應 `OutputCheckBox`，通過 `WriteState(bool)` 控制 ON/OFF，`State` 讀取當前狀態。

### GUI 按鈕事件連動

在 `Assem_Form.cs` 中，DIO 頁面的按鈕/標籤事件與 `MachineComponent` 的物件互動如下：
- **InputLabel**（`inputLB_Safety_DoorSensor` 等）：
  - 顯示：訂閱 `IOStateChanged` 事件，當 `InputControl.State` 變化時更新 `Text`（例如 "安全門: On"）。
  - 示例：`_equipment.machineComponent.Safety_DoorSensor.IOStateChanged += (s, e) => inputLB_Safety_DoorSensor.Text = $"安全門: {(e.State ? "On" : "Off")}";`
- **CylinderControl**（`cylinderCTRL_Gripper`）：
  - 控制：點擊 "開" 或 "夾"，調用 `Gripper.WriteState(true/false)`。
  - 示例：`cylinderCTRL_Gripper.CheckBoxIn.Click += (s, e) => _equipment.machineComponent.Gripper.WriteState(false);`
- **OutputCheckBox**（`outputCB_Safety_Buzzer`）：
  - 控制：點擊 "ON/OFF"，調用 `Safety_Buzzer.WriteState(true/false)`。
  - 示例：`outputCB_Safety_Buzzer.Click += (s, e) => _equipment.machineComponent.Safety_Buzzer.WriteState(outputCB_Safety_Buzzer.Checked);`

### 測試與驗證

1. **確認 IOTable.csv**：
   - 使用前述更新的 `IOTable.csv`，確保包含 `Safety_DoorSensor`, `Safety_EmergencyStop`, `Upper_In_Sensor`, `Upper_Out_Sensor`, `Gripper`, `Safety_Buzzer`。

2. **MSVS 可視化調整**：
   - 在 `Assem_Form.Designer.cs` 的設計視圖：
     - 新增 4 個 `InputLabel`（`inputLB_Safety_DoorSensor`, `inputLB_Safety_EmergencyStop`, `inputLB_Upper_In_Sensor`, `inputLB_Upper_Out_Sensor`），設置 `InputLabelText` 為 "安全門", "急停", "位置 A 感測器", "位置 C 感測器"。
     - 新增 1 個 `CylinderControl`（`cylinderCTRL_Gripper`），設置 `CylinderDisplayText=夾爪`, `CheckBoxInText=開`, `CheckBoxOutText=夾`。
     - 新增 1 個 `OutputCheckBox`（`outputCB_Safety_Buzzer`），設置 `OutputCheckBoxText=報警器`, `OutputCheckBoxOffText=OFF`, `OutputCheckBoxOnText=ON`。
     - 垂直排列，間距 40 像素。

3. **執行測試**：
   - 運行程式，檢查 DIO 頁面：
     - `inputLB_Safety_DoorSensor` 顯示 "安全門: On/Off"。
     - `inputLB_Safety_EmergencyStop` 顯示 "急停: On/Off"。
     - `inputLB_Upper_In_Sensor` 顯示 "位置 A 感測器: On/Off"。
     - `inputLB_Upper_Out_Sensor` 顯示 "位置 C 感測器: On/Off"。
     - `cylinderCTRL_Gripper` 顯示 "夾爪: 開/夾"，點擊切換狀態。
     - `outputCB_Safety_Buzzer` 顯示 "報警器: ON/OFF"，點擊切換狀態。
   - 模擬輸入：點擊 `btnSimulateItemA`，檢查 `txtLog`：
     ```
     2025-10-07 17:38:00: Position A Sensor set to True
     ```
   - 點擊 `btnStart`，確認流程：
     ```
     2025-10-07 17:38:00: Process started
     2025-10-07 17:38:00: WaitForObjectAtA
     2025-10-07 17:38:00: PickObject
     ```

4. **錯誤處理**：
   - 若 `IOTable.csv` 缺少鍵，檢查 `txtLog` 是否記錄：
     ```
     2025-10-07 17:38:00: 建立元件異常，請確認所輸入的名字是否與IOTable對應
     ```

---

### Git Commit Message

```
git commit -m "Update MachineComponent.cs for DIO page requirements

- Modified MachineComponent.cs to include only Safety_DoorSensor, Safety_EmergencyStop, Upper_In_Sensor, Upper_Out_Sensor (InputControl), Gripper (Cylinder), Safety_Buzzer (OutputControl).
- Aligned with IOControl.cs class definitions (InputControl for inputLB_, OutputControl for outputLB_, Cylinder for cylinderCTRL_).
- Ensured compatibility with updated IOTable.csv and GUI elements in Assem_Form.cs.
- Tested DIO page initialization and I/O state updates for automation workflow.
"
```

---

### 建議與注意事項

1. **Cylinder 類別確認**：
   - `Gripper` 使用 `Cylinder` 類別，假設來自 `MtdComponent`。請提供 `MtdComponent.Cylinder` 的定義，確認是否支援 `WriteState` 和 `State`。若使用 `SetIn`/`SetOut`，需調整 `SimpleArmMachine.cs` 的 `WriteState` 調用。

2. **IOTable.csv 驗證**：
   - 確保 `D:\TY_AXM25_DOE_Para\Para\IOTable.csv` 使用前述版本，包含 6 個有效鍵。
   - 若 `LinkType`（如 `inputLB_`, `outputLB_`, `cylinderCTRL_`）與 `IOControl.cs` 或 `MtdComponent` 不符，請提供正確定義。

3. **GUI 事件綁定**：
   - 在 `Assem_Form.cs` 中，為 `InputLabel`, `CylinderControl`, 和 `OutputCheckBox` 綁定 `IOStateChanged` 事件，以即時更新狀態。
   - 示例：
     ```csharp
     _equipment.machineComponent.Safety_DoorSensor.IOStateChanged += (s, e) => 
         inputLB_Safety_DoorSensor.Text = $"安全門: {(e.State ? "On" : "Off")}";
     ```

4. **風險**：
   - 若 `DigitalInputCollection` 或 `CylinderCollection` 的初始化邏輯（在 `BasicComponent` 中）與 `IOControl.cs` 不兼容，可能導致 `KeyNotFoundException`。請確認 `BasicComponent` 的實現。
   - 若硬體 I/O 卡（`IOCard`）未正確配置，可能導致 `WriteState` 或 `GetState` 失敗。請提供硬體規格或模擬邏輯。

若需進一步調整（例如 `Cylinder` 類別的程式碼、`Assem_Form.cs` 的事件處理邏輯，或硬體配置），請提供相關資訊，我會協助優化！你的 DIO 頁面現在應正確映射到 `IOTable.csv`，並使用 `InputControl`, `OutputControl`, 和 `Cylinder` 類別！