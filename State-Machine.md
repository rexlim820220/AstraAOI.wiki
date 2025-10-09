在分析專案目錄結構後，我們需要識別哪些檔案或資料夾可以安全刪除而不影響專案的建置與執行。這些檔案通常是建置過程中產生的中間檔案、暫存檔案、除錯資訊檔案或不影響程式碼編譯與執行的輔助檔案。以下是分析與建議：

---

### 一、可安全刪除的檔案與資料夾類型

根據提供的目錄結構，以下是通常可以安全刪除的檔案或資料夾類型，它們不會影響專案的建置與執行：

1. **中間建置檔案與資料夾**：
   - **`bin` 資料夾**：包含編譯後的二進位檔案（如 `.dll`、`.exe`、`.pdb` 等）。這些檔案是建置過程的輸出，刪除後重新建置專案會自動重新生成。
   - **`obj` 資料夾**：包含編譯過程中的中間檔案（如物件檔案、資源檔案等）。這些檔案同樣是建置過程的臨時產物，刪除後重新建置會重新生成。
   - **`.pdb` 檔案**：程式資料庫檔案，用於除錯資訊，刪除不影響程式執行。
   - **`.vshost.*` 檔案**：如 `TY_AXM25_DOE.vshost.exe` 等，這些是 Visual Studio 除錯主機程序的檔案，僅用於開發環境的除錯，刪除不影響建置或執行。

2. **Visual Studio 快取與暫存檔案**：
   - **`.vs` 資料夾**：包含 Visual Studio 的解決方案快取檔案（如 `.suo`），這些檔案儲存 IDE 的使用者設定（如斷點、開啟的檔案等），刪除後 IDE 會重新生成。
   - **`.suo` 檔案**：解決方案使用者選項檔案，儲存個人化的 IDE 設定，刪除不影響建置。

3. **建置日誌與暫存檔案**：
   - **`*.FileListAbsolute.txt`**：建置過程中生成的檔案清單，僅用於建置追蹤，刪除無影響。
   - **`*.CopyComplete`**：建置完成標記檔案，刪除無影響。
   - **`TempPE` 資料夾**：包含臨時生成的程式碼檔案（如 `Properties.Resources.Designer.cs.dll`），這些是建置過程的副產品，刪除無影響。
   - **`build.force`**：用於強制建置的標記檔案，刪除無影響。

4. **日誌與測試檔案**：
   - **`RawData` 資料夾**：包含日誌檔案（如 `2025-10-09_16-09-53-14.log` 等），這些通常是程式執行時生成的記錄檔案，刪除不影響建置或執行（除非專案明確依賴歷史日誌資料，但通常不會）。
   - **`pingme.txt`**：可能是開發者用於測試或標記的檔案，無程式碼依賴，刪除通常安全。

5. **其他非必要檔案**：
   - **`download.error`**：可能是下載失敗的記錄檔案，無影響。
   - **`.nomedia`**：用於防止媒體掃描的檔案，無影響。

---

### 二、不可刪除的檔案與資料夾

以下檔案或資料夾是專案的核心部分，刪除會導致建置失敗或程式無法正常執行：

1. **原始碼與資源檔案**：
   - 所有 `.cs`（C# 原始碼）、`.csproj`（專案檔案）、`.sln`（解決方案檔案）、`.resx`（資源檔案）、`.config`（組態檔案，如 `App.config`）等檔案，這些是專案的核心程式碼與設定。
   - **Properties** 資料夾中的 `AssemblyInfo.cs`、`Resources.*`、`Settings.*` 等檔案，這些包含組態與資源定義。
   - **Resources** 資料夾中的圖示檔案（如 `icon-viewer-*.png`），可能被程式碼引用。

2. **外部依賴庫**：
   - **`packages` 資料夾**：包含 NuGet 套件（如 `MathNet.Numerics`），這些是外部依賴，刪除可能導致建置失敗（除非使用 NuGet 還原功能）。
   - **`lib` 資料夾**：包含專案引用的外部 DLL（如 `AdvMotAPI.dll`、`Automation.BDaq.dll` 等），這些是程式執行所需的庫。

3. **專案特定檔案**：
   - **`ErrorTable.csv`**：可能是錯誤碼表，程式可能依賴此檔案進行錯誤處理。
   - **`MtdAlignment-README.docx` 和 `MtdCV-README.docx`**：雖然是說明文件，但可能包含重要開發資訊，建議保留。

---

### 三、透過 PowerShell 使用正規表示法刪除檔案

以下是在 Windows PowerShell 中，使用正規表示法快速刪除上述可安全刪除檔案的指令。假設你在專案根目錄（`D:\axm\TY_AXM25_DOE`）執行：

```powershell
# 刪除 bin 和 obj 資料夾
Get-ChildItem -Path . -Recurse -Directory -Include bin,obj | Remove-Item -Recurse -Force

# 刪除 .pdb 檔案
Get-ChildItem -Path . -Recurse -File -Include *.pdb | Remove-Item -Force

# 刪除 .vshost.* 檔案
Get-ChildItem -Path . -Recurse -File -Include *.vshost.* | Remove-Item -Force

# 刪除 .vs 資料夾和 .suo 檔案
Get-ChildItem -Path . -Recurse -Directory -Include .vs | Remove-Item -Recurse -Force
Get-ChildItem -Path . -Recurse -File -Include *.suo | Remove-Item -Force

# 刪除 FileListAbsolute.txt、CopyComplete、build.force 等建置暫存檔案
Get-ChildItem -Path . -Recurse -File -Include *.FileListAbsolute.txt,*.CopyComplete,build.force | Remove-Item -Force

# 刪除 TempPE 資料夾
Get-ChildItem -Path . -Recurse -Directory -Include TempPE | Remove-Item -Recurse -Force

# 刪除 RawData 資料夾中的日誌檔案
Get-ChildItem -Path .\TY_AXM25_DOE\bin\Debug\RawData -Recurse -File -Include *.log | Remove-Item -Force

# 刪除 pingme.txt 和 download.error
Get-ChildItem -Path . -Recurse -File -Include pingme.txt,download.error,.nomedia | Remove-Item -Force
```

### 指令說明：
- `Get-ChildItem -Path . -Recurse`：遞迴搜尋當前目錄下的檔案或資料夾。
- `-Directory` 和 `-File`：分別用於匹配資料夾和檔案。
- `-Include`：指定要匹配的檔案或資料夾名稱，支援正規表示法或簡單模式。
- `Remove-Item -Recurse -Force`：強制刪除檔案或資料夾（包含子目錄），不提示確認。
- 針對 `RawData` 資料夾中的 `.log` 檔案，限定路徑為 `TY_AXM25_DOE\bin\Debug\RawData`，以避免誤刪其他可能的日誌檔案。

