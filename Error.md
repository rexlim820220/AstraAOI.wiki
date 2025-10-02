以下是針對您的要求生成的 GitLab Markdown Issue。您可以將其複製並粘貼到 GitLab 的 Issue 頁面。

````markdown
## 整合新版本 `ShareLibraries` 到現有的 `TestCsharpMotion` 專案中

### 描述
將原有的 `ShareLibraries` 整合進現有的 `TestCsharpMotion.sln` 專案中，並取代原本的 `SharedLibraries` 目錄。新版本的 `ShareLibraries` 包含更多子目錄和檔案，並且可能包含一些額外的測試和資源檔案。需要確保現有專案中的 I/O 管理、手臂控制、感測器檢查和狀態機能夠無縫整合至新版本的 `ShareLibraries` 中。

### 目標
1. **整合新 `ShareLibraries` 目錄**：將新版本的 `ShareLibraries` 複製到專案目錄，並刪除無用檔案。
2. **更新 `.csproj` 引用**：修改 `TestCsharpMotion.csproj` 來引用新版本的 `ShareLibraries` 中的子專案。
3. **更新命名空間和類別引用**：檢查並更新所有 `.cs` 檔案中的命名空間，確保與新版本 `ShareLibraries` 的一致性。
4. **處理第三方 DLL 依賴**：將缺少的 DLL 依賴（如 `AdvMotAPI.dll`、`Basler.Pylon.dll`）添加到專案中，並確保它們被複製到輸出目錄。
5. **測試自動化流程**：確保新的自動化流程（例如手臂從位置 A 夾取物品、移動到 B 拍照、移動到 C 放置並觸發報警）能夠正常運作。

### 步驟

1. **複製新 `ShareLibraries` 目錄**：
   - 複製新版本的 `ShareLibraries` 目錄到 `D:\TestCsharpMotion\SharedLibraries`，並覆蓋原有版本。
   - 刪除無用檔案（如 `pingme.txt`）。

2. **更新 `TestCsharpMotion.csproj` 的專案引用**：
   - 在 `.csproj` 檔案中，將所有 `ShareLibraries` 模組更新為新的子專案引用（例如 `mtd-share-lib-iocontrol`、`mtd-share-lib-motorcontrol` 等）。
   - 具體修改如下：
     ```xml
     <ItemGroup>
       <ProjectReference Include="..\SharedLibraries\mtd-share-lib-iocontrol\IoControl.csproj" />
       <ProjectReference Include="..\SharedLibraries\mtd-share-lib-motorcontrol\MotorControl.csproj" />
       <ProjectReference Include="..\SharedLibraries\mtd-share-lib-mtdcomponent\MtdComponent.csproj" />
       <ProjectReference Include="..\SharedLibraries\mtd-share-lib-mtdcv\MtdCV.csproj" />
       <ProjectReference Include="..\SharedLibraries\mtd-share-lib-mtdframework\MtdFramework.csproj" />
       <ProjectReference Include="..\SharedLibraries\mtd-share-lib-mtdlibrary\MtdLibrary.csproj" />
       <ProjectReference Include="..\SharedLibraries\mtd-share-lib-mtdstatemachine\MtdStateMachine.csproj" />
       <ProjectReference Include="..\SharedLibraries\mtd-share-lib-robotuilibrary\RobotUiLibrary\RobotUiLibrary.csproj" />
       <ProjectReference Include="..\SharedLibraries\MtdElectricCylinder\MtdElectricCylinder.csproj" />
       <ProjectReference Include="..\SharedLibraries\MtdElectricGripper\MtdElectricGripper.csproj" />
       <ProjectReference Include="..\SharedLibraries\MtdLibrary.Data\MtdLibrary.Data.csproj" />
       <ProjectReference Include="..\SharedLibraries\MtdLibrary.DisplayControl.Base\MtdLibrary.DisplayControl.Base.csproj" />
       <ProjectReference Include="..\SharedLibraries\MtdLibrary.MqttComm\MtdLibrary.MqttComm.csproj" />
       <ProjectReference Include="..\SharedLibraries\MtdLibrary.Tool\MtdLibrary.Tool.csproj" />
       <ProjectReference Include="..\SharedLibraries\MtdMotionTableControl\MtdMotionTableControl.csproj" />
       <ProjectReference Include="..\SharedLibraries\MtdMotorControl\MtdMotorControl.csproj" />
       <ProjectReference Include="..\SharedLibraries\RobotMath\RobotMath.csproj" />
       <ProjectReference Include="..\SharedLibraries\AdvMotProject\AdvMotProject.csproj" />
     </ItemGroup>
     ```

