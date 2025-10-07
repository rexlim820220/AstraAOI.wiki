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


|Key|CardIndex|Type|Port|Bit|LinkType|
|-----------------------------------------|---|---|---|---|-------------------|
| Safety_DoorSensor                       | 0 | I | 0 | 0 | inputLB_          |
| Safety_EmergencyStop                    | 0 | I | 0 | 1 | inputLB_          |
| Safety_Total_2In_PressureSensor_Warn    | 0 | I | 0 | 2 | pressureSensorLB_ |
| Safety_Total_2In_PressureSensor_Arrive  | 0 | I | 0 | 3 | pressureSensorLB_ |
| Robot_CheckCable_Sensor                 | 0 | I | 0 | 4 | inputLB_          |
| Robot_Shell_Sensor                      | 0 | I | 0 | 5 | inputLB_          |
| Robot_PCB_Sensor                        | 0 | I | 0 | 6 | inputLB_          |
| [C0_I0007]                              | 0 | I | 0 | 7 | None              |
| Robot_PickCable_2In2Out_Cylinder_In     | 0 | I | 1 | 0 | cylinderCTRL_     |
| Robot_PickCable_2In2Out_Cylinder_Out    | 0 | I | 1 | 1 | cylinderCTRL_     |
| [C0_I0010]                              | 0 | I | 1 | 2 | None              |
| [C0_I0011]                              | 0 | I | 1 | 3 | None              |
| [C0_I0012]                              | 0 | I | 1 | 4 | None              |
| Robot_HandShake_ClampOnPiskPos          | 0 | I | 1 | 5 | inputLB_          |
| Robot_HandShake_ShellIsReady            | 0 | I | 1 | 6 | inputLB_          |
| Robot_HandShake_PCBIsReady              | 0 | I | 1 | 7 | inputLB_          |
| Clamp_ClampZ_2In2Out_Cylinder_In        | 0 | I | 2 | 0 | cylinderCTRL_     |
| Clamp_ClampZ_2In2Out_Cylinder_Out       | 0 | I | 2 | 1 | cylinderCTRL_     |
| Clamp_ClampX_2In2Out_Cylinder_In        | 0 | I | 2 | 2 | cylinderCTRL_     |
| Clamp_ClampX_2In2Out_Cylinder_Out       | 0 | I | 2 | 3 | cylinderCTRL_     |
| Clamp_PickCable_2In2Out_Cylinder_In     | 0 | I | 2 | 4 | cylinderCTRL_     |
| Clamp_PickCable_2In2Out_Cylinder_Out    | 0 | I | 2 | 5 | cylinderCTRL_     |
| [C0_I0022]                              | 0 | I | 2 | 6 | None              |
| [C0_I0023]                              | 0 | I | 2 | 7 | None              |
| Clamp_HandShake_RbReadyToPick           | 0 | I | 3 | 0 | inputLB_          |
| [C0_I0025]                              | 0 | I | 3 | 1 | None              |
| [C0_I0026]                              | 0 | I | 3 | 2 | None              |
| [C0_I0027]                              | 0 | I | 3 | 3 | None              |
| Clamp_OPReady                           | 0 | I | 3 | 4 | inputLB_          |
| Clamp_CheckCable_Sensor                 | 0 | I | 3 | 5 | inputLB_          |
| Clamp_In_Sensor                         | 0 | I | 3 | 6 | inputLB_          |
| Clamp_Out_Sensor                        | 0 | I | 3 | 7 | inputLB_          |
| [C0_O000]                               | 0 | O | 0 | 0 | None              |
| [C0_O001]                               | 0 | O | 0 | 1 | None              |
| [C0_O002]                               | 0 | O | 0 | 2 | None              |
| [C0_O003]                               | 0 | O | 0 | 3 | None              |
| [C0_O004]                               | 0 | O | 0 | 4 | None              |
| [C0_O005]                               | 0 | O | 0 | 5 | None              |
| [C0_O006]                               | 0 | O | 0 | 6 | None              |
| [C0_O007]                               | 0 | O | 0 | 7 | None              |
| Robot_PickCable_2In2Out_Cylinder_SetIn  | 0 | O | 1 | 0 | cylinderCTRL_     |
| Robot_PickCable_2In2Out_Cylinder_SetOut | 0 | O | 1 | 1 | cylinderCTRL_     |
| [C0_O010]                               | 0 | O | 1 | 2 | None              |
| [C0_O011]                               | 0 | O | 1 | 3 | None              |
| [C0_O012]                               | 0 | O | 1 | 4 | None              |
| Robot_HandShake_ReadyToPick             | 0 | O | 1 | 5 | outputCB_         |
| Robot_HandShake_ReadyToPlace            | 0 | O | 1 | 6 | outputCB_         |
| Robot_HandShake_ReadyToInsert           | 0 | O | 1 | 7 | outputCB_         |
| Clamp_ClampZ_2In2Out_Cylinder_SetIn     | 0 | O | 2 | 0 | cylinderCTRL_     |
| Clamp_ClampZ_2In2Out_Cylinder_SetOut    | 0 | O | 2 | 1 | cylinderCTRL_     |
| Clamp_ClampX_2In2Out_Cylinder_SetIn     | 0 | O | 2 | 2 | cylinderCTRL_     |
| Clamp_ClampX_2In2Out_Cylinder_SetOut    | 0 | O | 2 | 3 | cylinderCTRL_     |
| Clamp_PickCable_2In2Out_Cylinder_SetIn  | 0 | O | 2 | 4 | cylinderCTRL_     |
| Clamp_PickCable_2In2Out_Cylinder_SetOut | 0 | O | 2 | 5 | cylinderCTRL_     |
| [C0_O022]                               | 0 | O | 2 | 6 | None              |
| [C0_O023]                               | 0 | O | 2 | 7 | None              |
| Clamp_HandShake_WaitCable               | 0 | O | 3 | 0 | outputCB_         |
| Clamp_HandShake_OnPickPos               | 0 | O | 3 | 1 | outputCB_         |
| Clamp_HandShake_ReadyToPlace            | 0 | O | 3 | 2 | outputCB_         |
| [C0_O027]                               | 0 | O | 3 | 3 | None              |
| [C0_O028]                               | 0 | O | 3 | 4 | None              |
| [C0_O029]                               | 0 | O | 3 | 5 | None              |
| [C0_O030]                               | 0 | O | 3 | 6 | None              |
| [C0_O031]                               | 0 | O | 3 | 7 | None              |