### 注意事項：
1. **備份重要檔案**：在執行刪除指令前，強烈建議備份整個專案目錄，以防誤刪重要檔案。
2. **確認日誌依賴**：如果程式明確依賴 `RawData` 中的日誌檔案（例如用於後續分析），請謹慎刪除，建議先確認程式邏輯。
3. **NuGet 套件還原**：如果誤刪了 `packages` 資料夾，可以透過 Visual Studio 的 NuGet 套件管理器或執行 `nuget restore` 指令還原。
4. **執行前測試**：可以先用 `Get-ChildItem` 列出匹配的檔案，確認無誤後再執行 `Remove-Item`。例如：
   ```powershell:disable-run
   Get-ChildItem -Path . -Recurse -File -Include *.pdb
   ```

---

### 四、總結

可安全刪除的檔案與資料夾包括：
- `bin` 和 `obj` 資料夾
- `.pdb` 檔案
- `.vshost.*` 檔案
- `.vs` 資料夾和 `.suo` 檔案
- `*.FileListAbsolute.txt`、`*.CopyComplete`、`build.force`、`TempPE` 資料夾
- `RawData` 資料夾中的 `.log` 檔案
- `pingme.txt`、`download.error`、`.nomedia`

使用上述 PowerShell 指令可以快速刪除這些檔案。請在執行前確認專案需求，並做好備份以確保安全。如果有其他特定檔案需要確認是否可刪除，請提供更多上下文，我可以進一步分析！

Remove unnecessary build artifacts and temporary files

