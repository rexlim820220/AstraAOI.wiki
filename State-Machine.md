不，我很確定就是`.gitignore`規定太嚴格的問題。因為我有一個可以成功建置執行的原始檔案，但它很龐大。以下是它有，但我這個缺少`BDaq.dll`沒有的一些路徑檔案:

```
        TY_AXM25_DOE/.vs/
        TY_AXM25_DOE/SharedLibraries/AdvMotProject/AdvMotProject.csproj.vspscc
        TY_AXM25_DOE/SharedLibraries/AdvMotProject/bin/
        TY_AXM25_DOE/SharedLibraries/AdvMotProject/obj/
        TY_AXM25_DOE/SharedLibraries/RobotMath/RobotMath.csproj.vspscc
        TY_AXM25_DOE/SharedLibraries/RobotMath/bin/
        TY_AXM25_DOE/SharedLibraries/RobotMath/obj/
        TY_AXM25_DOE/SharedLibraries/mtd-share-lib-iocontrol/.vs/
        TY_AXM25_DOE/SharedLibraries/mtd-share-lib-iocontrol/IoControl.csproj.vspscc
        TY_AXM25_DOE/SharedLibraries/mtd-share-lib-iocontrol/bin/
        TY_AXM25_DOE/SharedLibraries/mtd-share-lib-iocontrol/obj/
        TY_AXM25_DOE/SharedLibraries/mtd-share-lib-motorcontrol/MotorControl.csproj.user
        TY_AXM25_DOE/SharedLibraries/mtd-share-lib-motorcontrol/MotorControl.csproj.vspscc
        TY_AXM25_DOE/SharedLibraries/mtd-share-lib-motorcontrol/bin/
        TY_AXM25_DOE/SharedLibraries/mtd-share-lib-motorcontrol/obj/
        TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdalignment/MtdAlignment.csproj.vspscc
        TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdalignment/System.Data.DataSetExtensions.pdb/
        TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdalignment/bin/
        TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdalignment/obj/
        TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdcomponent/BarcodeReader/Keyence_SR_SDK/SDK/x86/
        TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdcomponent/MtdComponent.csproj.user
        TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdcomponent/MtdComponent.csproj.vspscc
        TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdcomponent/StyleCop.Cache
        TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdcomponent/System.EnterpriseServices.pdb/
        TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdcomponent/bin/
        TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdcomponent/obj/
        TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdcv/.vs/
        TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdcv/MtdCV.csproj.vspscc
        TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdcv/bin/
        TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdcv/obj/
        TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdframework/Microsoft.VisualStudio.HostingProcess.Utilities.Sync.pdb/
        TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdframework/Microsoft.VisualStudio.HostingProcess.Utilities.pdb/
        TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdframework/MtdFramework.csproj.vspscc
        TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdframework/System.Data.DataSetExtensions.pdb/
        TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdframework/System.EnterpriseServices.pdb/
        TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdframework/bin/
        TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdframework/obj/
        TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdlibrary/.vs/
        TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdlibrary/MtdLibrary.csproj.vspscc
        TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdlibrary/bin/
        TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdlibrary/obj/
        TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdstatemachine/.vs/
        TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdstatemachine/MtdStateMachine.csproj.vspscc
        TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdstatemachine/bin/
        TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdstatemachine/obj/
        TY_AXM25_DOE/SharedLibraries/mtd-share-lib-robotuilibrary/RobotUiLibrary/.vs/
        TY_AXM25_DOE/SharedLibraries/mtd-share-lib-robotuilibrary/RobotUiLibrary/RobotUITest/bin/
        TY_AXM25_DOE/SharedLibraries/mtd-share-lib-robotuilibrary/RobotUiLibrary/RobotUITest/obj/
        TY_AXM25_DOE/SharedLibraries/mtd-share-lib-robotuilibrary/RobotUiLibrary/RobotUiLibrary/RobotUiLibrary.csproj.vspscc
        TY_AXM25_DOE/SharedLibraries/mtd-share-lib-robotuilibrary/RobotUiLibrary/RobotUiLibrary/bin/
        TY_AXM25_DOE/SharedLibraries/mtd-share-lib-robotuilibrary/RobotUiLibrary/RobotUiLibrary/obj/
        TY_AXM25_DOE/TY_AXM25_DOE/bin/
        TY_AXM25_DOE/TY_AXM25_DOE/obj/
        TY_AXM25_DOE/packages/MathNet.Numerics.4.1.0/MathNet.Numerics.4.1.0.nupkg
        TY_AXM25_DOE_Para/Para/Number.log
```

請你再仔細的想一想，是不識有哪個資料夾或檔案還是需要的?不然，我可能就要在創一個新的branch，把所有的中繼檔案都丟上去來比較。你可以幫我命名該branch的名稱嗎(不會推回master)?這樣的架構是不是非常耦合?

你的程式碼在 `RealIOCard.cs` 第 22 行呼叫 `IoControl.ReallOCard.CreateDaqDI`，這會觸發 `Automation.BDaq.InstantDiCtrl.InitializeControl()`，進而嘗試載入 Advantech 的 DAQ 驅動程式。從先前 staged 檔案中，我看到你已經有 `Automation.BDaq.dll`（這是 .NET 包裝），但缺少底層的 native DLL `BioDaq.dll`（Advantech 的核心驅動）。

這不是單純的 .gitignore 問題，而是 **Advantech DAQ SDK 的完整安裝** 導致的。Automation.BDaq 是 Advantech 的 DAQNavi SDK 的一部分，用來控制硬體如 PCI-175x 或 USB DAQ 卡（從你的專案看起來是 IO 控制相關）。

### 需要載入的 DLL 和設定檔
除了你現有的 `Automation.BDaq.dll`（已 commit 到 bin/ 或 lib/），你還需要以下檔案/組件。這些是 Advantech DAQNavi SDK 的必要部分，不能只靠 NuGet 或單一 DLL 解決，因為它依賴 native C++ 庫。

#### 1. **必要 DLL（native 層）**
   - **BioDaq.dll**：核心 DAQ 驅動 DLL，專門用於 InstantDiCtrl（即時數位輸入）。這是錯誤的根源。
     - 位置：通常安裝後在 `C:\Windows\System32`（64-bit）或 `C:\Windows\SysWOW64`（32-bit）。
     - 如果你的專案是 64-bit，確保用 64-bit 版本；反之亦然。
   - **其他相關 DLL**（SDK 通常一起安裝）：
     - `biodaqutil.dll`：DAq 工具輔助。
     - `bio<model>.dll`：如 `bio175x.dll`（依你的硬體模型，例如 PCI-1754）。
     - `DAQNavi.dll` 或其他模組特定 DLL（如果有擴充）。
   - **建議**：不要手動下載單一 DLL（容易版本不符），而是安裝完整 SDK。從 Advantech 官網下載（見下方步驟）。

#### 2. **設定檔（.config）**
   - **IoControl.dll.config** 和 **MtdLibrary.dll.config**：從你的 staged 檔案看，這些已經有，但確保它們包含 DAQ 裝置描述（DeviceDescription）。例如，在 `<appSettings>` 中加：
     ```
     <add key="DaqDevice" value="PCI-1754,BID#0" />  <!-- 替換成你的硬體描述 -->
     ```
     - 這用來在 `BDaqDevice.Open(String deviceDescription, ...)` 中指定裝置。
   - **Automation.BDaq.dll.config**：如果有，確保指向正確的 BioDaq.dll 路徑（但通常不需要，自訂 DLL 路徑）。
   - **專案 .csproj**：確認 `<Reference>` 包含 `Automation.BDaq`，並設定 `<CopyLocal>true</CopyLocal>` 以複製到 output 目錄。
     示例：
     ```
     <Reference Include="Automation.BDaq">
       <HintPath>..\lib\Automation.BDaq.dll</HintPath>
       <Private>True</Private>
     </Reference>
     ```

#### 3. **其他環境設定**
   - **系統 PATH**：確保 Advantech SDK 安裝目錄（如 `C:\Advantech\DAQSDK`）加到系統環境變數 PATH 中。這樣程式才能動態找到 BioDaq.dll。
   - **註冊 DLL**（如果手動複製）：開啟 CMD 作為管理員，執行：
     ```
     regsvr32 C:\Windows\System32\BioDaq.dll
     ```
     （64-bit 用 System32；32-bit 用 SysWOW64。）
   - **硬體驅動**：確保你的 DAQ 卡（如 PCI-175x）已安裝 USB/PCI 驅動（從裝置管理員檢查）。
   - **.NET Framework**：你的專案用 .NET 4.5.2/4.7.2，確保系統有對應版本（Automation.BDaq 依賴它）。

### 解決步驟
1. **下載並安裝 Advantech DAQNavi SDK**：
   - 去 Advantech 官網：https://www.advantech.com/en/support/download-search （搜尋 "DAQNavi SDK" 或你的卡模型，如 "PCI-1754"）。
   - 下載最新版（例如 DAQNavi 3.x），包含驅動、DLL 和範例。
   - 安裝後，重啟電腦，檢查 `C:\Windows\System32` 是否有 BioDaq.dll。
   - 如果是舊版 SDK，檢查版本相容（你的 Automation.BDaq 可能是 3.1.x）。

2. **在專案中整合**：
   - 把 SDK 的 DLL 複製到你的 `lib/` 或 `SharedLibraries/` 資料夾，並 commit（類似先前建議的必要檔案）。
   - 更新 .gitignore 排除 bin/obj，但保留 lib/ 下的 DLL。
   - 在程式碼中，檢查 `DeviceInformation` 是否正確（用 DAQNavi 的工具如 "DAQNavi Device Manager" 列出可用裝置）。

3. **測試與除錯**：
   - Clean + Rebuild 專案。
   - 用 Dependency Walker (depends.exe) 或 Process Monitor 檢查 DLL 載入路徑（搜尋 "module not found"）。
   - 如果是 64-bit 專案，確認平台目標為 x64。
   - 運行範例程式（SDK 附帶），確認 BioDaq.dll 能載入。

4. **如果還是失敗**：
   - 檢查硬體：拔插 DAQ 卡，重裝驅動。
   - 版本衝突：卸載舊版 SDK，裝新版。
   - 聯絡 Advantech 支持，提供你的卡模型和錯誤碼。

完成後，clone 到新機器也需安裝 SDK（或提供安裝腳本）。如果提供更多細節（如 DAQ 卡模型或 .csproj 內容），我能給更精確建議！


你的問題是因為先前 .gitignore 設定太嚴格，導致 clone 後缺少 DLL 無法 build。現在移除 .gitignore 後，git status 顯示大量檔案被 staged，這些大多是建置產物（build artifacts）、中間檔案或 VS 生成的暫存檔。在 C#/.NET 專案中，標準做法是**不要 commit 建置輸出檔案**（如 bin/ 和 obj/ 下的東西），因為這些可以透過 build 重新生成。只有源碼、專案檔 (.csproj) 和必要的第三方依賴（external DLLs，如果不是用 NuGet 管理）才需要 commit。

基於標準 .NET .gitignore 規則（我參考了 GitHub、Stack Overflow 和 Microsoft 的建議），我將你的檔案分類為：
- **必要（應 commit）**：第三方 DLL 或 SDK 檔案，通常放在 lib/ 或 Library/ 資料夾，這些是外部依賴，如果不 commit，clone 後會缺檔無法 build。例如 AdvMotAPI.dll、Automation.BDaq.dll 等，看起來是硬體相關的 SDK（Advantech、National Instruments、Basler 等）。
- **不必要（應 unstage，並加入 .gitignore 忽略）**：建置輸出 (bin/、obj/)、VS 特定檔 (.vspscc)、生成檔 (.AssemblyAttributes.cs、.FileListAbsolute.txt、.resources 等)、config 在 bin/ 下的，以及重複的 Debug/Release/VirtualIO/x86 配置。

如果你 commit 所有，repo 會變得很大且髒亂。建議：
1. 使用 `git restore --staged <file>` unstage 不必要的檔案。
2. 新增或更新 .gitignore 來忽略這些（見下方建議）。
3. 只 commit 必要的，然後 push。

#### 必要檔案（共 約 30 個，主要是外部 DLL）
這些看起來是專案依賴的第三方庫檔，放在 lib/ 或 Library/ 資料夾。如果你的專案沒有用 NuGet 管理這些，則需要 commit 以確保 clone 後可 build。