3. **更新命名空間和類別引用**：
   - 檢查 `IOManager.cs`、`ArmController.cs`、`SensorManager.cs`、`StateMachine.cs` 和 `Assem_Form.cs` 中的 `using` 陳述，並更新為新版本的命名空間（如 `MtdIOControl`）。
     - 例如，將 `using IoControl;` 改為 `using MtdIOControl;`。

4. **處理第三方 DLL 依賴**：
   - 在 `TestCsharpMotion.csproj` 中，將 DLL 複製到輸出目錄：
     ```xml
     <ItemGroup>
       <Content Include="..\SharedLibraries\mtd-share-lib-iocontrol\lib\AdvMotAPI.dll" CopyToOutputDirectory="PreserveNewest" />
       <Content Include="..\SharedLibraries\mtd-share-lib-iocontrol\lib\Automation.BDaq.dll" CopyToOutputDirectory="PreserveNewest" />
       <!-- 其他 DLL 類似 -->
     </ItemGroup>
     ```

5. **更新 `IOTable.csv` 和 I/O 邏輯**：
   - 檢查並更新 `IOManager.cs` 中的 `IOTable.cs` 引用，確保能夠正確載入新的 CSV 文件。

6. **更新 UI 和硬體 UI 結構**：
   - 更新 `Assem_Form.cs`，使用新 `ShareLibraries` 中的 UI 控制項（如 `CylinderControl.cs`、`PressureSensorLabel.cs`）。

7. **更新運動和視覺邏輯**：
   - 在 `ArmController.cs` 中，更新為使用新的 `MotorControl.cs`。
   - 在 `SensorManager.cs` 中，更新為使用新的 `HikCamera.cs`。

8. **更新狀態機和錯誤處理**：
   - 在 `StateMachine.cs` 中，使用新版本的錯誤處理庫（如 `ErrorTable.cs`、`ErrMsg.cs`）。

9. **建置與測試**：
   - 執行 `dotnet clean && dotnet restore && dotnet build TestCsharpMotion.sln`。
   - 測試自動化流程，確保手臂移動、拍照和報警等功能正常。

10. **文件更新**：
    - 更新 `README.md`，記錄新版本 `ShareLibraries` 的整合方法。

### 風險與建議
- **風險**：
  - 新版本的備份（`mtd-share-lib-robotuilibrary_BK`）可能不穩定，優先使用主要模組。
  - DLL 依賴未配置正確可能會導致運行時錯誤。
  - 如果新模組介面變更，需更新現有程式碼。
- **建議**：
  - 測試整合前，先建置新版本 `ShareLibraries.sln` 以確保所有 DLL 正常生成。
  - 使用虛擬 I/O 卡和虛擬機器進行測試，避免硬體依賴。

### 相關檔案
- `TestCsharpMotion.sln`
- `TestCsharpMotion.csproj`
- `Assem_Form.cs`
- `IOManager.cs`
- `ArmController.cs`
- `SensorManager.cs`
- `StateMachine.cs`
- `IOTable.csv`

### 優先級
- 高

### 預計完成時間
- 1-2 小時（視 DLL 依賴複雜度而定）

---

請協助處理相關調整，並在測試完成後提供反饋。謝謝！
````

這份 Issue 記錄了整合過程的步驟，並指出了需要關注的風險和建議。您可以根據需求進行調整或補充。