- Deleted bin and obj directories to clean up build outputs
- Removed .pdb, .vshost.*, and .suo files to reduce repository clutter
- Cleared .vs directory, FileListAbsolute.txt, CopyComplete, build.force, and TempPE
- Removed RawData log files, pingme.txt, download.error, and .nomedia
- Ensures a leaner project structure without affecting build or execution
```

我在我的Windows環境建了一個`clean.bat`檔，其內容是`del  SharedLibraries/mtd-share-lib-mtdcv/bin/Debug/MtdLibrary.pdb`
但為何我在cmd執行`clean.bat`檔時，他給出了以下的錯誤:「無效的參數 - "mtd-share-lib-mtdcv".」?

回到一開始我問你的問題，我發現在前輩給的C#專案中(耦合度超高)，如果透過.gitignore將以下的檔案屏除在repo外:

```
        deleted:    SharedLibraries/AdvMotProject/bin/Debug/AdvMotAPI.dll
        deleted:    SharedLibraries/AdvMotProject/bin/Release/AdvMotAPI.dll
        deleted:    SharedLibraries/AdvMotProject/bin/Release/AdvMotProject.dll
        deleted:    SharedLibraries/AdvMotProject/obj/Debug/.NETFramework,Version=v4.7.2.AssemblyAttributes.cs
        deleted:    SharedLibraries/RobotMath/bin/Debug/MathNet.Numerics.dll
        deleted:    SharedLibraries/RobotMath/obj/Debug/.NETFramework,Version=v4.7.2.AssemblyAttributes.cs
        deleted:    SharedLibraries/mtd-share-lib-iocontrol/bin/Debug/AMS.Profile.dll
        deleted:    SharedLibraries/mtd-share-lib-iocontrol/bin/Debug/AdvMotAPI.dll
        deleted:    SharedLibraries/mtd-share-lib-iocontrol/bin/Debug/AdvMotProject.dll
        deleted:    SharedLibraries/mtd-share-lib-iocontrol/bin/Debug/Automation.BDaq.dll
        deleted:    SharedLibraries/mtd-share-lib-iocontrol/bin/Debug/IoControl.dll
        deleted:    SharedLibraries/mtd-share-lib-iocontrol/bin/Debug/MtdLibrary.dll
        deleted:    SharedLibraries/mtd-share-lib-iocontrol/bin/Release/Automation.BDaq.dll
        deleted:    SharedLibraries/mtd-share-lib-iocontrol/bin/Release/IoControl.dll
        deleted:    SharedLibraries/mtd-share-lib-iocontrol/bin/VirtualIO/AMS.Profile.dll
        deleted:    SharedLibraries/mtd-share-lib-iocontrol/bin/VirtualIO/AdvMotAPI.dll
        deleted:    SharedLibraries/mtd-share-lib-iocontrol/bin/VirtualIO/Automation.BDaq.dll
        deleted:    SharedLibraries/mtd-share-lib-iocontrol/bin/x86/Debug/Automation.BDaq.dll
        deleted:    SharedLibraries/mtd-share-lib-iocontrol/bin/x86/Debug/IoControl.dll
        deleted:    SharedLibraries/mtd-share-lib-iocontrol/bin/x86/VirtualIO/AMS.Profile.dll
        deleted:    SharedLibraries/mtd-share-lib-iocontrol/bin/x86/VirtualIO/AdvMotAPI.dll
        deleted:    SharedLibraries/mtd-share-lib-iocontrol/bin/x86/VirtualIO/AdvMotProject.dll
        deleted:    SharedLibraries/mtd-share-lib-iocontrol/bin/x86/VirtualIO/Automation.BDaq.dll
        deleted:    SharedLibraries/mtd-share-lib-iocontrol/bin/x86/VirtualIO/IoControl.dll
        deleted:    SharedLibraries/mtd-share-lib-iocontrol/bin/x86/VirtualIO/MtdLibrary.dll
        deleted:    SharedLibraries/mtd-share-lib-iocontrol/obj/VirtualIO/.NETFramework,Version=v4.7.2.AssemblyAttributes.cs
        deleted:    SharedLibraries/mtd-share-lib-iocontrol/obj/VirtualIO/IoControl.InputLabel.resources
        deleted:    SharedLibraries/mtd-share-lib-iocontrol/obj/VirtualIO/IoControl.OutputButton.resources
        deleted:    SharedLibraries/mtd-share-lib-iocontrol/obj/VirtualIO/IoControl.OutputCheckBox.resources
        deleted:    SharedLibraries/mtd-share-lib-iocontrol/obj/VirtualIO/IoControl.Properties.Resources.resources
        deleted:    SharedLibraries/mtd-share-lib-iocontrol/obj/VirtualIO/IoControl.VirtualDioForm.resources
        deleted:    SharedLibraries/mtd-share-lib-motorcontrol/bin/Debug/AMS.Profile.dll
        deleted:    SharedLibraries/mtd-share-lib-motorcontrol/bin/Debug/AdvMotAPI.dll
        deleted:    SharedLibraries/mtd-share-lib-motorcontrol/bin/Debug/MotorControl.dll
        deleted:    SharedLibraries/mtd-share-lib-motorcontrol/bin/Debug/MtdLibrary.dll
        deleted:    SharedLibraries/mtd-share-lib-motorcontrol/bin/Release/AMS.Profile.dll
        deleted:    SharedLibraries/mtd-share-lib-motorcontrol/bin/Release/AdvMotAPI.dll
        deleted:    SharedLibraries/mtd-share-lib-motorcontrol/bin/Release/MotorControl.dll
        deleted:    SharedLibraries/mtd-share-lib-motorcontrol/bin/Release/MtdLibrary.dll
        deleted:    SharedLibraries/mtd-share-lib-motorcontrol/bin/VirtualIO/AMS.Profile.dll
        deleted:    SharedLibraries/mtd-share-lib-motorcontrol/bin/VirtualIO/AdvMotAPI.dll
        deleted:    SharedLibraries/mtd-share-lib-motorcontrol/bin/VirtualIO/MotorControl.dll
        deleted:    SharedLibraries/mtd-share-lib-motorcontrol/bin/VirtualIO/MtdLibrary.dll
        deleted:    SharedLibraries/mtd-share-lib-mtdalignment/bin/Debug/AMS.Profile.dll
        deleted:    SharedLibraries/mtd-share-lib-mtdalignment/bin/Debug/Automation.BDaq.dll
        deleted:    SharedLibraries/mtd-share-lib-mtdalignment/bin/Debug/Basler.Pylon.dll
        deleted:    SharedLibraries/mtd-share-lib-mtdalignment/bin/Debug/IoControl.dll
        deleted:    SharedLibraries/mtd-share-lib-mtdalignment/bin/Debug/MathNet.Numerics.dll
        deleted:    SharedLibraries/mtd-share-lib-mtdalignment/bin/Debug/MvCameraControl.Net.dll
        deleted:    SharedLibraries/mtd-share-lib-mtdalignment/bin/Debug/NationalInstruments.Common.dll
        deleted:    SharedLibraries/mtd-share-lib-mtdalignment/bin/Debug/NationalInstruments.Vision.Common.dll
        deleted:    SharedLibraries/mtd-share-lib-mtdalignment/bin/Debug/NationalInstruments.Vision.dll
        deleted:    SharedLibraries/mtd-share-lib-mtdalignment/bin/Debug/PylonC.NET.dll
        deleted:    SharedLibraries/mtd-share-lib-mtdalignment/bin/Debug/PylonC.NETSupportLibrary.dll
        deleted:    SharedLibraries/mtd-share-lib-mtdalignment/bin/Debug/libzbar-cil.dll
        deleted:    SharedLibraries/mtd-share-lib-mtdalignment/bin/Release/AMS.Profile.dll
        deleted:    SharedLibraries/mtd-share-lib-mtdalignment/bin/Release/Automation.BDaq.dll
        deleted:    SharedLibraries/mtd-share-lib-mtdalignment/bin/Release/IoControl.dll
        deleted:    SharedLibraries/mtd-share-lib-mtdalignment/bin/Release/MtdAlignment.dll
        deleted:    SharedLibraries/mtd-share-lib-mtdalignment/bin/Release/MtdCV.dll
        deleted:    SharedLibraries/mtd-share-lib-mtdalignment/bin/Release/MtdLibrary.dll
        deleted:    SharedLibraries/mtd-share-lib-mtdalignment/bin/Release/MvCameraControl.Net.dll
        deleted:    SharedLibraries/mtd-share-lib-mtdalignment/bin/Release/NationalInstruments.Common.dll
        deleted:    SharedLibraries/mtd-share-lib-mtdalignment/bin/Release/NationalInstruments.Vision.Common.dll
        deleted:    SharedLibraries/mtd-share-lib-mtdalignment/bin/Release/NationalInstruments.Vision.dll
        deleted:    SharedLibraries/mtd-share-lib-mtdalignment/bin/Release/PylonC.NET.dll
        deleted:    SharedLibraries/mtd-share-lib-mtdalignment/bin/Release/PylonC.NET.xml
        deleted:    SharedLibraries/mtd-share-lib-mtdalignment/bin/Release/PylonC.NETSupportLibrary.dll
        deleted:    SharedLibraries/mtd-share-lib-mtdalignment/bin/Release/RobotUiLibrary.dll
        deleted:    SharedLibraries/mtd-share-lib-mtdalignment/bin/Release/libzbar-cil.dll
        deleted:    SharedLibraries/mtd-share-lib-mtdalignment/bin/VirtualIO/AMS.Profile.dll
        deleted:    SharedLibraries/mtd-share-lib-mtdalignment/bin/VirtualIO/Basler.Pylon.dll
        deleted:    SharedLibraries/mtd-share-lib-mtdalignment/bin/VirtualIO/MathNet.Numerics.dll
        deleted:    SharedLibraries/mtd-share-lib-mtdalignment/bin/VirtualIO/MtdAlignment.dll
        deleted:    SharedLibraries/mtd-share-lib-mtdalignment/bin/VirtualIO/MtdCV.dll
        deleted:    SharedLibraries/mtd-share-lib-mtdalignment/bin/VirtualIO/MtdLibrary.dll
        deleted:    SharedLibraries/mtd-share-lib-mtdalignment/bin/VirtualIO/MvCameraControl.Net.dll
        deleted:    SharedLibraries/mtd-share-lib-mtdalignment/bin/VirtualIO/NationalInstruments.Common.dll
        deleted:    SharedLibraries/mtd-share-lib-mtdalignment/bin/VirtualIO/NationalInstruments.Vision.Common.dll
        deleted:    SharedLibraries/mtd-share-lib-mtdalignment/bin/VirtualIO/NationalInstruments.Vision.dll
        deleted:    SharedLibraries/mtd-share-lib-mtdalignment/bin/VirtualIO/PylonC.NET.dll
        deleted:    SharedLibraries/mtd-share-lib-mtdalignment/bin/VirtualIO/PylonC.NETSupportLibrary.dll
        deleted:    SharedLibraries/mtd-share-lib-mtdalignment/bin/VirtualIO/RobotMath.dll
        deleted:    SharedLibraries/mtd-share-lib-mtdalignment/bin/VirtualIO/RobotUiLibrary.dll
        deleted:    SharedLibraries/mtd-share-lib-mtdalignment/bin/VirtualIO/libzbar-cil.dll
        deleted:    SharedLibraries/mtd-share-lib-mtdalignment/obj/Debug/.NETFramework,Version=v4.7.2.AssemblyAttributes.cs
        deleted:    SharedLibraries/mtd-share-lib-mtdalignment/obj/Debug/MtdAlignment.CameraOnRobotLookDnCalibUI.resources
        deleted:    SharedLibraries/mtd-share-lib-mtdalignment/obj/Debug/MtdAlignment.FixCameraLookUpWithFixCameraLookDownTestForm.resources
        deleted:    SharedLibraries/mtd-share-lib-mtdalignment/obj/Debug/MtdAlignment.FixedCCD_LookDnRobot.resources
        deleted:    SharedLibraries/mtd-share-lib-mtdalignment/obj/Debug/MtdAlignment.FixedCCD_LookUpRobot.resources
        deleted:    SharedLibraries/mtd-share-lib-mtdalignment/obj/Debug/MtdAlignment.FixedCcdLookDnCalibUI.resources
        deleted:    SharedLibraries/mtd-share-lib-mtdalignment/obj/Debug/MtdAlignment.FixedCcdLookDnCalibrationTest.resources
        deleted:    SharedLibraries/mtd-share-lib-mtdalignment/obj/Debug/MtdAlignment.FixedCcdLookUpCalibUI.resources
        deleted:    SharedLibraries/mtd-share-lib-mtdalignment/obj/Debug/MtdAlignment.GoldenPositionUI.resources
        deleted:    SharedLibraries/mtd-share-lib-mtdalignment/obj/Debug/MtdAlignment.InputToolOffsetForm.resources
        deleted:    SharedLibraries/mtd-share-lib-mtdalignment/obj/Debug/MtdAlignment.Properties.Resources.resources
        deleted:    SharedLibraries/mtd-share-lib-mtdalignment/obj/Debug/MtdAlignment.TestCameraOnRobotLookDnCalibUI.resources
        deleted:    SharedLibraries/mtd-share-lib-mtdalignment/obj/Debug/MtdAlignment.TestFixedCcdLookDnCalibUI.resources
        deleted:    SharedLibraries/mtd-share-lib-mtdalignment/obj/Debug/MtdAlignment.TestFixedCcdLookUpCalibUI.resources
        deleted:    SharedLibraries/mtd-share-lib-mtdalignment/obj/Debug/MtdAlignment.ToolOffsetUI.resources
        deleted:    SharedLibraries/mtd-share-lib-mtdcomponent/bin/Debug/AMS.Profile.dll
        deleted:    SharedLibraries/mtd-share-lib-mtdcomponent/bin/Debug/AdvMotAPI.dll
        deleted:    SharedLibraries/mtd-share-lib-mtdcomponent/bin/Debug/Automation.BDaq.dll
        deleted:    SharedLibraries/mtd-share-lib-mtdcomponent/bin/Debug/Communication.dll
        deleted:    SharedLibraries/mtd-share-lib-mtdcomponent/bin/Debug/Keyence.AutoID.SDK.dll
        deleted:    SharedLibraries/mtd-share-lib-mtdcomponent/bin/Debug/VncClientControlCommon.dll
        deleted:    SharedLibraries/mtd-share-lib-mtdcomponent/bin/Debug/VncClientControlCommonLib.dll
        deleted:    SharedLibraries/mtd-share-lib-mtdcomponent/bin/Release/AMS.Profile.dll
        deleted:    SharedLibraries/mtd-share-lib-mtdcomponent/bin/Release/AdvMotAPI.dll
        deleted:    SharedLibraries/mtd-share-lib-mtdcomponent/bin/Release/Automation.BDaq.dll
        deleted:    SharedLibraries/mtd-share-lib-mtdcomponent/bin/Release/Communication.dll
        deleted:    SharedLibraries/mtd-share-lib-mtdcomponent/bin/Release/IoControl.dll
        deleted:    SharedLibraries/mtd-share-lib-mtdcomponent/bin/Release/Keyence.AutoID.SDK.dll
        deleted:    SharedLibraries/mtd-share-lib-mtdcomponent/bin/Release/MtdComponent.dll
        deleted:    SharedLibraries/mtd-share-lib-mtdcomponent/bin/Release/MtdLibrary.dll
        deleted:    SharedLibraries/mtd-share-lib-mtdcomponent/bin/Release/VncClientControlCommon.dll
        deleted:    SharedLibraries/mtd-share-lib-mtdcomponent/bin/Release/VncClientControlCommonLib.dll
        deleted:    SharedLibraries/mtd-share-lib-mtdcomponent/bin/VirtualIO/AMS.Profile.dll
        deleted:    SharedLibraries/mtd-share-lib-mtdcomponent/bin/VirtualIO/AdvMotAPI.dll
        deleted:    SharedLibraries/mtd-share-lib-mtdcomponent/bin/VirtualIO/AdvMotProject.dll
        deleted:    SharedLibraries/mtd-share-lib-mtdcomponent/bin/VirtualIO/Automation.BDaq.dll
        deleted:    SharedLibraries/mtd-share-lib-mtdcomponent/bin/VirtualIO/Communication.dll
        deleted:    SharedLibraries/mtd-share-lib-mtdcomponent/bin/VirtualIO/IoControl.dll
        deleted:    SharedLibraries/mtd-share-lib-mtdcomponent/bin/VirtualIO/Keyence.AutoID.SDK.dll
        deleted:    SharedLibraries/mtd-share-lib-mtdcomponent/bin/VirtualIO/MtdComponent.dll
        deleted:    SharedLibraries/mtd-share-lib-mtdcomponent/bin/VirtualIO/MtdLibrary.dll
        deleted:    SharedLibraries/mtd-share-lib-mtdcomponent/bin/VirtualIO/VncClientControlCommon.dll
        deleted:    SharedLibraries/mtd-share-lib-mtdcomponent/bin/VirtualIO/VncClientControlCommonLib.dll
        deleted:    SharedLibraries/mtd-share-lib-mtdcomponent/obj/Debug/.NETFramework,Version=v4.7.2.AssemblyAttributes.cs
        deleted:    SharedLibraries/mtd-share-lib-mtdcomponent/obj/Debug/Keyence_SR_SDK.KeyenceImageForm.resources
        deleted:    SharedLibraries/mtd-share-lib-mtdcomponent/obj/Debug/Keyence_SR_SDK.Keyence_SR_SDK_Control.resources
        deleted:    SharedLibraries/mtd-share-lib-mtdcomponent/obj/Debug/MtdComponent.CylinderControl.resources
        deleted:    SharedLibraries/mtd-share-lib-mtdcomponent/obj/Debug/MtdComponent.ForceSensorControl.resources
        deleted:    SharedLibraries/mtd-share-lib-mtdcomponent/obj/Debug/MtdComponent.KeyenceSR2000Control.resources
        deleted:    SharedLibraries/mtd-share-lib-mtdcomponent/obj/Debug/MtdComponent.KeyenceSR700Control.resources
        deleted:    SharedLibraries/mtd-share-lib-mtdcomponent/obj/Debug/MtdComponent.NozzleControl.resources
        deleted:    SharedLibraries/mtd-share-lib-mtdcomponent/obj/Debug/MtdComponent.PressureSensorLabel.resources
        deleted:    SharedLibraries/mtd-share-lib-mtdcomponent/obj/Debug/MtdComponent.Properties.Resources.resources
        deleted:    SharedLibraries/mtd-share-lib-mtdcomponent/obj/Debug/MtdComponent.RS232Control.resources
        deleted:    SharedLibraries/mtd-share-lib-mtdcv/bin/Debug/AMS.Profile.dll
        deleted:    SharedLibraries/mtd-share-lib-mtdcv/bin/Debug/Basler.Pylon.dll
        deleted:    SharedLibraries/mtd-share-lib-mtdcv/bin/Debug/MvCameraControl.Net.dll
        deleted:    SharedLibraries/mtd-share-lib-mtdcv/bin/Debug/NationalInstruments.Common.dll
        deleted:    SharedLibraries/mtd-share-lib-mtdcv/bin/Debug/NationalInstruments.Vision.Common.dll
        deleted:    SharedLibraries/mtd-share-lib-mtdcv/bin/Debug/NationalInstruments.Vision.dll
        deleted:    SharedLibraries/mtd-share-lib-mtdcv/bin/Debug/PylonC.NET.dll
        deleted:    SharedLibraries/mtd-share-lib-mtdcv/bin/Debug/PylonC.NETSupportLibrary.dll
        deleted:    SharedLibraries/mtd-share-lib-mtdcv/bin/Debug/libiconv-2.dll
        deleted:    SharedLibraries/mtd-share-lib-mtdcv/bin/Debug/libzbar-cil.dll
        deleted:    SharedLibraries/mtd-share-lib-mtdcv/bin/Debug/libzbar.dll
        deleted:    SharedLibraries/mtd-share-lib-mtdcv/bin/Release/AMS.Profile.dll
        deleted:    SharedLibraries/mtd-share-lib-mtdcv/bin/Release/Automation.BDaq.dll
        deleted:    SharedLibraries/mtd-share-lib-mtdcv/bin/Release/IoControl.dll
        deleted:    SharedLibraries/mtd-share-lib-mtdcv/bin/Release/MtdCV.dll
        deleted:    SharedLibraries/mtd-share-lib-mtdcv/bin/Release/MtdLibrary.dll
        deleted:    SharedLibraries/mtd-share-lib-mtdcv/bin/Release/MvCameraControl.Net.dll
        deleted:    SharedLibraries/mtd-share-lib-mtdcv/bin/Release/NationalInstruments.Common.dll
        deleted:    SharedLibraries/mtd-share-lib-mtdcv/bin/Release/NationalInstruments.Vision.Common.dll
        deleted:    SharedLibraries/mtd-share-lib-mtdcv/bin/Release/NationalInstruments.Vision.dll
        deleted:    SharedLibraries/mtd-share-lib-mtdcv/bin/Release/PylonC.NET.dll
        deleted:    SharedLibraries/mtd-share-lib-mtdcv/bin/Release/PylonC.NET.xml
        deleted:    SharedLibraries/mtd-share-lib-mtdcv/bin/Release/PylonC.NETSupportLibrary.dll
        deleted:    SharedLibraries/mtd-share-lib-mtdcv/bin/Release/libzbar-cil.dll
        deleted:    SharedLibraries/mtd-share-lib-mtdcv/bin/VirtualIO/AMS.Profile.dll
        deleted:    SharedLibraries/mtd-share-lib-mtdcv/bin/VirtualIO/Basler.Pylon.dll
        deleted:    SharedLibraries/mtd-share-lib-mtdcv/bin/VirtualIO/MtdCV.dll
        deleted:    SharedLibraries/mtd-share-lib-mtdcv/bin/VirtualIO/MtdLibrary.dll
        deleted:    SharedLibraries/mtd-share-lib-mtdcv/bin/VirtualIO/MvCameraControl.Net.dll
        deleted:    SharedLibraries/mtd-share-lib-mtdcv/bin/VirtualIO/NationalInstruments.Common.Native.dll
        deleted:    SharedLibraries/mtd-share-lib-mtdcv/bin/VirtualIO/NationalInstruments.Common.dll
        deleted:    SharedLibraries/mtd-share-lib-mtdcv/bin/VirtualIO/NationalInstruments.MStudioCLM.dll
        deleted:    SharedLibraries/mtd-share-lib-mtdcv/bin/VirtualIO/NationalInstruments.NiLmClientDLL.dll
        deleted:    SharedLibraries/mtd-share-lib-mtdcv/bin/VirtualIO/NationalInstruments.Vision.Common.dll
        deleted:    SharedLibraries/mtd-share-lib-mtdcv/bin/VirtualIO/NationalInstruments.Vision.dll
        deleted:    SharedLibraries/mtd-share-lib-mtdcv/bin/VirtualIO/PylonC.NET.dll
        deleted:    SharedLibraries/mtd-share-lib-mtdcv/bin/VirtualIO/PylonC.NETSupportLibrary.dll
        deleted:    SharedLibraries/mtd-share-lib-mtdcv/bin/VirtualIO/libiconv-2.dll
        deleted:    SharedLibraries/mtd-share-lib-mtdcv/bin/VirtualIO/libzbar-cil.dll
        deleted:    SharedLibraries/mtd-share-lib-mtdcv/bin/VirtualIO/libzbar.dll
        deleted:    SharedLibraries/mtd-share-lib-mtdcv/obj/Debug/.NETFramework,Version=v4.7.2.AssemblyAttributes.cs
        deleted:    SharedLibraries/mtd-share-lib-mtdcv/obj/Debug/MtdCV.AdvancedEdgeDetectorParameterUI.resources
        deleted:    SharedLibraries/mtd-share-lib-mtdcv/obj/Debug/MtdCV.BasicFunctions.Frame.RefFrameControl.resources
        deleted:    SharedLibraries/mtd-share-lib-mtdcv/obj/Debug/MtdCV.BeightnessSettingForm.resources
        deleted:    SharedLibraries/mtd-share-lib-mtdcv/obj/Debug/MtdCV.BrightParticleCenterFinderForm.resources
        deleted:    SharedLibraries/mtd-share-lib-mtdcv/obj/Debug/MtdCV.CcdBasicFunctionUI.resources
        deleted:    SharedLibraries/mtd-share-lib-mtdcv/obj/Debug/MtdCV.CcdExpTimeUI.resources
        deleted:    SharedLibraries/mtd-share-lib-mtdcv/obj/Debug/MtdCV.CircularEdgeFinderForm.resources
        deleted:    SharedLibraries/mtd-share-lib-mtdcv/obj/Debug/MtdCV.CircularEdgeParameterUI.resources
        deleted:    SharedLibraries/mtd-share-lib-mtdcv/obj/Debug/MtdCV.ContourAnalysisForm.resources
        deleted:    SharedLibraries/mtd-share-lib-mtdcv/obj/Debug/MtdCV.ContourAnalysisParameterUI.resources
        deleted:    SharedLibraries/mtd-share-lib-mtdcv/obj/Debug/MtdCV.ContourAnalysisUI.resources
        deleted:    SharedLibraries/mtd-share-lib-mtdcv/obj/Debug/MtdCV.DataMatrixReaderForm.resources
        deleted:    SharedLibraries/mtd-share-lib-mtdcv/obj/Debug/MtdCV.DataMatrixReaderParameterUI.resources
        deleted:    SharedLibraries/mtd-share-lib-mtdcv/obj/Debug/MtdCV.DataMatrixReaderUI.resources
        deleted:    SharedLibraries/mtd-share-lib-mtdcv/obj/Debug/MtdCV.EdgeDetectorForm.resources
        deleted:    SharedLibraries/mtd-share-lib-mtdcv/obj/Debug/MtdCV.EdgeDetectorUI.resources
        deleted:    SharedLibraries/mtd-share-lib-mtdcv/obj/Debug/MtdCV.GeometricEdgeBasedPatternMatcherForm.resources
        deleted:    SharedLibraries/mtd-share-lib-mtdcv/obj/Debug/MtdCV.GeometricEdgePatternMatchParameterUI.resources
        deleted:    SharedLibraries/mtd-share-lib-mtdcv/obj/Debug/MtdCV.GoldenTemplateComparisonForm.resources
        deleted:    SharedLibraries/mtd-share-lib-mtdcv/obj/Debug/MtdCV.GoldenTemplateComparisonUI.resources
        deleted:    SharedLibraries/mtd-share-lib-mtdcv/obj/Debug/MtdCV.GoldenTemplateParamterUI.resources
        deleted:    SharedLibraries/mtd-share-lib-mtdcv/obj/Debug/MtdCV.GrayLookupTableForm.resources
        deleted:    SharedLibraries/mtd-share-lib-mtdcv/obj/Debug/MtdCV.GrayMorthologyForm.resources
        deleted:    SharedLibraries/mtd-share-lib-mtdcv/obj/Debug/MtdCV.HistogramCalSettingForm.resources
        deleted:    SharedLibraries/mtd-share-lib-mtdcv/obj/Debug/MtdCV.ImageConfirmWindow.resources
        deleted:    SharedLibraries/mtd-share-lib-mtdcv/obj/Debug/MtdCV.ImageProcessGrayMorthology.resources
        deleted:    SharedLibraries/mtd-share-lib-mtdcv/obj/Debug/MtdCV.ImageRotationSettingForm.resources
        deleted:    SharedLibraries/mtd-share-lib-mtdcv/obj/Debug/MtdCV.ImgProcessBCG_UI.resources
        deleted:    SharedLibraries/mtd-share-lib-mtdcv/obj/Debug/MtdCV.ImgProcessBrightParticleCenter.resources
        deleted:    SharedLibraries/mtd-share-lib-mtdcv/obj/Debug/MtdCV.ImgProcessEdgeBasic_Circle.resources
        deleted:    SharedLibraries/mtd-share-lib-mtdcv/obj/Debug/MtdCV.ImgProcessEdgeBasic_Line.resources
        deleted:    SharedLibraries/mtd-share-lib-mtdcv/obj/Debug/MtdCV.ImgProcessGeometricEdgePatternMatch.resources
        deleted:    SharedLibraries/mtd-share-lib-mtdcv/obj/Debug/MtdCV.ImgProcessGrayLookupTable.resources
        deleted:    SharedLibraries/mtd-share-lib-mtdcv/obj/Debug/MtdCV.ImgProcessHistogramCal.resources
        deleted:    SharedLibraries/mtd-share-lib-mtdcv/obj/Debug/MtdCV.ImgProcessMorthology.resources
        deleted:    SharedLibraries/mtd-share-lib-mtdcv/obj/Debug/MtdCV.ImgProcessMultiPatternMatch.resources
        deleted:    SharedLibraries/mtd-share-lib-mtdcv/obj/Debug/MtdCV.ImgProcessOCRReader.resources
        deleted:    SharedLibraries/mtd-share-lib-mtdcv/obj/Debug/MtdCV.ImgProcessParticleAnalysis.resources
        deleted:    SharedLibraries/mtd-share-lib-mtdcv/obj/Debug/MtdCV.ImgProcessParticleFilter.resources
        deleted:    SharedLibraries/mtd-share-lib-mtdcv/obj/Debug/MtdCV.ImgProcessPatternMatch.resources
        deleted:    SharedLibraries/mtd-share-lib-mtdcv/obj/Debug/MtdCV.ImgProcessQuantify.resources
        deleted:    SharedLibraries/mtd-share-lib-mtdcv/obj/Debug/MtdCV.ImgProcessRotation.resources
        deleted:    SharedLibraries/mtd-share-lib-mtdcv/obj/Debug/MtdCV.ImgProcessSharedMultiPatternMatch.resources
        deleted:    SharedLibraries/mtd-share-lib-mtdcv/obj/Debug/MtdCV.ImgProcessThreshold.resources
        deleted:    SharedLibraries/mtd-share-lib-mtdcv/obj/Debug/MtdCV.ImgProcessVarCalculation.resources
        deleted:    SharedLibraries/mtd-share-lib-mtdcv/obj/Debug/MtdCV.InputConstructorDataForm.resources
        deleted:    SharedLibraries/mtd-share-lib-mtdcv/obj/Debug/MtdCV.InputConstructorDataForm_ArrayInput.resources
        deleted:    SharedLibraries/mtd-share-lib-mtdcv/obj/Debug/MtdCV.Inspect1D_BarcodeParameterUI.resources
        deleted:    SharedLibraries/mtd-share-lib-mtdcv/obj/Debug/MtdCV.LightIntensityUI.resources
        deleted:    SharedLibraries/mtd-share-lib-mtdcv/obj/Debug/MtdCV.LineEdgeFinderForm.resources
        deleted:    SharedLibraries/mtd-share-lib-mtdcv/obj/Debug/MtdCV.LineEdgeParameterUI.resources
        deleted:    SharedLibraries/mtd-share-lib-mtdcv/obj/Debug/MtdCV.MorthologyForm.resources
        deleted:    SharedLibraries/mtd-share-lib-mtdcv/obj/Debug/MtdCV.MultiPatternMatcherForm.resources
        deleted:    SharedLibraries/mtd-share-lib-mtdcv/obj/Debug/MtdCV.NIViewer.resources
        deleted:    SharedLibraries/mtd-share-lib-mtdcv/obj/Debug/MtdCV.OCRReaderForm.resources
        deleted:    SharedLibraries/mtd-share-lib-mtdcv/obj/Debug/MtdCV.ParticleAnalysisForm.resources
        deleted:    SharedLibraries/mtd-share-lib-mtdcv/obj/Debug/MtdCV.ParticleFilterForm.resources
        deleted:    SharedLibraries/mtd-share-lib-mtdcv/obj/Debug/MtdCV.PatternMatchParameterUI.resources
        deleted:    SharedLibraries/mtd-share-lib-mtdcv/obj/Debug/MtdCV.PatternMatcherForm.resources
        deleted:    SharedLibraries/mtd-share-lib-mtdcv/obj/Debug/MtdCV.ProcessSessionBuilderUI.resources
        deleted:    SharedLibraries/mtd-share-lib-mtdcv/obj/Debug/MtdCV.Properties.Resources.resources
        deleted:    SharedLibraries/mtd-share-lib-mtdcv/obj/Debug/MtdCV.QRReaderParameterUI.resources
        deleted:    SharedLibraries/mtd-share-lib-mtdcv/obj/Debug/MtdCV.QRReaderUI.resources
        deleted:    SharedLibraries/mtd-share-lib-mtdcv/obj/Debug/MtdCV.QrCodeReaderSettingForm.resources
        deleted:    SharedLibraries/mtd-share-lib-mtdcv/obj/Debug/MtdCV.QuantifyForm.resources
        deleted:    SharedLibraries/mtd-share-lib-mtdcv/obj/Debug/MtdCV.QuantifyParameterUI.resources
        deleted:    SharedLibraries/mtd-share-lib-mtdcv/obj/Debug/MtdCV.Read1D_BarcodeParameterUI.resources
        deleted:    SharedLibraries/mtd-share-lib-mtdcv/obj/Debug/MtdCV.SharedMultiPatternMatcherForm.resources
        deleted:    SharedLibraries/mtd-share-lib-mtdcv/obj/Debug/MtdCV.SimpleEdgeDetectorParameterUI.resources
        deleted:    SharedLibraries/mtd-share-lib-mtdcv/obj/Debug/MtdCV.ThresholdForm.resources
        deleted:    SharedLibraries/mtd-share-lib-mtdcv/obj/Debug/MtdCV.VarCalculationForm.resources
        deleted:    SharedLibraries/mtd-share-lib-mtdcv/obj/Debug/MtdCV._1D_BarcodeInspectForm.resources
        deleted:    SharedLibraries/mtd-share-lib-mtdcv/obj/Debug/MtdCV._1D_BarcodeInspectUI.resources
        deleted:    SharedLibraries/mtd-share-lib-mtdcv/obj/Debug/MtdCV._1D_BarcodeReaderForm.resources
        deleted:    SharedLibraries/mtd-share-lib-mtdcv/obj/Debug/MtdCV._1D_BarcodeReaderUI.resources
        deleted:    SharedLibraries/mtd-share-lib-mtdframework/bin/Debug/AMS.Profile.dll
        deleted:    SharedLibraries/mtd-share-lib-mtdframework/bin/Debug/AdvMotAPI.dll
        deleted:    SharedLibraries/mtd-share-lib-mtdframework/bin/Debug/Automation.BDaq.dll
        deleted:    SharedLibraries/mtd-share-lib-mtdframework/bin/Debug/Communication.dll
        deleted:    SharedLibraries/mtd-share-lib-mtdframework/bin/Debug/Keyence.AutoID.SDK.dll
        deleted:    SharedLibraries/mtd-share-lib-mtdframework/bin/Debug/VncClientControlCommon.dll
        deleted:    SharedLibraries/mtd-share-lib-mtdframework/bin/Debug/VncClientControlCommonLib.dll
        deleted:    SharedLibraries/mtd-share-lib-mtdframework/bin/Release/AMS.Profile.dll
        deleted:    SharedLibraries/mtd-share-lib-mtdframework/bin/Release/Automation.BDaq.dll
        deleted:    SharedLibraries/mtd-share-lib-mtdframework/bin/Release/Communication.dll
        deleted:    SharedLibraries/mtd-share-lib-mtdframework/bin/Release/IoControl.dll
        deleted:    SharedLibraries/mtd-share-lib-mtdframework/bin/Release/Keyence.AutoID.SDK.dll
        deleted:    SharedLibraries/mtd-share-lib-mtdframework/bin/Release/MtdComponent.dll
        deleted:    SharedLibraries/mtd-share-lib-mtdframework/bin/Release/MtdFramework.dll
        deleted:    SharedLibraries/mtd-share-lib-mtdframework/bin/Release/MtdLibrary.dll
        deleted:    SharedLibraries/mtd-share-lib-mtdframework/bin/Release/VncClientControlCommon.dll
        deleted:    SharedLibraries/mtd-share-lib-mtdframework/bin/Release/VncClientControlCommonLib.dll
        deleted:    SharedLibraries/mtd-share-lib-mtdframework/obj/Debug/.NETFramework,Version=v4.7.2.AssemblyAttributes.cs
        deleted:    SharedLibraries/mtd-share-lib-mtdframework/obj/Debug/MtdFramework.ErrMsg.resources
        deleted:    SharedLibraries/mtd-share-lib-mtdframework/obj/Debug/MtdFramework.MtdFormBase.resources
        deleted:    SharedLibraries/mtd-share-lib-mtdframework/obj/Debug/MtdFramework.Properties.Resources.resources
        deleted:    SharedLibraries/mtd-share-lib-mtdlibrary/bin/Debug/AMS.Profile.dll
        deleted:    SharedLibraries/mtd-share-lib-mtdlibrary/bin/Release/AMS.Profile.dll
        deleted:    SharedLibraries/mtd-share-lib-mtdlibrary/bin/Release/MtdLibrary.dll
        deleted:    SharedLibraries/mtd-share-lib-mtdlibrary/bin/VirtualIO/AMS.Profile.dll
        deleted:    SharedLibraries/mtd-share-lib-mtdlibrary/bin/VirtualIO/MtdLibrary.dll
        deleted:    SharedLibraries/mtd-share-lib-mtdlibrary/obj/Debug/.NETFramework,Version=v4.7.2.AssemblyAttributes.cs
        deleted:    SharedLibraries/mtd-share-lib-mtdlibrary/obj/Debug/Measurement.CalculationCPK_UI.resources
        deleted:    SharedLibraries/mtd-share-lib-mtdlibrary/obj/Debug/MtdLibrary.AuthorityForm.resources
        deleted:    SharedLibraries/mtd-share-lib-mtdlibrary/obj/Debug/MtdLibrary.FloatingMessage.resources
        deleted:    SharedLibraries/mtd-share-lib-mtdlibrary/obj/Debug/MtdLibrary.PassWordCheck.resources
        deleted:    SharedLibraries/mtd-share-lib-mtdlibrary/obj/Debug/MtdLibrary.PasswordForm.resources
        deleted:    SharedLibraries/mtd-share-lib-mtdlibrary/obj/Debug/MtdLibrary.Properties.Resources.resources
        deleted:    SharedLibraries/mtd-share-lib-mtdstatemachine/bin/Debug/AMS.Profile.dll
        deleted:    SharedLibraries/mtd-share-lib-mtdstatemachine/bin/Debug/AdvMotAPI.dll
        deleted:    SharedLibraries/mtd-share-lib-mtdstatemachine/bin/Debug/Automation.BDaq.dll
        deleted:    SharedLibraries/mtd-share-lib-mtdstatemachine/bin/Debug/Communication.dll
        deleted:    SharedLibraries/mtd-share-lib-mtdstatemachine/bin/Debug/Keyence.AutoID.SDK.dll
        deleted:    SharedLibraries/mtd-share-lib-mtdstatemachine/bin/Debug/VncClientControlCommon.dll
        deleted:    SharedLibraries/mtd-share-lib-mtdstatemachine/bin/Debug/VncClientControlCommonLib.dll
        deleted:    SharedLibraries/mtd-share-lib-mtdstatemachine/bin/Release/AMS.Profile.dll
        deleted:    SharedLibraries/mtd-share-lib-mtdstatemachine/bin/Release/Automation.BDaq.dll
        deleted:    SharedLibraries/mtd-share-lib-mtdstatemachine/bin/Release/Communication.dll
        deleted:    SharedLibraries/mtd-share-lib-mtdstatemachine/bin/Release/IoControl.dll
        deleted:    SharedLibraries/mtd-share-lib-mtdstatemachine/bin/Release/Keyence.AutoID.SDK.dll
        deleted:    SharedLibraries/mtd-share-lib-mtdstatemachine/bin/Release/MtdComponent.dll
        deleted:    SharedLibraries/mtd-share-lib-mtdstatemachine/bin/Release/MtdFramework.dll
        deleted:    SharedLibraries/mtd-share-lib-mtdstatemachine/bin/Release/MtdLibrary.dll
        deleted:    SharedLibraries/mtd-share-lib-mtdstatemachine/bin/Release/MtdStateMachine.dll
        deleted:    SharedLibraries/mtd-share-lib-mtdstatemachine/bin/Release/VncClientControlCommon.dll
        deleted:    SharedLibraries/mtd-share-lib-mtdstatemachine/bin/Release/VncClientControlCommonLib.dll
        deleted:    SharedLibraries/mtd-share-lib-mtdstatemachine/obj/Debug/.NETFramework,Version=v4.7.2.AssemblyAttributes.cs
        deleted:    SharedLibraries/mtd-share-lib-mtdstatemachine/obj/Debug/AutoProcess.ThreadStepRunUI.resources
        deleted:    SharedLibraries/mtd-share-lib-mtdstatemachine/obj/Debug/MtdStateMachine.Properties.Resources.resources
        deleted:    SharedLibraries/mtd-share-lib-robotuilibrary/RobotUiLibrary/RobotUITest/bin/Debug/AMS.Profile.dll
        deleted:    SharedLibraries/mtd-share-lib-robotuilibrary/RobotUiLibrary/RobotUITest/bin/Debug/MtdLibrary.dll
        deleted:    SharedLibraries/mtd-share-lib-robotuilibrary/RobotUiLibrary/RobotUITest/bin/Debug/RobotUITest.exe
        deleted:    SharedLibraries/mtd-share-lib-robotuilibrary/RobotUiLibrary/RobotUITest/bin/Debug/RobotUiLibrary.dll
        deleted:    SharedLibraries/mtd-share-lib-robotuilibrary/RobotUiLibrary/RobotUiLibrary/bin/Debug/AMS.Profile.dll
        deleted:    SharedLibraries/mtd-share-lib-robotuilibrary/RobotUiLibrary/RobotUiLibrary/bin/Debug/MathNet.Numerics.dll
        deleted:    SharedLibraries/mtd-share-lib-robotuilibrary/RobotUiLibrary/RobotUiLibrary/bin/Release/AMS.Profile.dll
        deleted:    SharedLibraries/mtd-share-lib-robotuilibrary/RobotUiLibrary/RobotUiLibrary/bin/Release/MtdLibrary.dll
        deleted:    SharedLibraries/mtd-share-lib-robotuilibrary/RobotUiLibrary/RobotUiLibrary/bin/Release/RobotUiLibrary.dll
        deleted:    SharedLibraries/mtd-share-lib-robotuilibrary/RobotUiLibrary/RobotUiLibrary/bin/VirtualIO/AMS.Profile.dll
        deleted:    SharedLibraries/mtd-share-lib-robotuilibrary/RobotUiLibrary/RobotUiLibrary/bin/VirtualIO/MathNet.Numerics.dll
        deleted:    SharedLibraries/mtd-share-lib-robotuilibrary/RobotUiLibrary/RobotUiLibrary/bin/VirtualIO/MtdLibrary.dll
        deleted:    SharedLibraries/mtd-share-lib-robotuilibrary/RobotUiLibrary/RobotUiLibrary/bin/VirtualIO/RobotMath.dll
        deleted:    SharedLibraries/mtd-share-lib-robotuilibrary/RobotUiLibrary/RobotUiLibrary/bin/VirtualIO/RobotUiLibrary.dll
        deleted:    SharedLibraries/mtd-share-lib-robotuilibrary/RobotUiLibrary/RobotUiLibrary/bin/x86/Debug/AMS.Profile.dll
        deleted:    SharedLibraries/mtd-share-lib-robotuilibrary/RobotUiLibrary/RobotUiLibrary/bin/x86/Debug/MtdLibrary.dll
        deleted:    SharedLibraries/mtd-share-lib-robotuilibrary/RobotUiLibrary/RobotUiLibrary/bin/x86/Debug/RobotUiLibrary.dll
        deleted:    SharedLibraries/mtd-share-lib-robotuilibrary/RobotUiLibrary/RobotUiLibrary/bin/x86/VirtualIO/AMS.Profile.dll
        deleted:    SharedLibraries/mtd-share-lib-robotuilibrary/RobotUiLibrary/RobotUiLibrary/bin/x86/VirtualIO/MtdLibrary.dll
        deleted:    SharedLibraries/mtd-share-lib-robotuilibrary/RobotUiLibrary/RobotUiLibrary/bin/x86/VirtualIO/RobotUiLibrary.dll
        deleted:    SharedLibraries/mtd-share-lib-robotuilibrary/RobotUiLibrary/RobotUiLibrary/obj/Debug/.NETFramework,Version=v4.7.2.AssemblyAttributes.cs
        deleted:    SharedLibraries/mtd-share-lib-robotuilibrary/RobotUiLibrary/RobotUiLibrary/obj/Debug/EpsonRobotClass.RobotPositionTunerUI.resources
        deleted:    SharedLibraries/mtd-share-lib-robotuilibrary/RobotUiLibrary/RobotUiLibrary/obj/Debug/RobotUiLibrary.RobotPositionAdjusterUI.resources
        deleted:    SharedLibraries/mtd-share-lib-robotuilibrary/RobotUiLibrary/RobotUiLibrary/obj/Debug/RobotUiLibrary.RobotUiControl.resources
```

一旦下載空專案來建置時，他會找不到特定的dll而報錯。為甚麼會這樣?