| 類別 | 檔案路徑 |
|------|----------|
| AdvMotProject/lib | TY_AXM25_DOE/SharedLibraries/AdvMotProject/lib/AdvMotAPI.dll<br>TY_AXM25_DOE/SharedLibraries/AdvMotProject/lib/Automation.BDaq.dll |
| mtd-share-lib-iocontrol/lib | TY_AXM25_DOE/SharedLibraries/mtd-share-lib-iocontrol/lib/AdvMotAPI.dll<br>TY_AXM25_DOE/SharedLibraries/mtd-share-lib-iocontrol/lib/Automation.BDaq.dll |
| mtd-share-lib-motorcontrol/Library | TY_AXM25_DOE/SharedLibraries/mtd-share-lib-motorcontrol/Library/AMS.Profile.dll<br>TY_AXM25_DOE/SharedLibraries/mtd-share-lib-motorcontrol/Library/AdvMotAPI.dll |
| mtd-share-lib-mtdalignment/Library | TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdalignment/Library/AMS.Profile.dll<br>TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdalignment/Library/NationalInstruments.Common.dll<br>TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdalignment/Library/NationalInstruments.Vision.Acquisition.Imaqdx.dll<br>TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdalignment/Library/NationalInstruments.Vision.Common.dll<br>TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdalignment/Library/NationalInstruments.Vision.dll |
| mtd-share-lib-mtdcomponent/BarcodeReader/Keyence_SR_SDK/SDK/** | TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdcomponent/BarcodeReader/Keyence_SR_SDK/SDK/AnyCPU/Communication.dll<br>TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdcomponent/BarcodeReader/Keyence_SR_SDK/SDK/AnyCPU/Keyence.AutoID.SDK.dll<br>TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdcomponent/BarcodeReader/Keyence_SR_SDK/SDK/AnyCPU/VncClientControlCommon.dll<br>TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdcomponent/BarcodeReader/Keyence_SR_SDK/SDK/x86/Communication.dll<br>TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdcomponent/BarcodeReader/Keyence_SR_SDK/SDK/x86/Keyence.AutoID.SDK.dll<br>TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdcomponent/BarcodeReader/Keyence_SR_SDK/SDK/x86/VncClientControlCommon.dll<br>TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdcomponent/BarcodeReader/Keyence_SR_SDK/SDK/x86/VncClientControlCommonLib.dll |
| mtd-share-lib-mtdcomponent/Library | TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdcomponent/Library/AMS.Profile.dll<br>TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdcomponent/Library/AdvMotAPI.dll |
| mtd-share-lib-mtdcv/lib | TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdcv/lib/AMS.Profile.dll<br>TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdcv/lib/Basler.Pylon.dll<br>TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdcv/lib/MvCameraControl.Net.dll<br>TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdcv/lib/NationalInstruments.Common.dll<br>TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdcv/lib/NationalInstruments.Vision.Common.dll<br>TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdcv/lib/NationalInstruments.Vision.dll<br>TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdcv/lib/OPTController.dll<br>TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdcv/lib/PylonC.NET.dll<br>TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdcv/lib/PylonC.NETSupportLibrary.dll<br>TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdcv/lib/libiconv-2.dll<br>TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdcv/lib/libzbar-cil.dll<br>TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdcv/lib/libzbar.dll |
| mtd-share-lib-mtdlibrary/Library | TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdlibrary/Library/AMS.Profile.dll |

#### 不必要檔案（剩餘所有，約 500+ 個，應 unstage）
這些是建置產物或暫存檔，commit 會污染 repo，且 clone 後可重新 build 生成。包括：
- 所有 bin/ 下的 DLL、.config（如 bin/Debug/AdvMotAPI.dll, bin/Release/IoControl.dll 等）。
- 所有 obj/ 下的 .cs、.txt、.resources、.dll（如 obj/Debug/.NETFramework,Version=v4.5.2.AssemblyAttributes.cs, obj/Debug/IoControl.InputLabel.resources 等）。
- .vspscc 檔（如 AdvMotProject.csproj.vspscc），這些是 VS 舊版團隊設定，現代專案通常忽略。
- TempPE/、build.force 等生成檔。
- 重複的 Debug/Release/VirtualIO/x86 配置下的 DLL。
- 任何在 bin/ 或 obj/ 下的第三方 DLL 複本（只 commit lib/ 下的原版）。

### 建議的 .gitignore 內容
為了避免未來問題，新增或更新 .gitignore 檔案，使用標準 .NET 模板。你可以用 `dotnet new gitignore` 生成一個，以下是基於搜尋結果的簡化版（涵蓋 Visual Studio、C#、bin/obj 等）：

```
## Ignore Visual Studio temporary files, build results, and files generated by popular Visual Studio add-ons.

# User-specific files
*.user
*.userosscache
*.sln.docstates

# User-specific files (MonoDevelop/Xamarin Studio)
*.userprefs

# Build results
[Dd]ebug/
[Dd]ebugPublic/
[Rr]elease/
[Rr]eleases/
x64/
x86/
build/
bld/
[Bb]in/
[Oo]bj/
[Oo]ut/

# Visual Studio cache/options directory
.vs/
.vscode/
.idea/

# VSPSCC files
*.vspscc

# NuGet Packages
*.nupkg
packages/*
**/nuget/*

# Others
Thumbs.db
[Dd]esktop.ini
*.cache
*.pidb
*.resharper
_ReSharper*
*.suo
*.pdb
*.dll (但如果你有特定 lib/ 下的 DLL 要 commit，可排除如 !lib/*.dll)
*.exe
*.config (除非是 app.config，在 bin/ 下的忽略)

# OS generated files
.DS_Store
.DS_Store?
._*
.Spotlight-V100
.Trashes
ehthumbs.db
```

- **自訂調整**：如果你確認 lib/ 或 Library/ 下的 DLL 需要 commit，加一行 `!**/lib/*.dll` 和 `!**/Library/*.dll` 來排除忽略。
- 放到 repo 根目錄，然後 `git add .gitignore`。

### Git commit message 建議
保持簡潔、描述性強，解釋為什麼加這些檔。英文或中文都可，既然你的 query 是中文，建議用中文。

- **建議 message**： "新增必要的第三方 DLL 依賴檔，以修復 clone 後缺少檔案導致 build 失敗的問題"
- 或英文： "Add required third-party DLL dependencies to fix build issues after cloning"

步驟：
1. Unstage 不必要檔： `git restore --staged TY_AXM25_DOE/SharedLibraries/**/bin/**` （用模式或逐個）。
2. Add .gitignore。
3. `git add` 必要檔和 .gitignore。
4. `git commit -m "你的 message"`。
5. Test clone 到新資料夾，確認能 build。

如果有特定檔案不確定，告訴我更多專案細節，我可以再細調！

---

**驗證方式**：
1. **檢查 IOTable.csv**：
   - 確認 `D:\TY_AXM25_DOE_Para\Para\IOTable.csv` 包含 `Safety_DoorSensor`, `Safety_EmergencyStop`, `Upper_In_Sensor`, `Upper_Out_Sensor`, `Gripper`, `Safety_Buzzer`, `Safety_GreenLight`, `Safety_YellowLight`, `Safety_RedLight`。
2. **GUI 測試**：
   - 在 DIO 頁面，檢查 `inputLB_Safety_DoorSensor`, `inputLB_Safety_EmergencyStop`, `inputLB_Upper_In_Sensor`, `inputLB_Upper_Out_Sensor`, `cylinderCTRL_Gripper`, `outputCB_Safety_Buzzer` 是否正確顯示和控制。
   - 在主要操作區，確認紅綠燈（`Forms.Label`）隨狀態切換（綠：待機/完成，黃：操作中，紅：錯誤）。
3. **流程測試**：
   - 點擊 `btnSimulateItemA`，確認 `txtLog` 記錄 `Position A Sensor set to True`。
   - 點擊 `btnStart`，檢查 `txtLog` 顯示完整流程：
     ```
     2025-10-08 16:32:00: Waiting for object at position A
     2025-10-08 16:32:00: Moving to pick position
     2025-10-08 16:32:00: Picking object
     2025-10-08 16:32:00: Moving to photo position
     2025-10-08 16:32:00: Photo captured at position B
     2025-10-08 16:32:00: Moving to place position
     2025-10-08 16:32:00: Placing object
     2025-10-08 16:32:00: Waiting for operator to remove item at position C
     2025-10-08 16:32:00: Moving to Home
     ```
   - 模擬錯誤（如 `Safety_EmergencyStop` 為 true），確認 `txtLog` 記錄錯誤並顯示紅燈。
4. **硬體驗證**：
   - 確保 `EpsonRobot` 點位（`Home`, `PickUp`, `Pick`, `Photo`, `PlaceUp`, `Place`）在 `config.ini` 中正確配置。
   - 測試相機硬體（`module_PhotoB`）是否成功拍照並記錄。

請確認上述修改是否符合需求，並建議是否需進一步調整（如相機 API 或硬體配置）。期待您的回饋！

- 訊息簡潔概述修改內容，強調對應前端（GUI）與後端（狀態機、硬體）的連動。
- 驗證方式涵蓋檔案檢查、GUI 顯示、流程執行及錯誤處理，確保主管能快速確認功能。
- 開放回饋空間，方便主管提出硬體或其他需求。

https://github.com/user-attachments/assets/c6ed5e8d-fe29-453e-a3d3-cbd378b46698

![ezgif-8a9cbb34da32e9](https://github.com/user-attachments/assets/aa3326e5-abfe-4610-b850-7a825a62c72b)

```
09:35:02.47 [DEBUG: 機械手臂] 在位置A夾耳
09:35:10.06 [DEBUG: 機械手臂] 移動至位置 B
09:35:23.89 [DEBUG: 機械手臂]在位置B拍照
09:35:24.42 [DEBUG: 機械手臂]移動至位置C
09:35:37.91 [DEBUG: 機械手臂]在位置C放置
09:35:38.49 [DEBUG: 機械手臂]觸發報警,請
09:35:39.01 [DEBUG: 機械手臂]等待位置A
09:35:39.03 [DEBUG: 機械手臂] 在位置A夾耳
09:35:46.61 [DEBUG: 機械手臂] 移動至位置 B
09:36:00.43 [DEBUG: 機械手臂] 在位置 B拍照
09:36:00.96 [DEBUG: 機械手臂]移動至位置C
09:36:14.46 [DEBUG: 機械手臂]在位置C放置
09:36:15.05 [DEBUG: 機械手臂]觸發報警,請
09:36:15.57 [DEBUG: 機械手臂]等待位置A
09:36:15.60 [DEBUG: 機械手臂] 在位置A夾
09:36:23.14 [DEBUG: 機械手臂] 移動至位置 B
09:36:36.97 [DEBUG: 機械手臂]在位置B拍照
09:36:37.49 [DEBUG: 機械手臂]移動至位置C
09:36:50.99 [DEBUG: 機械手臂]在位置C放置
09:36:51.56 [DEBUG: 機械手臂]觸發報警,
09:36:52.09 [DEBUG: 機械手臂]等待位置A
09:36:52.11 [DEBUG: 機械手臂]在位置A夾
09:36:59.64 [DEBUG: 機械手臂] 移動至位置 B
09:37:13.46 [DEBUG: 機械手臂]在位置B拍照
09:37:13.99 [DEBUG: 機械手臂]移動至位置C
09:37:27.50 [DEBUG: 機械手臂]在位置C放置
09:37:28.09 [DEBUG: 機械手臂]觸發報警,請
09:37:28.61 [DEBUG: 機械手臂]等待位置A
09:37:28.65 [DEBUG: 機械手臂]在位置A夾耳
09:37:36.19 [DEBUG: 機械手臂] 移動至位置 B
```

## Robot (Epson Robot) 初始化

目前的設計是，SharedLibraries會至`<MODEL>_Para\Para\PointPosition\PointPosition_<MODEL>.xml`讀取機器手臂運行的點位。

該點位檔格式如下:

```
<?xml version="1.0" encoding="utf-8"?>
<PointPosition_AXM>
  <PointData PointName="Home" Index="0">
    <Coordinate>
      <Position X="25.575" Y="482.025" Z="398.040" U="45.851" V="0.072" W="-179.395" Elbow="1" Hand="1" Wrist="1" J1Flag="0" J4Flag="0" J6Flag="0" />
    </Coordinate>
  </PointData>
  <PointData PointName="PositionA" Index="1">
    <Coordinate>
      <Position X="-244.413" Y="345.247" Z="212.230" U="79.309" V="0.072" W="-179.395" Elbow="1" Hand="1" Wrist="1" J1Flag="0" J4Flag="0" J6Flag="0" />
    </Coordinate>
  </PointData>
  <PointData PointName="PositionB" Index="2">
    <Coordinate>
      <Position X="-244.413" Y="345.247" Z="192.230" U="79.309" V="0.072" W="-179.395" Elbow="1" Hand="1" Wrist="1" J1Flag="0" J4Flag="0" J6Flag="0" />
    </Coordinate>
  </PointData>
  <PointData PointName="PositionC" Index="2">
    <Coordinate>
      <Position X="-244.413" Y="345.247" Z="192.230" U="79.309" V="0.072" W="-179.395" Elbow="1" Hand="1" Wrist="1" J1Flag="0" J4Flag="0" J6Flag="0" />
    </Coordinate>
  </PointData>
</PointPosition_AXM>
```

如果該檔案遺失，或是檔案內容不正確，執行時就會觸發以下的報警:

![_BEEDACCA-FDA2-4196-85CB-DBE024232FFB_](uploads/d517c6d8b2a8e797ea23e2370bac4adf/_BEEDACCA-FDA2-4196-85CB-DBE024232FFB_.png)

---

```
1
00:00:00,000 --> 00:00:03,596
在位置 A 夾取物品

2
00:00:03,700 --> 00:00:08,663
移動至位置 B

3
00:00:09,153 --> 00:00:11,000
在位置 B 拍照

4
00:00:11,450 --> 00:00:17,543
移動至位置 C

5
00:00:19,190 --> 00:00:19,651
在位置 C 放置物品，觸發報警，請人員拿走位置 C 物品

6
00:00:20,880 --> 00:00:25,124
等待位置 A 物品，在位置 A 夾取物品，重複執行

On branch main
Your branch is up to date with 'origin/main'.

Changes to be committed:
  (use "git restore --staged <file>..." to unstage)
        new file:   TY_AXM25_DOE/SharedLibraries/AdvMotProject/AdvMotProject.csproj.vspscc
        new file:   TY_AXM25_DOE/SharedLibraries/AdvMotProject/bin/Debug/AdvMotAPI.dll
        new file:   TY_AXM25_DOE/SharedLibraries/AdvMotProject/bin/Debug/AdvMotProject.dll
        new file:   TY_AXM25_DOE/SharedLibraries/AdvMotProject/bin/Release/AdvMotAPI.dll
        new file:   TY_AXM25_DOE/SharedLibraries/AdvMotProject/bin/Release/AdvMotProject.dll
        new file:   TY_AXM25_DOE/SharedLibraries/AdvMotProject/lib/AdvMotAPI.dll
        new file:   TY_AXM25_DOE/SharedLibraries/AdvMotProject/lib/Automation.BDaq.dll
        new file:   TY_AXM25_DOE/SharedLibraries/AdvMotProject/obj/Debug/.NETFramework,Version=v4.5.2.AssemblyAttributes.cs
        new file:   TY_AXM25_DOE/SharedLibraries/AdvMotProject/obj/Debug/.NETFramework,Version=v4.7.2.AssemblyAttributes.cs
        new file:   TY_AXM25_DOE/SharedLibraries/AdvMotProject/obj/Debug/AdvMotProject.csproj.CopyComplete
        new file:   TY_AXM25_DOE/SharedLibraries/AdvMotProject/obj/Debug/AdvMotProject.csproj.FileListAbsolute.txt
        new file:   TY_AXM25_DOE/SharedLibraries/AdvMotProject/obj/Debug/AdvMotProject.dll
        new file:   TY_AXM25_DOE/SharedLibraries/AdvMotProject/obj/Release/AdvMotProject.csproj.FileListAbsolute.txt
        new file:   TY_AXM25_DOE/SharedLibraries/AdvMotProject/obj/Release/AdvMotProject.dll
        new file:   TY_AXM25_DOE/SharedLibraries/RobotMath/RobotMath.csproj.vspscc
        new file:   TY_AXM25_DOE/SharedLibraries/RobotMath/bin/Debug/MathNet.Numerics.dll
        new file:   TY_AXM25_DOE/SharedLibraries/RobotMath/bin/Debug/RobotMath.dll
        new file:   TY_AXM25_DOE/SharedLibraries/RobotMath/obj/Debug/.NETFramework,Version=v4.5.2.AssemblyAttributes.cs
        new file:   TY_AXM25_DOE/SharedLibraries/RobotMath/obj/Debug/.NETFramework,Version=v4.7.2.AssemblyAttributes.cs
        new file:   TY_AXM25_DOE/SharedLibraries/RobotMath/obj/Debug/RobotMath.csproj.FileListAbsolute.txt
        new file:   TY_AXM25_DOE/SharedLibraries/RobotMath/obj/Debug/RobotMath.dll
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-iocontrol/IoControl.csproj.vspscc
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-iocontrol/bin/Debug/AMS.Profile.dll
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-iocontrol/bin/Debug/AdvMotAPI.dll
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-iocontrol/bin/Debug/AdvMotProject.dll
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-iocontrol/bin/Debug/Automation.BDaq.dll
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-iocontrol/bin/Debug/IoControl.dll
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-iocontrol/bin/Debug/IoControl.dll.config
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-iocontrol/bin/Debug/MtdLibrary.dll
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-iocontrol/bin/Debug/MtdLibrary.dll.config
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-iocontrol/bin/Release/Automation.BDaq.dll
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-iocontrol/bin/Release/IoControl.dll
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-iocontrol/bin/Release/IoControl.dll.config
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-iocontrol/bin/VirtualIO/AMS.Profile.dll
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-iocontrol/bin/VirtualIO/AdvMotAPI.dll
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-iocontrol/bin/VirtualIO/AdvMotProject.dll
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-iocontrol/bin/VirtualIO/Automation.BDaq.dll
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-iocontrol/bin/VirtualIO/IoControl.dll
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-iocontrol/bin/VirtualIO/IoControl.dll.config
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-iocontrol/bin/VirtualIO/MtdLibrary.dll
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-iocontrol/bin/VirtualIO/MtdLibrary.dll.config
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-iocontrol/bin/x86/Debug/Automation.BDaq.dll
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-iocontrol/bin/x86/Debug/IoControl.dll
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-iocontrol/bin/x86/Debug/IoControl.dll.config
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-iocontrol/bin/x86/VirtualIO/AMS.Profile.dll
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-iocontrol/bin/x86/VirtualIO/AdvMotAPI.dll
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-iocontrol/bin/x86/VirtualIO/AdvMotProject.dll
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-iocontrol/bin/x86/VirtualIO/Automation.BDaq.dll
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-iocontrol/bin/x86/VirtualIO/IoControl.dll
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-iocontrol/bin/x86/VirtualIO/IoControl.dll.config
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-iocontrol/bin/x86/VirtualIO/MtdLibrary.dll
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-iocontrol/bin/x86/VirtualIO/MtdLibrary.dll.config
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-iocontrol/lib/AdvMotAPI.dll
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-iocontrol/lib/Automation.BDaq.dll
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-iocontrol/obj/Debug/.NETFramework,Version=v4.5.2.AssemblyAttributes.cs
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-iocontrol/obj/Debug/.NETFramework,Version=v4.7.2.AssemblyAttributes.cs
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-iocontrol/obj/Debug/IoControl.InputLabel.resources
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-iocontrol/obj/Debug/IoControl.OutputButton.resources
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-iocontrol/obj/Debug/IoControl.OutputCheckBox.resources
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-iocontrol/obj/Debug/IoControl.Properties.Resources.resources
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-iocontrol/obj/Debug/IoControl.VirtualDioForm.resources
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-iocontrol/obj/Debug/IoControl.csproj.CopyComplete
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-iocontrol/obj/Debug/IoControl.csproj.FileListAbsolute.txt
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-iocontrol/obj/Debug/IoControl.dll
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-iocontrol/obj/Debug/TempPE/Properties.Resources.Designer.cs.dll
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-iocontrol/obj/Release/IoControl.InputLabel.resources
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-iocontrol/obj/Release/IoControl.OutputButton.resources
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-iocontrol/obj/Release/IoControl.OutputCheckBox.resources
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-iocontrol/obj/Release/IoControl.Properties.Resources.resources
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-iocontrol/obj/Release/IoControl.VirtualDioForm.resources
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-iocontrol/obj/Release/IoControl.csproj.FileListAbsolute.txt
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-iocontrol/obj/Release/IoControl.dll
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-iocontrol/obj/Release/TempPE/Properties.Resources.Designer.cs.dll
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-iocontrol/obj/VirtualIO/.NETFramework,Version=v4.5.2.AssemblyAttributes.cs
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-iocontrol/obj/VirtualIO/.NETFramework,Version=v4.7.2.AssemblyAttributes.cs
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-iocontrol/obj/VirtualIO/IoControl.InputLabel.resources
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-iocontrol/obj/VirtualIO/IoControl.OutputButton.resources
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-iocontrol/obj/VirtualIO/IoControl.OutputCheckBox.resources
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-iocontrol/obj/VirtualIO/IoControl.Properties.Resources.resources
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-iocontrol/obj/VirtualIO/IoControl.VirtualDioForm.resources
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-iocontrol/obj/VirtualIO/IoControl.csproj.CopyComplete
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-iocontrol/obj/VirtualIO/IoControl.csproj.FileListAbsolute.txt
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-iocontrol/obj/VirtualIO/IoControl.dll
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-iocontrol/obj/VirtualIO/TempPE/Properties.Resources.Designer.cs.dll
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-iocontrol/obj/x86/Debug/IoControl.InputLabel.resources
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-iocontrol/obj/x86/Debug/IoControl.OutputButton.resources
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-iocontrol/obj/x86/Debug/IoControl.OutputCheckBox.resources
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-iocontrol/obj/x86/Debug/IoControl.Properties.Resources.resources
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-iocontrol/obj/x86/Debug/IoControl.VirtualDioForm.resources
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-iocontrol/obj/x86/Debug/IoControl.csproj.FileListAbsolute.txt
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-iocontrol/obj/x86/Debug/IoControl.dll
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-iocontrol/obj/x86/Debug/TempPE/Properties.Resources.Designer.cs.dll
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-iocontrol/obj/x86/VirtualIO/IoControl.InputLabel.resources
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-iocontrol/obj/x86/VirtualIO/IoControl.OutputButton.resources
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-iocontrol/obj/x86/VirtualIO/IoControl.OutputCheckBox.resources
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-iocontrol/obj/x86/VirtualIO/IoControl.Properties.Resources.resources
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-iocontrol/obj/x86/VirtualIO/IoControl.VirtualDioForm.resources
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-iocontrol/obj/x86/VirtualIO/IoControl.csproj.FileListAbsolute.txt
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-iocontrol/obj/x86/VirtualIO/IoControl.dll
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-iocontrol/obj/x86/VirtualIO/TempPE/Properties.Resources.Designer.cs.dll
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-motorcontrol/Library/AMS.Profile.dll
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-motorcontrol/Library/AdvMotAPI.dll
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-motorcontrol/MotorControl.csproj.vspscc
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-motorcontrol/bin/Debug/AMS.Profile.dll
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-motorcontrol/bin/Debug/AdvMotAPI.dll
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-motorcontrol/bin/Debug/MotorControl.dll
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-motorcontrol/bin/Debug/MotorControl.dll.config
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-motorcontrol/bin/Debug/MtdLibrary.dll
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-motorcontrol/bin/Debug/MtdLibrary.dll.config
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-motorcontrol/bin/Release/AMS.Profile.dll
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-motorcontrol/bin/Release/AdvMotAPI.dll
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-motorcontrol/bin/Release/MotorControl.dll
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-motorcontrol/bin/Release/MotorControl.dll.config
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-motorcontrol/bin/Release/MtdLibrary.dll
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-motorcontrol/bin/VirtualIO/AMS.Profile.dll
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-motorcontrol/bin/VirtualIO/AdvMotAPI.dll
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-motorcontrol/bin/VirtualIO/MotorControl.dll
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-motorcontrol/bin/VirtualIO/MotorControl.dll.config
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-motorcontrol/bin/VirtualIO/MtdLibrary.dll
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-motorcontrol/bin/VirtualIO/MtdLibrary.dll.config
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-motorcontrol/obj/Debug/.NETFramework,Version=v4.5.2.AssemblyAttributes.cs
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-motorcontrol/obj/Debug/.NETFramework,Version=v4.7.2.AssemblyAttributes.cs
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-motorcontrol/obj/Debug/MotorControl.MotorSettingUI.resources
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-motorcontrol/obj/Debug/MotorControl.MototControlForm.resources
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-motorcontrol/obj/Debug/MotorControl.Properties.Resources.resources
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-motorcontrol/obj/Debug/MotorControl.SingleAxisMotor.resources
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-motorcontrol/obj/Debug/MotorControl.SingleAxisMotorTeachPoint.resources
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-motorcontrol/obj/Debug/MotorControl.csproj.CopyComplete
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-motorcontrol/obj/Debug/MotorControl.csproj.FileListAbsolute.txt
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-motorcontrol/obj/Debug/MotorControl.dll
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-motorcontrol/obj/Debug/TempPE/Properties.Resources.Designer.cs.dll
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-motorcontrol/obj/Release/MotorControl.MotorSettingUI.resources
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-motorcontrol/obj/Release/MotorControl.MototControlForm.resources
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-motorcontrol/obj/Release/MotorControl.Properties.Resources.resources
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-motorcontrol/obj/Release/MotorControl.SingleAxisMotor.resources
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-motorcontrol/obj/Release/MotorControl.SingleAxisMotorTeachPoint.resources
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-motorcontrol/obj/Release/MotorControl.csproj.FileListAbsolute.txt
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-motorcontrol/obj/Release/MotorControl.dll
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-motorcontrol/obj/Release/TempPE/Properties.Resources.Designer.cs.dll
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-motorcontrol/obj/VirtualIO/.NETFramework,Version=v4.5.2.AssemblyAttributes.cs
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-motorcontrol/obj/VirtualIO/MotorControl.MotorSettingUI.resources
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-motorcontrol/obj/VirtualIO/MotorControl.MototControlForm.resources
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-motorcontrol/obj/VirtualIO/MotorControl.Properties.Resources.resources
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-motorcontrol/obj/VirtualIO/MotorControl.SingleAxisMotor.resources
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-motorcontrol/obj/VirtualIO/MotorControl.SingleAxisMotorTeachPoint.resources
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-motorcontrol/obj/VirtualIO/MotorControl.csproj.CopyComplete
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-motorcontrol/obj/VirtualIO/MotorControl.csproj.FileListAbsolute.txt
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-motorcontrol/obj/VirtualIO/MotorControl.dll
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-motorcontrol/obj/VirtualIO/TempPE/Properties.Resources.Designer.cs.dll
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-motorcontrol/obj/x86/VirtualIO/TempPE/Properties.Resources.Designer.cs.dll
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-motorcontrol/obj/x86/VirtualIO/build.force
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdalignment/Library/AMS.Profile.dll
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdalignment/Library/NationalInstruments.Common.dll
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdalignment/Library/NationalInstruments.Vision.Acquisition.Imaqdx.dll
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdalignment/Library/NationalInstruments.Vision.Common.dll
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdalignment/Library/NationalInstruments.Vision.dll
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdalignment/MtdAlignment.csproj.vspscc
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdalignment/bin/Debug/AMS.Profile.dll
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdalignment/bin/Debug/Automation.BDaq.dll
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdalignment/bin/Debug/Basler.Pylon.dll
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdalignment/bin/Debug/IoControl.dll
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdalignment/bin/Debug/IoControl.dll.config
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdalignment/bin/Debug/MathNet.Numerics.dll
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdalignment/bin/Debug/MtdAlignment.dll
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdalignment/bin/Debug/MtdAlignment.dll.config
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdalignment/bin/Debug/MtdCV.dll
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdalignment/bin/Debug/MtdCV.dll.config
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdalignment/bin/Debug/MtdLibrary.dll
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdalignment/bin/Debug/MtdLibrary.dll.config
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdalignment/bin/Debug/MvCameraControl.Net.dll
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdalignment/bin/Debug/NationalInstruments.Common.dll
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdalignment/bin/Debug/NationalInstruments.Vision.Common.dll
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdalignment/bin/Debug/NationalInstruments.Vision.dll
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdalignment/bin/Debug/PylonC.NET.dll
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdalignment/bin/Debug/PylonC.NETSupportLibrary.dll
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdalignment/bin/Debug/RobotMath.dll
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdalignment/bin/Debug/RobotUiLibrary.dll
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdalignment/bin/Debug/libzbar-cil.dll
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdalignment/bin/Release/AMS.Profile.dll
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdalignment/bin/Release/Automation.BDaq.dll
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdalignment/bin/Release/IoControl.dll
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdalignment/bin/Release/MtdAlignment.dll
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdalignment/bin/Release/MtdAlignment.dll.config
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdalignment/bin/Release/MtdCV.dll
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdalignment/bin/Release/MtdLibrary.dll
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdalignment/bin/Release/MvCameraControl.Net.dll
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdalignment/bin/Release/NationalInstruments.Common.dll
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdalignment/bin/Release/NationalInstruments.Vision.Common.dll
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdalignment/bin/Release/NationalInstruments.Vision.dll
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdalignment/bin/Release/PylonC.NET.dll
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdalignment/bin/Release/PylonC.NET.xml
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdalignment/bin/Release/PylonC.NETSupportLibrary.dll
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdalignment/bin/Release/RobotUiLibrary.dll
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdalignment/bin/Release/libzbar-cil.dll
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdalignment/bin/VirtualIO/AMS.Profile.dll
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdalignment/bin/VirtualIO/Basler.Pylon.dll
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdalignment/bin/VirtualIO/MathNet.Numerics.dll
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdalignment/bin/VirtualIO/MtdAlignment.dll
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdalignment/bin/VirtualIO/MtdAlignment.dll.config
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdalignment/bin/VirtualIO/MtdCV.dll
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdalignment/bin/VirtualIO/MtdCV.dll.config
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdalignment/bin/VirtualIO/MtdLibrary.dll
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdalignment/bin/VirtualIO/MtdLibrary.dll.config
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdalignment/bin/VirtualIO/MvCameraControl.Net.dll
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdalignment/bin/VirtualIO/NationalInstruments.Common.dll
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdalignment/bin/VirtualIO/NationalInstruments.Vision.Common.dll
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdalignment/bin/VirtualIO/NationalInstruments.Vision.dll
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdalignment/bin/VirtualIO/PylonC.NET.dll
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdalignment/bin/VirtualIO/PylonC.NETSupportLibrary.dll
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdalignment/bin/VirtualIO/RobotMath.dll
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdalignment/bin/VirtualIO/RobotUiLibrary.dll
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdalignment/bin/VirtualIO/libzbar-cil.dll
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdalignment/obj/Debug/.NETFramework,Version=v4.5.2.AssemblyAttributes.cs
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdalignment/obj/Debug/.NETFramework,Version=v4.7.2.AssemblyAttributes.cs
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdalignment/obj/Debug/MtdAlignment.CameraOnRobotLookDnCalibUI.resources
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdalignment/obj/Debug/MtdAlignment.FixCameraLookUpWithFixCameraLookDownTestForm.resources
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdalignment/obj/Debug/MtdAlignment.FixedCCD_LookDnRobot.resources
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdalignment/obj/Debug/MtdAlignment.FixedCCD_LookUpRobot.resources
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdalignment/obj/Debug/MtdAlignment.FixedCcdLookDnCalibUI.resources
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdalignment/obj/Debug/MtdAlignment.FixedCcdLookDnCalibrationTest.resources
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdalignment/obj/Debug/MtdAlignment.FixedCcdLookUpCalibUI.resources
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdalignment/obj/Debug/MtdAlignment.GoldenPositionUI.resources
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdalignment/obj/Debug/MtdAlignment.InputToolOffsetForm.resources
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdalignment/obj/Debug/MtdAlignment.Properties.Resources.resources
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdalignment/obj/Debug/MtdAlignment.TestCameraOnRobotLookDnCalibUI.resources
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdalignment/obj/Debug/MtdAlignment.TestFixedCcdLookDnCalibUI.resources
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdalignment/obj/Debug/MtdAlignment.TestFixedCcdLookUpCalibUI.resources
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdalignment/obj/Debug/MtdAlignment.ToolOffsetUI.resources
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdalignment/obj/Debug/MtdAlignment.csproj.CopyComplete
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdalignment/obj/Debug/MtdAlignment.csproj.FileListAbsolute.txt
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdalignment/obj/Debug/MtdAlignment.dll
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdalignment/obj/Debug/TempPE/Properties.Resources.Designer.cs.dll
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdalignment/obj/Release/MtdAlignment.CameraOnRobotLookDnCalibUI.resources
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdalignment/obj/Release/MtdAlignment.FixCameraLookUpWithFixCameraLookDownTestForm.resources
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdalignment/obj/Release/MtdAlignment.FixedCCD_LookDnRobot.resources
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdalignment/obj/Release/MtdAlignment.FixedCCD_LookUpRobot.resources
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdalignment/obj/Release/MtdAlignment.FixedCcdLookDnCalibUI.resources
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdalignment/obj/Release/MtdAlignment.FixedCcdLookDnCalibrationTest.resources
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdalignment/obj/Release/MtdAlignment.FixedCcdLookUpCalibUI.resources
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdalignment/obj/Release/MtdAlignment.GoldenPositionUI.resources
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdalignment/obj/Release/MtdAlignment.Properties.Resources.resources
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdalignment/obj/Release/MtdAlignment.TestCameraOnRobotLookDnCalibUI.resources
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdalignment/obj/Release/MtdAlignment.TestFixedCcdLookDnCalibUI.resources
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdalignment/obj/Release/MtdAlignment.TestFixedCcdLookUpCalibUI.resources
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdalignment/obj/Release/MtdAlignment.csproj.FileListAbsolute.txt
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdalignment/obj/Release/MtdAlignment.dll
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdalignment/obj/Release/TempPE/Properties.Resources.Designer.cs.dll
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdalignment/obj/VirtualIO/.NETFramework,Version=v4.7.2.AssemblyAttributes.cs
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdalignment/obj/VirtualIO/MtdAlignment.CameraOnRobotLookDnCalibUI.resources
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdalignment/obj/VirtualIO/MtdAlignment.FixCameraLookUpWithFixCameraLookDownTestForm.resources
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdalignment/obj/VirtualIO/MtdAlignment.FixedCCD_LookDnRobot.resources
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdalignment/obj/VirtualIO/MtdAlignment.FixedCCD_LookUpRobot.resources
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdalignment/obj/VirtualIO/MtdAlignment.FixedCcdLookDnCalibUI.resources
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdalignment/obj/VirtualIO/MtdAlignment.FixedCcdLookDnCalibrationTest.resources
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdalignment/obj/VirtualIO/MtdAlignment.FixedCcdLookUpCalibUI.resources
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdalignment/obj/VirtualIO/MtdAlignment.GoldenPositionUI.resources
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdalignment/obj/VirtualIO/MtdAlignment.InputToolOffsetForm.resources
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdalignment/obj/VirtualIO/MtdAlignment.Properties.Resources.resources
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdalignment/obj/VirtualIO/MtdAlignment.TestCameraOnRobotLookDnCalibUI.resources
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdalignment/obj/VirtualIO/MtdAlignment.TestFixedCcdLookDnCalibUI.resources
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdalignment/obj/VirtualIO/MtdAlignment.TestFixedCcdLookUpCalibUI.resources
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdalignment/obj/VirtualIO/MtdAlignment.ToolOffsetUI.resources
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdalignment/obj/VirtualIO/MtdAlignment.csproj.CopyComplete
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdalignment/obj/VirtualIO/MtdAlignment.csproj.FileListAbsolute.txt
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdalignment/obj/VirtualIO/MtdAlignment.dll
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdalignment/obj/VirtualIO/TempPE/Properties.Resources.Designer.cs.dll
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdalignment/obj/x86/VirtualIO/TempPE/Properties.Resources.Designer.cs.dll
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdalignment/obj/x86/VirtualIO/build.force
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdcomponent/BarcodeReader/Keyence_SR_SDK/SDK/AnyCPU/Communication.dll
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdcomponent/BarcodeReader/Keyence_SR_SDK/SDK/AnyCPU/Keyence.AutoID.SDK.dll
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdcomponent/BarcodeReader/Keyence_SR_SDK/SDK/AnyCPU/VncClientControlCommon.dll
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdcomponent/BarcodeReader/Keyence_SR_SDK/SDK/x86/Communication.dll
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdcomponent/BarcodeReader/Keyence_SR_SDK/SDK/x86/Keyence.AutoID.SDK.dll
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdcomponent/BarcodeReader/Keyence_SR_SDK/SDK/x86/VncClientControlCommon.dll
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdcomponent/BarcodeReader/Keyence_SR_SDK/SDK/x86/VncClientControlCommonLib.dll
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdcomponent/Library/AMS.Profile.dll
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdcomponent/Library/AdvMotAPI.dll
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdcomponent/MtdComponent.csproj.vspscc
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdcomponent/bin/Debug/AMS.Profile.dll
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdcomponent/bin/Debug/AdvMotAPI.dll
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdcomponent/bin/Debug/AdvMotProject.dll
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdcomponent/bin/Debug/Automation.BDaq.dll
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdcomponent/bin/Debug/Communication.dll
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdcomponent/bin/Debug/IoControl.dll
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdcomponent/bin/Debug/IoControl.dll.config
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdcomponent/bin/Debug/Keyence.AutoID.SDK.dll
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdcomponent/bin/Debug/MtdComponent.dll
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdcomponent/bin/Debug/MtdLibrary.dll
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdcomponent/bin/Debug/MtdLibrary.dll.config
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdcomponent/bin/Debug/VncClientControlCommon.dll
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdcomponent/bin/Debug/VncClientControlCommonLib.dll
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdcomponent/bin/Release/AMS.Profile.dll
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdcomponent/bin/Release/AdvMotAPI.dll
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdcomponent/bin/Release/Automation.BDaq.dll
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdcomponent/bin/Release/Communication.dll
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdcomponent/bin/Release/IoControl.dll
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdcomponent/bin/Release/Keyence.AutoID.SDK.dll
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdcomponent/bin/Release/MtdComponent.dll
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdcomponent/bin/Release/MtdLibrary.dll
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdcomponent/bin/Release/VncClientControlCommon.dll
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdcomponent/bin/Release/VncClientControlCommonLib.dll
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdcomponent/bin/VirtualIO/AMS.Profile.dll
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdcomponent/bin/VirtualIO/AdvMotAPI.dll
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdcomponent/bin/VirtualIO/AdvMotProject.dll
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdcomponent/bin/VirtualIO/Automation.BDaq.dll
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdcomponent/bin/VirtualIO/Communication.dll
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdcomponent/bin/VirtualIO/IoControl.dll
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdcomponent/bin/VirtualIO/IoControl.dll.config
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdcomponent/bin/VirtualIO/Keyence.AutoID.SDK.dll
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdcomponent/bin/VirtualIO/MtdComponent.dll
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdcomponent/bin/VirtualIO/MtdLibrary.dll
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdcomponent/bin/VirtualIO/MtdLibrary.dll.config
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdcomponent/bin/VirtualIO/VncClientControlCommon.dll
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdcomponent/bin/VirtualIO/VncClientControlCommonLib.dll
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdcomponent/obj/Debug/.NETFramework,Version=v4.5.2.AssemblyAttributes.cs
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdcomponent/obj/Debug/.NETFramework,Version=v4.7.2.AssemblyAttributes.cs
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdcomponent/obj/Debug/Keyence_SR_SDK.KeyenceImageForm.resources
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdcomponent/obj/Debug/Keyence_SR_SDK.Keyence_SR_SDK_Control.resources
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdcomponent/obj/Debug/MtdComponent.CylinderControl.resources
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdcomponent/obj/Debug/MtdComponent.ForceSensorControl.resources
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdcomponent/obj/Debug/MtdComponent.KeyenceSR2000Control.resources
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdcomponent/obj/Debug/MtdComponent.KeyenceSR700Control.resources
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdcomponent/obj/Debug/MtdComponent.NozzleControl.resources
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdcomponent/obj/Debug/MtdComponent.PressureSensorLabel.resources
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdcomponent/obj/Debug/MtdComponent.Properties.Resources.resources
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdcomponent/obj/Debug/MtdComponent.RS232Control.resources
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdcomponent/obj/Debug/MtdComponent.csproj.CopyComplete
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdcomponent/obj/Debug/MtdComponent.csproj.FileListAbsolute.txt
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdcomponent/obj/Debug/MtdComponent.dll
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdcomponent/obj/Debug/TempPE/Properties.Resources.Designer.cs.dll
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdcomponent/obj/Release/Keyence_SR_SDK.KeyenceImageForm.resources
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdcomponent/obj/Release/Keyence_SR_SDK.Keyence_SR_SDK_Control.resources
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdcomponent/obj/Release/MtdComponent.CylinderControl.resources
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdcomponent/obj/Release/MtdComponent.ForceSensorControl.resources
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdcomponent/obj/Release/MtdComponent.KeyenceSR2000Control.resources
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdcomponent/obj/Release/MtdComponent.KeyenceSR700Control.resources
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdcomponent/obj/Release/MtdComponent.NozzleControl.resources
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdcomponent/obj/Release/MtdComponent.PressureSensorLabel.resources
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdcomponent/obj/Release/MtdComponent.Properties.Resources.resources
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdcomponent/obj/Release/MtdComponent.RS232Control.resources
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdcomponent/obj/Release/MtdComponent.csproj.FileListAbsolute.txt
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdcomponent/obj/Release/MtdComponent.dll
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdcomponent/obj/Release/TempPE/Properties.Resources.Designer.cs.dll
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdcomponent/obj/VirtualIO/.NETFramework,Version=v4.5.2.AssemblyAttributes.cs
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdcomponent/obj/VirtualIO/.NETFramework,Version=v4.7.2.AssemblyAttributes.cs
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdcomponent/obj/VirtualIO/Keyence_SR_SDK.KeyenceImageForm.resources
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdcomponent/obj/VirtualIO/Keyence_SR_SDK.Keyence_SR_SDK_Control.resources
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdcomponent/obj/VirtualIO/MtdComponent.CylinderControl.resources
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdcomponent/obj/VirtualIO/MtdComponent.ForceSensorControl.resources
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdcomponent/obj/VirtualIO/MtdComponent.KeyenceSR2000Control.resources
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdcomponent/obj/VirtualIO/MtdComponent.KeyenceSR700Control.resources
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdcomponent/obj/VirtualIO/MtdComponent.NozzleControl.resources
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdcomponent/obj/VirtualIO/MtdComponent.PressureSensorLabel.resources
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdcomponent/obj/VirtualIO/MtdComponent.Properties.Resources.resources
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdcomponent/obj/VirtualIO/MtdComponent.RS232Control.resources
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdcomponent/obj/VirtualIO/MtdComponent.csproj.CopyComplete
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdcomponent/obj/VirtualIO/MtdComponent.csproj.FileListAbsolute.txt
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdcomponent/obj/VirtualIO/MtdComponent.dll
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdcomponent/obj/VirtualIO/TempPE/Properties.Resources.Designer.cs.dll
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdcomponent/obj/x86/VirtualIO/TempPE/Properties.Resources.Designer.cs.dll
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdcomponent/obj/x86/VirtualIO/build.force
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdcv/MtdCV.csproj.vspscc
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdcv/bin/Debug/AMS.Profile.dll
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdcv/bin/Debug/Basler.Pylon.dll
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdcv/bin/Debug/MtdCV.dll
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdcv/bin/Debug/MtdCV.dll.config
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdcv/bin/Debug/MtdLibrary.dll
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdcv/bin/Debug/MtdLibrary.dll.config
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdcv/bin/Debug/MvCameraControl.Net.dll
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdcv/bin/Debug/NationalInstruments.Common.dll
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdcv/bin/Debug/NationalInstruments.Vision.Common.dll
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdcv/bin/Debug/NationalInstruments.Vision.dll
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdcv/bin/Debug/PylonC.NET.dll
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdcv/bin/Debug/PylonC.NETSupportLibrary.dll
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdcv/bin/Debug/libiconv-2.dll
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdcv/bin/Debug/libzbar-cil.dll
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdcv/bin/Debug/libzbar.dll
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdcv/bin/Release/AMS.Profile.dll
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdcv/bin/Release/Automation.BDaq.dll
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdcv/bin/Release/IoControl.dll
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdcv/bin/Release/MtdCV.dll
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdcv/bin/Release/MtdCV.dll.config
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdcv/bin/Release/MtdLibrary.dll
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdcv/bin/Release/MvCameraControl.Net.dll
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdcv/bin/Release/NationalInstruments.Common.dll
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdcv/bin/Release/NationalInstruments.Vision.Common.dll
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdcv/bin/Release/NationalInstruments.Vision.dll
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdcv/bin/Release/PylonC.NET.dll
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdcv/bin/Release/PylonC.NET.xml
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdcv/bin/Release/PylonC.NETSupportLibrary.dll
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdcv/bin/Release/libzbar-cil.dll
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdcv/bin/VirtualIO/AMS.Profile.dll
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdcv/bin/VirtualIO/Basler.Pylon.dll
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdcv/bin/VirtualIO/MtdCV.dll
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdcv/bin/VirtualIO/MtdCV.dll.config
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdcv/bin/VirtualIO/MtdLibrary.dll
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdcv/bin/VirtualIO/MtdLibrary.dll.config
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdcv/bin/VirtualIO/MvCameraControl.Net.dll
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdcv/bin/VirtualIO/NationalInstruments.Common.Native.dll
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdcv/bin/VirtualIO/NationalInstruments.Common.dll
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdcv/bin/VirtualIO/NationalInstruments.MStudioCLM.dll
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdcv/bin/VirtualIO/NationalInstruments.NiLmClientDLL.dll
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdcv/bin/VirtualIO/NationalInstruments.Vision.Common.dll
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdcv/bin/VirtualIO/NationalInstruments.Vision.dll
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdcv/bin/VirtualIO/PylonC.NET.dll
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdcv/bin/VirtualIO/PylonC.NETSupportLibrary.dll
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdcv/bin/VirtualIO/libiconv-2.dll
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdcv/bin/VirtualIO/libzbar-cil.dll
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdcv/bin/VirtualIO/libzbar.dll
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdcv/lib/AMS.Profile.dll
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdcv/lib/Basler.Pylon.dll
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdcv/lib/MvCameraControl.Net.dll
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdcv/lib/NationalInstruments.Common.dll
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdcv/lib/NationalInstruments.Vision.Common.dll
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdcv/lib/NationalInstruments.Vision.dll
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdcv/lib/OPTController.dll
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdcv/lib/PylonC.NET.dll
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdcv/lib/PylonC.NETSupportLibrary.dll
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdcv/lib/libiconv-2.dll
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdcv/lib/libzbar-cil.dll
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdcv/lib/libzbar.dll
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdcv/obj/Debug/.NETFramework,Version=v4.5.2.AssemblyAttributes.cs
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdcv/obj/Debug/.NETFramework,Version=v4.7.2.AssemblyAttributes.cs
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdcv/obj/Debug/MtdCV.AdvancedEdgeDetectorParameterUI.resources
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdcv/obj/Debug/MtdCV.BasicFunctions.Frame.RefFrameControl.resources
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdcv/obj/Debug/MtdCV.BeightnessSettingForm.resources
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdcv/obj/Debug/MtdCV.BrightParticleCenterFinderForm.resources
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdcv/obj/Debug/MtdCV.CcdBasicFunctionUI.resources
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdcv/obj/Debug/MtdCV.CcdExpTimeUI.resources
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdcv/obj/Debug/MtdCV.CircularEdgeFinderForm.resources
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdcv/obj/Debug/MtdCV.CircularEdgeParameterUI.resources
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdcv/obj/Debug/MtdCV.ContourAnalysisForm.resources
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdcv/obj/Debug/MtdCV.ContourAnalysisParameterUI.resources
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdcv/obj/Debug/MtdCV.ContourAnalysisUI.resources
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdcv/obj/Debug/MtdCV.DataMatrixReaderForm.resources
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdcv/obj/Debug/MtdCV.DataMatrixReaderParameterUI.resources
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdcv/obj/Debug/MtdCV.DataMatrixReaderUI.resources
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdcv/obj/Debug/MtdCV.EdgeDetectorForm.resources
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdcv/obj/Debug/MtdCV.EdgeDetectorUI.resources
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdcv/obj/Debug/MtdCV.GeometricEdgeBasedPatternMatcherForm.resources
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdcv/obj/Debug/MtdCV.GeometricEdgePatternMatchParameterUI.resources
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdcv/obj/Debug/MtdCV.GoldenTemplateComparisonForm.resources
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdcv/obj/Debug/MtdCV.GoldenTemplateComparisonUI.resources
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdcv/obj/Debug/MtdCV.GoldenTemplateParamterUI.resources
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdcv/obj/Debug/MtdCV.GrayLookupTableForm.resources
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdcv/obj/Debug/MtdCV.GrayMorthologyForm.resources
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdcv/obj/Debug/MtdCV.HistogramCalSettingForm.resources
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdcv/obj/Debug/MtdCV.ImageConfirmWindow.resources
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdcv/obj/Debug/MtdCV.ImageProcessGrayMorthology.resources
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdcv/obj/Debug/MtdCV.ImageRotationSettingForm.resources
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdcv/obj/Debug/MtdCV.ImgProcessBCG_UI.resources
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdcv/obj/Debug/MtdCV.ImgProcessBrightParticleCenter.resources
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdcv/obj/Debug/MtdCV.ImgProcessEdgeBasic_Circle.resources
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdcv/obj/Debug/MtdCV.ImgProcessEdgeBasic_Line.resources
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdcv/obj/Debug/MtdCV.ImgProcessGeometricEdgePatternMatch.resources
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdcv/obj/Debug/MtdCV.ImgProcessGrayLookupTable.resources
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdcv/obj/Debug/MtdCV.ImgProcessHistogramCal.resources
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdcv/obj/Debug/MtdCV.ImgProcessMorthology.resources
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdcv/obj/Debug/MtdCV.ImgProcessMultiPatternMatch.resources
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdcv/obj/Debug/MtdCV.ImgProcessOCRReader.resources
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdcv/obj/Debug/MtdCV.ImgProcessParticleAnalysis.resources
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdcv/obj/Debug/MtdCV.ImgProcessParticleFilter.resources
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdcv/obj/Debug/MtdCV.ImgProcessPatternMatch.resources
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdcv/obj/Debug/MtdCV.ImgProcessQuantify.resources
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdcv/obj/Debug/MtdCV.ImgProcessRotation.resources
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdcv/obj/Debug/MtdCV.ImgProcessSharedMultiPatternMatch.resources
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdcv/obj/Debug/MtdCV.ImgProcessThreshold.resources
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdcv/obj/Debug/MtdCV.ImgProcessVarCalculation.resources
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdcv/obj/Debug/MtdCV.InputConstructorDataForm.resources
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdcv/obj/Debug/MtdCV.InputConstructorDataForm_ArrayInput.resources
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdcv/obj/Debug/MtdCV.Inspect1D_BarcodeParameterUI.resources
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdcv/obj/Debug/MtdCV.LightIntensityUI.resources
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdcv/obj/Debug/MtdCV.LineEdgeFinderForm.resources
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdcv/obj/Debug/MtdCV.LineEdgeParameterUI.resources
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdcv/obj/Debug/MtdCV.MorthologyForm.resources
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdcv/obj/Debug/MtdCV.MultiPatternMatcherForm.resources
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdcv/obj/Debug/MtdCV.NIViewer.resources
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdcv/obj/Debug/MtdCV.OCRReaderForm.resources
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdcv/obj/Debug/MtdCV.ParticleAnalysisForm.resources
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdcv/obj/Debug/MtdCV.ParticleFilterForm.resources
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdcv/obj/Debug/MtdCV.PatternMatchParameterUI.resources
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdcv/obj/Debug/MtdCV.PatternMatcherForm.resources
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdcv/obj/Debug/MtdCV.ProcessSessionBuilderUI.resources
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdcv/obj/Debug/MtdCV.Properties.Resources.resources
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdcv/obj/Debug/MtdCV.QRReaderParameterUI.resources
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdcv/obj/Debug/MtdCV.QRReaderUI.resources
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdcv/obj/Debug/MtdCV.QrCodeReaderSettingForm.resources
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdcv/obj/Debug/MtdCV.QuantifyForm.resources
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdcv/obj/Debug/MtdCV.QuantifyParameterUI.resources
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdcv/obj/Debug/MtdCV.Read1D_BarcodeParameterUI.resources
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdcv/obj/Debug/MtdCV.SharedMultiPatternMatcherForm.resources
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdcv/obj/Debug/MtdCV.SimpleEdgeDetectorParameterUI.resources
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdcv/obj/Debug/MtdCV.ThresholdForm.resources
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdcv/obj/Debug/MtdCV.VarCalculationForm.resources
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdcv/obj/Debug/MtdCV._1D_BarcodeInspectForm.resources
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdcv/obj/Debug/MtdCV._1D_BarcodeInspectUI.resources
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdcv/obj/Debug/MtdCV._1D_BarcodeReaderForm.resources
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdcv/obj/Debug/MtdCV._1D_BarcodeReaderUI.resources
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdcv/obj/Debug/MtdCV.csproj.CopyComplete
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdcv/obj/Debug/MtdCV.csproj.FileListAbsolute.txt
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdcv/obj/Debug/MtdCV.dll
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdcv/obj/Debug/TempPE/Properties.Resources.Designer.cs.dll
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdcv/obj/Release/MtdCV.AdvancedEdgeDetectorParameterUI.resources
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdcv/obj/Release/MtdCV.BasicFunctions.Frame.RefFrameControl.resources
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdcv/obj/Release/MtdCV.BeightnessSettingForm.resources
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdcv/obj/Release/MtdCV.CcdBasicFunctionUI.resources
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdcv/obj/Release/MtdCV.CcdExpTimeUI.resources
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdcv/obj/Release/MtdCV.CircularEdgeFinderForm.resources
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdcv/obj/Release/MtdCV.CircularEdgeParameterUI.resources
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdcv/obj/Release/MtdCV.ContourAnalysisForm.resources
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdcv/obj/Release/MtdCV.ContourAnalysisParameterUI.resources
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdcv/obj/Release/MtdCV.ContourAnalysisUI.resources
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdcv/obj/Release/MtdCV.DataMatrixReaderForm.resources
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdcv/obj/Release/MtdCV.DataMatrixReaderParameterUI.resources
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdcv/obj/Release/MtdCV.DataMatrixReaderUI.resources
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdcv/obj/Release/MtdCV.EdgeDetectorForm.resources
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdcv/obj/Release/MtdCV.EdgeDetectorUI.resources
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdcv/obj/Release/MtdCV.GeometricEdgeBasedPatternMatcherForm.resources
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdcv/obj/Release/MtdCV.GeometricEdgePatternMatchParameterUI.resources
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdcv/obj/Release/MtdCV.GoldenTemplateComparisonForm.resources
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdcv/obj/Release/MtdCV.GoldenTemplateComparisonUI.resources
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdcv/obj/Release/MtdCV.GoldenTemplateParamterUI.resources
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdcv/obj/Release/MtdCV.ImageConfirmWindow.resources
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdcv/obj/Release/MtdCV.ImgProcessBCG_UI.resources
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdcv/obj/Release/MtdCV.ImgProcessEdgeBasic_Circle.resources
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdcv/obj/Release/MtdCV.ImgProcessEdgeBasic_Line.resources
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdcv/obj/Release/MtdCV.ImgProcessGeometricEdgePatternMatch.resources
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdcv/obj/Release/MtdCV.ImgProcessPatternMatch.resources
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdcv/obj/Release/MtdCV.ImgProcessQuantify.resources
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdcv/obj/Release/MtdCV.ImgProcessThreshold.resources
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdcv/obj/Release/MtdCV.InputConstructorDataForm.resources
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdcv/obj/Release/MtdCV.InputConstructorDataForm_ArrayInput.resources
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdcv/obj/Release/MtdCV.Inspect1D_BarcodeParameterUI.resources
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdcv/obj/Release/MtdCV.LightIntensityUI.resources
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdcv/obj/Release/MtdCV.LineEdgeFinderForm.resources
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdcv/obj/Release/MtdCV.LineEdgeParameterUI.resources
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdcv/obj/Release/MtdCV.NIViewer.resources
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdcv/obj/Release/MtdCV.PatternMatchParameterUI.resources
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdcv/obj/Release/MtdCV.PatternMatcherForm.resources
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdcv/obj/Release/MtdCV.ProcessSessionBuilderUI.resources
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdcv/obj/Release/MtdCV.Properties.Resources.resources
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdcv/obj/Release/MtdCV.QRReaderParameterUI.resources
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdcv/obj/Release/MtdCV.QRReaderUI.resources
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdcv/obj/Release/MtdCV.QrCodeReaderSettingForm.resources
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdcv/obj/Release/MtdCV.QuantifyForm.resources
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdcv/obj/Release/MtdCV.QuantifyParameterUI.resources
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdcv/obj/Release/MtdCV.Read1D_BarcodeParameterUI.resources
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdcv/obj/Release/MtdCV.SimpleEdgeDetectorParameterUI.resources
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdcv/obj/Release/MtdCV.ThresholdForm.resources
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdcv/obj/Release/MtdCV._1D_BarcodeInspectForm.resources
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdcv/obj/Release/MtdCV._1D_BarcodeInspectUI.resources
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdcv/obj/Release/MtdCV._1D_BarcodeReaderForm.resources
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdcv/obj/Release/MtdCV._1D_BarcodeReaderUI.resources
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdcv/obj/Release/MtdCV.csproj.FileListAbsolute.txt
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdcv/obj/Release/MtdCV.dll
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdcv/obj/Release/TempPE/Properties.Resources.Designer.cs.dll
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdcv/obj/VirtualIO/.NETFramework,Version=v4.5.2.AssemblyAttributes.cs
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdcv/obj/VirtualIO/.NETFramework,Version=v4.7.2.AssemblyAttributes.cs
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdcv/obj/VirtualIO/MtdCV.AdvancedEdgeDetectorParameterUI.resources
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdcv/obj/VirtualIO/MtdCV.BasicFunctions.Frame.RefFrameControl.resources
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdcv/obj/VirtualIO/MtdCV.BeightnessSettingForm.resources
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdcv/obj/VirtualIO/MtdCV.BrightParticleCenterFinderForm.resources
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdcv/obj/VirtualIO/MtdCV.CcdBasicFunctionUI.resources
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdcv/obj/VirtualIO/MtdCV.CcdExpTimeUI.resources
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdcv/obj/VirtualIO/MtdCV.CircularEdgeFinderForm.resources
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdcv/obj/VirtualIO/MtdCV.CircularEdgeParameterUI.resources
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdcv/obj/VirtualIO/MtdCV.ContourAnalysisForm.resources
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdcv/obj/VirtualIO/MtdCV.ContourAnalysisParameterUI.resources
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdcv/obj/VirtualIO/MtdCV.ContourAnalysisUI.resources
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdcv/obj/VirtualIO/MtdCV.DataMatrixReaderForm.resources
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdcv/obj/VirtualIO/MtdCV.DataMatrixReaderParameterUI.resources
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdcv/obj/VirtualIO/MtdCV.DataMatrixReaderUI.resources
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdcv/obj/VirtualIO/MtdCV.EdgeDetectorForm.resources
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdcv/obj/VirtualIO/MtdCV.EdgeDetectorUI.resources
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdcv/obj/VirtualIO/MtdCV.GeometricEdgeBasedPatternMatcherForm.resources
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdcv/obj/VirtualIO/MtdCV.GeometricEdgePatternMatchParameterUI.resources
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdcv/obj/VirtualIO/MtdCV.GoldenTemplateComparisonForm.resources
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdcv/obj/VirtualIO/MtdCV.GoldenTemplateComparisonUI.resources
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdcv/obj/VirtualIO/MtdCV.GoldenTemplateParamterUI.resources
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdcv/obj/VirtualIO/MtdCV.GrayLookupTableForm.resources
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdcv/obj/VirtualIO/MtdCV.GrayMorthologyForm.resources
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdcv/obj/VirtualIO/MtdCV.HistogramCalSettingForm.resources
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdcv/obj/VirtualIO/MtdCV.ImageConfirmWindow.resources
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdcv/obj/VirtualIO/MtdCV.ImageProcessGrayMorthology.resources
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdcv/obj/VirtualIO/MtdCV.ImageRotationSettingForm.resources
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdcv/obj/VirtualIO/MtdCV.ImgProcessBCG_UI.resources
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdcv/obj/VirtualIO/MtdCV.ImgProcessBrightParticleCenter.resources
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdcv/obj/VirtualIO/MtdCV.ImgProcessEdgeBasic_Circle.resources
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdcv/obj/VirtualIO/MtdCV.ImgProcessEdgeBasic_Line.resources
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdcv/obj/VirtualIO/MtdCV.ImgProcessGeometricEdgePatternMatch.resources
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdcv/obj/VirtualIO/MtdCV.ImgProcessGrayLookupTable.resources
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdcv/obj/VirtualIO/MtdCV.ImgProcessHistogramCal.resources
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdcv/obj/VirtualIO/MtdCV.ImgProcessMorthology.resources
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdcv/obj/VirtualIO/MtdCV.ImgProcessMultiPatternMatch.resources
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdcv/obj/VirtualIO/MtdCV.ImgProcessOCRReader.resources
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdcv/obj/VirtualIO/MtdCV.ImgProcessParticleAnalysis.resources
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdcv/obj/VirtualIO/MtdCV.ImgProcessParticleFilter.resources
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdcv/obj/VirtualIO/MtdCV.ImgProcessPatternMatch.resources
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdcv/obj/VirtualIO/MtdCV.ImgProcessQuantify.resources
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdcv/obj/VirtualIO/MtdCV.ImgProcessRotation.resources
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdcv/obj/VirtualIO/MtdCV.ImgProcessSharedMultiPatternMatch.resources
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdcv/obj/VirtualIO/MtdCV.ImgProcessThreshold.resources
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdcv/obj/VirtualIO/MtdCV.ImgProcessVarCalculation.resources
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdcv/obj/VirtualIO/MtdCV.InputConstructorDataForm.resources
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdcv/obj/VirtualIO/MtdCV.InputConstructorDataForm_ArrayInput.resources
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdcv/obj/VirtualIO/MtdCV.Inspect1D_BarcodeParameterUI.resources
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdcv/obj/VirtualIO/MtdCV.LightIntensityUI.resources
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdcv/obj/VirtualIO/MtdCV.LineEdgeFinderForm.resources
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdcv/obj/VirtualIO/MtdCV.LineEdgeParameterUI.resources
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdcv/obj/VirtualIO/MtdCV.MorthologyForm.resources
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdcv/obj/VirtualIO/MtdCV.MultiPatternMatcherForm.resources
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdcv/obj/VirtualIO/MtdCV.NIViewer.resources
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdcv/obj/VirtualIO/MtdCV.OCRReaderForm.resources
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdcv/obj/VirtualIO/MtdCV.ParticleAnalysisForm.resources
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdcv/obj/VirtualIO/MtdCV.ParticleFilterForm.resources
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdcv/obj/VirtualIO/MtdCV.PatternMatchParameterUI.resources
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdcv/obj/VirtualIO/MtdCV.PatternMatcherForm.resources
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdcv/obj/VirtualIO/MtdCV.ProcessSessionBuilderUI.resources
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdcv/obj/VirtualIO/MtdCV.Properties.Resources.resources
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdcv/obj/VirtualIO/MtdCV.QRReaderParameterUI.resources
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdcv/obj/VirtualIO/MtdCV.QRReaderUI.resources
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdcv/obj/VirtualIO/MtdCV.QrCodeReaderSettingForm.resources
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdcv/obj/VirtualIO/MtdCV.QuantifyForm.resources
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdcv/obj/VirtualIO/MtdCV.QuantifyParameterUI.resources
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdcv/obj/VirtualIO/MtdCV.Read1D_BarcodeParameterUI.resources
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdcv/obj/VirtualIO/MtdCV.SharedMultiPatternMatcherForm.resources
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdcv/obj/VirtualIO/MtdCV.SimpleEdgeDetectorParameterUI.resources
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdcv/obj/VirtualIO/MtdCV.ThresholdForm.resources
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdcv/obj/VirtualIO/MtdCV.VarCalculationForm.resources
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdcv/obj/VirtualIO/MtdCV._1D_BarcodeInspectForm.resources
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdcv/obj/VirtualIO/MtdCV._1D_BarcodeInspectUI.resources
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdcv/obj/VirtualIO/MtdCV._1D_BarcodeReaderForm.resources
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdcv/obj/VirtualIO/MtdCV._1D_BarcodeReaderUI.resources
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdcv/obj/VirtualIO/MtdCV.csproj.CopyComplete
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdcv/obj/VirtualIO/MtdCV.csproj.FileListAbsolute.txt
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdcv/obj/VirtualIO/MtdCV.dll
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdcv/obj/VirtualIO/TempPE/Properties.Resources.Designer.cs.dll
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdcv/obj/x86/VirtualIO/TempPE/Properties.Resources.Designer.cs.dll
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdcv/obj/x86/VirtualIO/build.force
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdframework/MtdFramework.csproj.vspscc
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdframework/bin/Debug/AMS.Profile.dll
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdframework/bin/Debug/AdvMotAPI.dll
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdframework/bin/Debug/AdvMotProject.dll
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdframework/bin/Debug/Automation.BDaq.dll
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdframework/bin/Debug/Communication.dll
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdframework/bin/Debug/IoControl.dll
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdframework/bin/Debug/IoControl.dll.config
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdframework/bin/Debug/Keyence.AutoID.SDK.dll
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdframework/bin/Debug/MtdComponent.dll
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdframework/bin/Debug/MtdFramework.dll
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdframework/bin/Debug/MtdFramework.dll.config
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdframework/bin/Debug/MtdLibrary.dll
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdframework/bin/Debug/MtdLibrary.dll.config
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdframework/bin/Debug/VncClientControlCommon.dll
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdframework/bin/Debug/VncClientControlCommonLib.dll
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdframework/bin/Release/AMS.Profile.dll
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdframework/bin/Release/Automation.BDaq.dll
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdframework/bin/Release/Communication.dll
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdframework/bin/Release/IoControl.dll
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdframework/bin/Release/Keyence.AutoID.SDK.dll
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdframework/bin/Release/MtdComponent.dll
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdframework/bin/Release/MtdFramework.dll
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdframework/bin/Release/MtdFramework.dll.config
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdframework/bin/Release/MtdLibrary.dll
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdframework/bin/Release/VncClientControlCommon.dll
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdframework/bin/Release/VncClientControlCommonLib.dll
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdframework/obj/Debug/.NETFramework,Version=v4.5.2.AssemblyAttributes.cs
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdframework/obj/Debug/.NETFramework,Version=v4.7.2.AssemblyAttributes.cs
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdframework/obj/Debug/MtdFramework.ErrMsg.resources
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdframework/obj/Debug/MtdFramework.MtdFormBase.resources
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdframework/obj/Debug/MtdFramework.Properties.Resources.resources
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdframework/obj/Debug/MtdFramework.csproj.CopyComplete
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdframework/obj/Debug/MtdFramework.csproj.FileListAbsolute.txt
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdframework/obj/Debug/MtdFramework.dll
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdframework/obj/Debug/TempPE/Properties.Resources.Designer.cs.dll
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdframework/obj/Release/MtdFramework.ErrMsg.resources
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdframework/obj/Release/MtdFramework.MtdFormBase.resources
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdframework/obj/Release/MtdFramework.Properties.Resources.resources
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdframework/obj/Release/MtdFramework.csproj.FileListAbsolute.txt
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdframework/obj/Release/MtdFramework.dll
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdframework/obj/Release/TempPE/Properties.Resources.Designer.cs.dll
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdframework/obj/VirtualIO/.NETFramework,Version=v4.5.2.AssemblyAttributes.cs
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdframework/obj/VirtualIO/.NETFramework,Version=v4.7.2.AssemblyAttributes.cs
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdframework/obj/VirtualIO/MtdFramework.ErrMsg.resources
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdframework/obj/VirtualIO/MtdFramework.MtdFormBase.resources
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdframework/obj/VirtualIO/MtdFramework.Properties.Resources.resources
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdframework/obj/VirtualIO/MtdFramework.csproj.FileListAbsolute.txt
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdframework/obj/VirtualIO/TempPE/Properties.Resources.Designer.cs.dll
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdframework/obj/x86/VirtualIO/TempPE/Properties.Resources.Designer.cs.dll
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdframework/obj/x86/VirtualIO/build.force
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdlibrary/Library/AMS.Profile.dll
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdlibrary/MtdLibrary.csproj.vspscc
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdlibrary/bin/Debug/AMS.Profile.dll
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdlibrary/bin/Debug/MtdLibrary.dll
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdlibrary/bin/Debug/MtdLibrary.dll.config
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdlibrary/bin/Release/AMS.Profile.dll
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdlibrary/bin/Release/MtdLibrary.dll
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdlibrary/bin/Release/MtdLibrary.dll.config
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdlibrary/bin/VirtualIO/AMS.Profile.dll
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdlibrary/bin/VirtualIO/MtdLibrary.dll
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdlibrary/bin/VirtualIO/MtdLibrary.dll.config
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdlibrary/obj/Debug/.NETFramework,Version=v4.5.2.AssemblyAttributes.cs
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdlibrary/obj/Debug/.NETFramework,Version=v4.7.2.AssemblyAttributes.cs
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdlibrary/obj/Debug/Measurement.CalculationCPK_UI.resources
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdlibrary/obj/Debug/MtdLibrary.AuthorityForm.resources
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdlibrary/obj/Debug/MtdLibrary.FloatingMessage.resources
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdlibrary/obj/Debug/MtdLibrary.PassWordCheck.resources
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdlibrary/obj/Debug/MtdLibrary.PasswordForm.resources
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdlibrary/obj/Debug/MtdLibrary.Properties.Resources.resources
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdlibrary/obj/Debug/MtdLibrary.csproj.CopyComplete
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdlibrary/obj/Debug/MtdLibrary.csproj.FileListAbsolute.txt
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdlibrary/obj/Debug/MtdLibrary.dll
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdlibrary/obj/Debug/TempPE/Properties.Resources.Designer.cs.dll
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdlibrary/obj/Release/Measurement.CalculationCPK_UI.resources
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdlibrary/obj/Release/MtdLibrary.AuthorityForm.resources
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdlibrary/obj/Release/MtdLibrary.FloatingMessage.resources
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdlibrary/obj/Release/MtdLibrary.PassWordCheck.resources
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdlibrary/obj/Release/MtdLibrary.PasswordForm.resources
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdlibrary/obj/Release/MtdLibrary.Properties.Resources.resources
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdlibrary/obj/Release/MtdLibrary.csproj.FileListAbsolute.txt
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdlibrary/obj/Release/MtdLibrary.dll
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdlibrary/obj/Release/TempPE/Properties.Resources.Designer.cs.dll
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdlibrary/obj/VirtualIO/.NETFramework,Version=v4.5.2.AssemblyAttributes.cs
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdlibrary/obj/VirtualIO/.NETFramework,Version=v4.7.2.AssemblyAttributes.cs
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdlibrary/obj/VirtualIO/Measurement.CalculationCPK_UI.resources
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdlibrary/obj/VirtualIO/MtdLibrary.AuthorityForm.resources
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdlibrary/obj/VirtualIO/MtdLibrary.FloatingMessage.resources
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdlibrary/obj/VirtualIO/MtdLibrary.PassWordCheck.resources
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdlibrary/obj/VirtualIO/MtdLibrary.PasswordForm.resources
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdlibrary/obj/VirtualIO/MtdLibrary.Properties.Resources.resources
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdlibrary/obj/VirtualIO/MtdLibrary.csproj.CopyComplete
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdlibrary/obj/VirtualIO/MtdLibrary.csproj.FileListAbsolute.txt
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdlibrary/obj/VirtualIO/MtdLibrary.dll
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdlibrary/obj/VirtualIO/TempPE/Properties.Resources.Designer.cs.dll
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdlibrary/obj/x86/VirtualIO/TempPE/Properties.Resources.Designer.cs.dll
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdstatemachine/MtdStateMachine.csproj.vspscc
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdstatemachine/bin/Debug/AMS.Profile.dll
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdstatemachine/bin/Debug/AdvMotAPI.dll
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdstatemachine/bin/Debug/AdvMotProject.dll
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdstatemachine/bin/Debug/Automation.BDaq.dll
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdstatemachine/bin/Debug/Communication.dll
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdstatemachine/bin/Debug/IoControl.dll
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdstatemachine/bin/Debug/IoControl.dll.config
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdstatemachine/bin/Debug/Keyence.AutoID.SDK.dll
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdstatemachine/bin/Debug/MtdComponent.dll
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdstatemachine/bin/Debug/MtdFramework.dll
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdstatemachine/bin/Debug/MtdFramework.dll.config
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdstatemachine/bin/Debug/MtdLibrary.dll
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdstatemachine/bin/Debug/MtdLibrary.dll.config
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdstatemachine/bin/Debug/MtdStateMachine.dll
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdstatemachine/bin/Debug/MtdStateMachine.dll.config
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdstatemachine/bin/Debug/VncClientControlCommon.dll
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdstatemachine/bin/Debug/VncClientControlCommonLib.dll
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdstatemachine/bin/Release/AMS.Profile.dll
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdstatemachine/bin/Release/Automation.BDaq.dll
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdstatemachine/bin/Release/Communication.dll
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdstatemachine/bin/Release/IoControl.dll
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdstatemachine/bin/Release/Keyence.AutoID.SDK.dll
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdstatemachine/bin/Release/MtdComponent.dll
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdstatemachine/bin/Release/MtdFramework.dll
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdstatemachine/bin/Release/MtdLibrary.dll
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdstatemachine/bin/Release/MtdStateMachine.dll
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdstatemachine/bin/Release/MtdStateMachine.dll.config
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdstatemachine/bin/Release/VncClientControlCommon.dll
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdstatemachine/bin/Release/VncClientControlCommonLib.dll
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdstatemachine/obj/Debug/.NETFramework,Version=v4.5.2.AssemblyAttributes.cs
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdstatemachine/obj/Debug/.NETFramework,Version=v4.7.2.AssemblyAttributes.cs
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdstatemachine/obj/Debug/AutoProcess.ThreadStepRunUI.resources
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdstatemachine/obj/Debug/MtdStateMachine.Properties.Resources.resources
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdstatemachine/obj/Debug/MtdStateMachine.csproj.CopyComplete
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdstatemachine/obj/Debug/MtdStateMachine.csproj.FileListAbsolute.txt
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdstatemachine/obj/Debug/MtdStateMachine.dll
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdstatemachine/obj/Debug/TempPE/Properties.Resources.Designer.cs.dll
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdstatemachine/obj/Release/AutoProcess.ThreadStepRunUI.resources
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdstatemachine/obj/Release/MtdStateMachine.Properties.Resources.resources
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdstatemachine/obj/Release/MtdStateMachine.csproj.FileListAbsolute.txt
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdstatemachine/obj/Release/MtdStateMachine.dll
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdstatemachine/obj/VirtualIO/.NETFramework,Version=v4.5.2.AssemblyAttributes.cs
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdstatemachine/obj/VirtualIO/.NETFramework,Version=v4.7.2.AssemblyAttributes.cs
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdstatemachine/obj/VirtualIO/AutoProcess.ThreadStepRunUI.resources
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdstatemachine/obj/VirtualIO/MtdStateMachine.Properties.Resources.resources
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdstatemachine/obj/VirtualIO/MtdStateMachine.csproj.FileListAbsolute.txt
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-mtdstatemachine/obj/x86/VirtualIO/build.force
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-robotuilibrary/RobotUiLibrary/RobotUITest/bin/Debug/AMS.Profile.dll
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-robotuilibrary/RobotUiLibrary/RobotUITest/bin/Debug/MtdLibrary.dll
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-robotuilibrary/RobotUiLibrary/RobotUITest/bin/Debug/MtdLibrary.dll.config
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-robotuilibrary/RobotUiLibrary/RobotUITest/bin/Debug/RobotUITest.exe.config
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-robotuilibrary/RobotUiLibrary/RobotUITest/bin/Debug/RobotUiLibrary.dll
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-robotuilibrary/RobotUiLibrary/RobotUITest/obj/Debug/RobotUITest.Form1.resources
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-robotuilibrary/RobotUiLibrary/RobotUITest/obj/Debug/RobotUITest.Properties.Resources.resources
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-robotuilibrary/RobotUiLibrary/RobotUITest/obj/Debug/RobotUITest.csproj.FileListAbsolute.txt
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-robotuilibrary/RobotUiLibrary/RobotUITest/obj/Debug/build.force
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-robotuilibrary/RobotUiLibrary/RobotUiLibrary/AMS.Profile.dll
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-robotuilibrary/RobotUiLibrary/RobotUiLibrary/RobotUiLibrary.csproj.vspscc
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-robotuilibrary/RobotUiLibrary/RobotUiLibrary/bin/Debug/AMS.Profile.dll
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-robotuilibrary/RobotUiLibrary/RobotUiLibrary/bin/Debug/MathNet.Numerics.dll
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-robotuilibrary/RobotUiLibrary/RobotUiLibrary/bin/Debug/MtdLibrary.dll
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-robotuilibrary/RobotUiLibrary/RobotUiLibrary/bin/Debug/MtdLibrary.dll.config
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-robotuilibrary/RobotUiLibrary/RobotUiLibrary/bin/Debug/RobotMath.dll
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-robotuilibrary/RobotUiLibrary/RobotUiLibrary/bin/Debug/RobotUiLibrary.dll
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-robotuilibrary/RobotUiLibrary/RobotUiLibrary/bin/Release/AMS.Profile.dll
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-robotuilibrary/RobotUiLibrary/RobotUiLibrary/bin/Release/MtdLibrary.dll
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-robotuilibrary/RobotUiLibrary/RobotUiLibrary/bin/Release/RobotUiLibrary.dll
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-robotuilibrary/RobotUiLibrary/RobotUiLibrary/bin/VirtualIO/AMS.Profile.dll
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-robotuilibrary/RobotUiLibrary/RobotUiLibrary/bin/VirtualIO/MathNet.Numerics.dll
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-robotuilibrary/RobotUiLibrary/RobotUiLibrary/bin/VirtualIO/MtdLibrary.dll
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-robotuilibrary/RobotUiLibrary/RobotUiLibrary/bin/VirtualIO/MtdLibrary.dll.config
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-robotuilibrary/RobotUiLibrary/RobotUiLibrary/bin/VirtualIO/RobotMath.dll
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-robotuilibrary/RobotUiLibrary/RobotUiLibrary/bin/VirtualIO/RobotUiLibrary.dll
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-robotuilibrary/RobotUiLibrary/RobotUiLibrary/bin/x86/Debug/AMS.Profile.dll
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-robotuilibrary/RobotUiLibrary/RobotUiLibrary/bin/x86/Debug/MtdLibrary.dll
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-robotuilibrary/RobotUiLibrary/RobotUiLibrary/bin/x86/Debug/RobotUiLibrary.dll
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-robotuilibrary/RobotUiLibrary/RobotUiLibrary/bin/x86/VirtualIO/AMS.Profile.dll
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-robotuilibrary/RobotUiLibrary/RobotUiLibrary/bin/x86/VirtualIO/MtdLibrary.dll
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-robotuilibrary/RobotUiLibrary/RobotUiLibrary/bin/x86/VirtualIO/RobotUiLibrary.dll
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-robotuilibrary/RobotUiLibrary/RobotUiLibrary/obj/Debug/.NETFramework,Version=v4.5.2.AssemblyAttributes.cs
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-robotuilibrary/RobotUiLibrary/RobotUiLibrary/obj/Debug/.NETFramework,Version=v4.7.2.AssemblyAttributes.cs
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-robotuilibrary/RobotUiLibrary/RobotUiLibrary/obj/Debug/EpsonRobotClass.RobotPositionTunerUI.resources
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-robotuilibrary/RobotUiLibrary/RobotUiLibrary/obj/Debug/RobotUiLibrary.RobotPositionAdjusterUI.resources
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-robotuilibrary/RobotUiLibrary/RobotUiLibrary/obj/Debug/RobotUiLibrary.RobotUiControl.resources
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-robotuilibrary/RobotUiLibrary/RobotUiLibrary/obj/Debug/RobotUiLibrary.csproj.CopyComplete
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-robotuilibrary/RobotUiLibrary/RobotUiLibrary/obj/Debug/RobotUiLibrary.csproj.FileListAbsolute.txt
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-robotuilibrary/RobotUiLibrary/RobotUiLibrary/obj/Debug/RobotUiLibrary.dll
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-robotuilibrary/RobotUiLibrary/RobotUiLibrary/obj/Release/EpsonRobotClass.RobotPositionTunerUI.resources
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-robotuilibrary/RobotUiLibrary/RobotUiLibrary/obj/Release/RobotUiLibrary.RobotPositionAdjusterUI.resources
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-robotuilibrary/RobotUiLibrary/RobotUiLibrary/obj/Release/RobotUiLibrary.RobotUiControl.resources
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-robotuilibrary/RobotUiLibrary/RobotUiLibrary/obj/Release/RobotUiLibrary.csproj.FileListAbsolute.txt
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-robotuilibrary/RobotUiLibrary/RobotUiLibrary/obj/Release/RobotUiLibrary.dll
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-robotuilibrary/RobotUiLibrary/RobotUiLibrary/obj/VirtualIO/.NETFramework,Version=v4.5.2.AssemblyAttributes.cs
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-robotuilibrary/RobotUiLibrary/RobotUiLibrary/obj/VirtualIO/.NETFramework,Version=v4.7.2.AssemblyAttributes.cs
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-robotuilibrary/RobotUiLibrary/RobotUiLibrary/obj/VirtualIO/EpsonRobotClass.RobotPositionTunerUI.resources
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-robotuilibrary/RobotUiLibrary/RobotUiLibrary/obj/VirtualIO/RobotUiLibrary.RobotPositionAdjusterUI.resources
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-robotuilibrary/RobotUiLibrary/RobotUiLibrary/obj/VirtualIO/RobotUiLibrary.RobotUiControl.resources
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-robotuilibrary/RobotUiLibrary/RobotUiLibrary/obj/VirtualIO/RobotUiLibrary.csproj.CopyComplete
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-robotuilibrary/RobotUiLibrary/RobotUiLibrary/obj/VirtualIO/RobotUiLibrary.csproj.FileListAbsolute.txt
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-robotuilibrary/RobotUiLibrary/RobotUiLibrary/obj/VirtualIO/RobotUiLibrary.dll
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-robotuilibrary/RobotUiLibrary/RobotUiLibrary/obj/x86/Debug/EpsonRobotClass.RobotPositionTunerUI.resources
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-robotuilibrary/RobotUiLibrary/RobotUiLibrary/obj/x86/Debug/RobotUiLibrary.RobotPositionAdjusterUI.resources
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-robotuilibrary/RobotUiLibrary/RobotUiLibrary/obj/x86/Debug/RobotUiLibrary.RobotUiControl.resources
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-robotuilibrary/RobotUiLibrary/RobotUiLibrary/obj/x86/Debug/RobotUiLibrary.csproj.FileListAbsolute.txt
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-robotuilibrary/RobotUiLibrary/RobotUiLibrary/obj/x86/Debug/RobotUiLibrary.dll
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-robotuilibrary/RobotUiLibrary/RobotUiLibrary/obj/x86/VirtualIO/EpsonRobotClass.RobotPositionTunerUI.resources
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-robotuilibrary/RobotUiLibrary/RobotUiLibrary/obj/x86/VirtualIO/RobotUiLibrary.RobotPositionAdjusterUI.resources
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-robotuilibrary/RobotUiLibrary/RobotUiLibrary/obj/x86/VirtualIO/RobotUiLibrary.RobotUiControl.resources
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-robotuilibrary/RobotUiLibrary/RobotUiLibrary/obj/x86/VirtualIO/RobotUiLibrary.csproj.FileListAbsolute.txt
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-robotuilibrary/RobotUiLibrary/RobotUiLibrary/obj/x86/VirtualIO/RobotUiLibrary.dll
        new file:   TY_AXM25_DOE/SharedLibraries/mtd-share-lib-robotuilibrary/RobotUiLibrary/RobotUiLibrary/obj/x86/VirtualIO/build.force
        new file:   TY_AXM25_DOE/TY_AXM25_DOE/bin/Debug/AMS.Profile.dll
        new file:   TY_AXM25_DOE/TY_AXM25_DOE/bin/Debug/AdvMotAPI.dll
        new file:   TY_AXM25_DOE/TY_AXM25_DOE/bin/Debug/AdvMotProject.dll
        new file:   TY_AXM25_DOE/TY_AXM25_DOE/bin/Debug/Automation.BDaq.dll
        new file:   TY_AXM25_DOE/TY_AXM25_DOE/bin/Debug/Basler.Pylon.dll
        new file:   TY_AXM25_DOE/TY_AXM25_DOE/bin/Debug/Communication.dll
        new file:   TY_AXM25_DOE/TY_AXM25_DOE/bin/Debug/IoControl.dll
        new file:   TY_AXM25_DOE/TY_AXM25_DOE/bin/Debug/IoControl.dll.config
        new file:   TY_AXM25_DOE/TY_AXM25_DOE/bin/Debug/Keyence.AutoID.SDK.dll
        new file:   TY_AXM25_DOE/TY_AXM25_DOE/bin/Debug/MathNet.Numerics.dll
        new file:   TY_AXM25_DOE/TY_AXM25_DOE/bin/Debug/MtdAlignment.dll
        new file:   TY_AXM25_DOE/TY_AXM25_DOE/bin/Debug/MtdAlignment.dll.config
        new file:   TY_AXM25_DOE/TY_AXM25_DOE/bin/Debug/MtdCV.dll
        new file:   TY_AXM25_DOE/TY_AXM25_DOE/bin/Debug/MtdCV.dll.config
        new file:   TY_AXM25_DOE/TY_AXM25_DOE/bin/Debug/MtdComponent.dll
        new file:   TY_AXM25_DOE/TY_AXM25_DOE/bin/Debug/MtdFramework.dll
        new file:   TY_AXM25_DOE/TY_AXM25_DOE/bin/Debug/MtdFramework.dll.config
        new file:   TY_AXM25_DOE/TY_AXM25_DOE/bin/Debug/MtdLibrary.dll
        new file:   TY_AXM25_DOE/TY_AXM25_DOE/bin/Debug/MtdLibrary.dll.config
        new file:   TY_AXM25_DOE/TY_AXM25_DOE/bin/Debug/MtdStateMachine.dll
        new file:   TY_AXM25_DOE/TY_AXM25_DOE/bin/Debug/MtdStateMachine.dll.config
        new file:   TY_AXM25_DOE/TY_AXM25_DOE/bin/Debug/MvCameraControl.Net.dll
        new file:   TY_AXM25_DOE/TY_AXM25_DOE/bin/Debug/NationalInstruments.Common.dll
        new file:   TY_AXM25_DOE/TY_AXM25_DOE/bin/Debug/NationalInstruments.Vision.Common.dll
        new file:   TY_AXM25_DOE/TY_AXM25_DOE/bin/Debug/NationalInstruments.Vision.dll
        new file:   TY_AXM25_DOE/TY_AXM25_DOE/bin/Debug/PylonC.NET.dll
        new file:   TY_AXM25_DOE/TY_AXM25_DOE/bin/Debug/PylonC.NETSupportLibrary.dll
        new file:   TY_AXM25_DOE/TY_AXM25_DOE/bin/Debug/RobotMath.dll
        new file:   TY_AXM25_DOE/TY_AXM25_DOE/bin/Debug/RobotUiLibrary.dll
        new file:   TY_AXM25_DOE/TY_AXM25_DOE/bin/Debug/TY_AXM25_DOE.exe.config
        new file:   TY_AXM25_DOE/TY_AXM25_DOE/bin/Debug/TY_AXM25_DOE.vshost.exe.config
        new file:   TY_AXM25_DOE/TY_AXM25_DOE/bin/Debug/TY_AXM25_DOE.vshost.exe.manifest
        new file:   TY_AXM25_DOE/TY_AXM25_DOE/bin/Debug/VncClientControlCommon.dll
        new file:   TY_AXM25_DOE/TY_AXM25_DOE/bin/Debug/VncClientControlCommonLib.dll
        new file:   TY_AXM25_DOE/TY_AXM25_DOE/bin/Debug/libzbar-cil.dll
        new file:   TY_AXM25_DOE/TY_AXM25_DOE/obj/Debug/.NETFramework,Version=v4.7.2.AssemblyAttributes.cs
        new file:   TY_AXM25_DOE/TY_AXM25_DOE/obj/Debug/AutoProcess.ThreadCommunicationControl.resources
        new file:   TY_AXM25_DOE/TY_AXM25_DOE/obj/Debug/TY_AXM25_DOE.Properties.Resources.resources
        new file:   TY_AXM25_DOE/TY_AXM25_DOE/obj/Debug/TY_AXM25_DOE.Resources.Language.TY_AXM25Form.en-US.resources
        new file:   TY_AXM25_DOE/TY_AXM25_DOE/obj/Debug/TY_AXM25_DOE.Resources.Language.TY_AXM25Form.zh-TW.resources
        new file:   TY_AXM25_DOE/TY_AXM25_DOE/obj/Debug/TY_AXM25_DOE.TY_AXM25Form.resources
        new file:   TY_AXM25_DOE/TY_AXM25_DOE/obj/Debug/TY_AXM25_DOE.csproj.CopyComplete
        new file:   TY_AXM25_DOE/TY_AXM25_DOE/obj/Debug/TY_AXM25_DOE.csproj.FileListAbsolute.txt
        new file:   TY_AXM25_DOE/TY_AXM25_DOE/obj/Debug/TY_AXM25_DOE.csproj.TY_AXM25_DOE.exe.config
        new file:   TY_AXM25_DOE/TY_AXM25_DOE/obj/Debug/TY_AXM25_DOE.exe.config
        new file:   TY_AXM25_DOE/TY_AXM25_DOE/obj/Debug/TempPE/Resources.Language.TY_AXM25Form.Designer.cs.dll
        new file:   TY_AXM25_DOE/TY_AXM25_DOE/obj/Release/.NETFramework,Version=v4.7.2.AssemblyAttributes.cs
        new file:   TY_AXM25_DOE/TY_AXM25_DOE/obj/Release/build.force
        new file:   TY_AXM25_DOE/packages/MathNet.Numerics.4.1.0/.signature.p7s
        new file:   TY_AXM25_DOE/packages/MathNet.Numerics.4.1.0/MathNet.Numerics.4.1.0.nupkg
        new file:   TY_AXM25_DOE/packages/MathNet.Numerics.4.1.0/lib/net40/MathNet.Numerics.dll
        new file:   TY_AXM25_DOE/packages/MathNet.Numerics.4.1.0/lib/net40/MathNet.Numerics.xml
        new file:   TY_AXM25_DOE/packages/MathNet.Numerics.4.1.0/lib/netstandard1.3/MathNet.Numerics.dll
        new file:   TY_AXM25_DOE/packages/MathNet.Numerics.4.1.0/lib/netstandard1.3/MathNet.Numerics.xml
        new file:   TY_AXM25_DOE/packages/MathNet.Numerics.4.1.0/lib/netstandard2.0/MathNet.Numerics.dll
        new file:   TY_AXM25_DOE/packages/MathNet.Numerics.4.1.0/lib/netstandard2.0/MathNet.Numerics.xml
```