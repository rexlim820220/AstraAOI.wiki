感謝您提供 `AstraAOI` 和 `TY_AXM25_DOE` 兩個專案的目錄結構。以下我將比較這兩個專案的架構，聚焦於「如何進入主程序」以及「專案如何維護/擴充」這兩個面向，並根據 `AstraAOI` 目前的問題（無法成功建置）提出調整建議，使其更接近 `TY_AXM25_DOE` 的成功架構，同時提升可維護性和擴充性。

---

### 1. 比較專案結構

#### **AstraAOI 專案結構**
- **根目錄**：`D:\astra_aoi`
  - 方案檔案：`AstraAOI.sln`
  - 主專案：`AstraAOI/AstraAOI.csproj`（包含 `Program.cs`）
  - 子模組（各有自己的 `.csproj`）：
    - `AutoProcessIntegration`
    - `CameraControl`
    - `Classification`
    - `DefectDetection`
    - `ImageProcessing`
    - `Logging`
    - `Resources`
    - `Tests`（包含 `Tests.csproj` 和 `TestProject.csproj`，測試檔案如 `BaslerAdapterTests.cs`）
  - 其他檔案：`.gitignore`、`.gitlab-ci.yml`、`global.json`、`README.md`

- **特點**：
  - 高度模組化，每個功能模組（如 `CameraControl`、`ImageProcessing`）都是一個獨立的專案（`.csproj`）。
  - 測試專案（`Tests`）包含兩個 `.csproj`（`Tests.csproj` 和 `TestProject.csproj`），可能導致結構混亂。
  - 主程序入口：`AstraAOI/Program.cs`（推測為應用程式入口點）。
  - 問題：無法建置，錯誤指向 `FactAttribute`（xUnit 測試框架相關）及可能的 DLL 路徑問題（例如 `Basler.Pylon.dll`）。

#### **TY_AXM25_DOE 專案結構**
- **根目錄**：`D:\TY_AXM25_DOE`
  - 方案檔案：`TY_AXM25_DOE.sln`
  - 主專案：`TY_AXM25_DOE/TY_AXM25_DOE.csproj`
    - 包含主程式檔案：`Program.cs`、`TY_AXM25Form.cs`（UI 相關）、`AXM25Machine.cs`
    - 子模組（非獨立專案，而是資料夾）：
      - `AutoProcess`（包含 `ThreadCommunicationControl.cs`、`StateMachine` 等）
      - `IO`（包含 `MachineComponent.cs`、`MachineConfig`）
      - `Properties`（資源和設定）
      - `Resources/Language`（多語言支援）
  - 其他檔案：`.gitignore`、`.gitlab-ci.yml`、`README.md`、`packages`（NuGet 套件快取）
  - 輸出目錄：`bin/Debug`（包含大量外部 DLL，如 `Basler.Pylon.dll`、`MathNet.Numerics.dll` 等）

- **特點**：
  - 單一專案結構，所有功能模組（如 `AutoProcess`、`IO`）以資料夾形式組織在 `TY_AXM25_DOE.csproj` 內，沒有獨立的子專案。
  - 支援 Windows Forms（`TY_AXM25Form.cs` 和 `.resx` 檔案），推測為 GUI 應用程式。
  - 包含大量外部 DLL，表明依賴多個第三方庫（例如 Basler、MathNet、NationalInstruments 等）。
  - 包含日誌和測試結果（`RawData`、`Log`、`TestResult`），顯示專案有完整的日誌和測試記錄機制。
  - 主程序入口：`Program.cs`（標準 .NET 應用程式入口，可能啟動 `TY_AXM25Form`）。
  - 成功建置：表明結構和依賴配置正確。

---

### 2. 如何進入主程序

#### **AstraAOI 主程序入口**
- **入口點**：`AstraAOI/Program.cs`
  - 推測 `Program.cs` 包含標準的 .NET 主程序入口，例如：
    ```csharp
    static void Main(string[] args)
    {
        // 初始化應用程式或啟動主要邏輯
    }
    ```
  - 由於 `AstraAOI` 有多個子專案（`AutoProcessIntegration`、`CameraControl` 等），主程序可能負責初始化這些模組並協調它們的執行。
  - **問題**：
    - 由於建置失敗（例如 `FactAttribute` 錯誤和可能的 DLL 路徑問題），主程序可能無法正常執行。
    - 多專案結構可能導致依賴管理複雜，特別是如果子專案間的引用（`ProjectReference`）或外部 DLL（如 `Basler.Pylon.dll`）配置錯誤。

#### **TY_AXM25_DOE 主程序入口**
- **入口點**：`TY_AXM25_DOE/Program.cs`
  - 這是一個標準的 .NET 應用程式入口，可能如下：
    ```csharp
    using System;
    using System.Windows.Forms;

    static class Program
    {
        [STAThread]
        static void Main()
        {
            Application.EnableVisualStyles();
            Application.SetCompatibleTextRenderingDefault(false);
            Application.Run(new TY_AXM25Form());
        }
    }
    ```
  - 主程序啟動 Windows Forms 應用程式（`TY_AXM25Form`），提供圖形化介面。
  - 模組（如 `AutoProcess`、`IO`）以資料夾形式組織，直接包含在主專案中，減少了跨專案的依賴管理。
  - **優勢**：
    - 單一專案結構簡化了建置流程，減少了依賴衝突。
    - 所有功能模組都在同一專案內，易於調試和執行。
    - 外部 DLL（如 `Basler.Pylon.dll`）集中管理於 `bin/Debug`，並在 `.csproj` 中正確引用。

#### **比較與建議**
- **AstraAOI 的問題**：
  - 多專案結構導致依賴管理複雜，特別是測試專案（`Tests`）的配置問題（例如缺少 xUnit 套件）。
  - `Program.cs` 的具體功能不清晰，可能未正確初始化子模組。
- **TY_AXM25_DOE 的優勢**：
  - 單一專案結構，模組以資料夾形式組織，減少了跨專案的依賴問題。
  - 主程序明確啟動 GUI（Windows Forms），易於理解和維護。
- **建議調整 AstraAOI**：
  1. **簡化專案結構**：
     - 考慮將 `AutoProcessIntegration`、`CameraControl` 等子專案合併到 `AstraAOI.csproj` 中，改用資料夾組織（如 `TY_AXM25_DOE` 的 `AutoProcess` 和 `IO`）。
     - 示例結構：
       ```
       D:\astra_aoi\AstraAOI
       │ AstraAOI.csproj
       │ Program.cs
       ├─AutoProcessIntegration
       │   Class1.cs
       ├─CameraControl
       │   BaslerAdapter.cs
       │   ICameraController.cs
       ├─Classification
       │   Class1.cs
       ├─DefectDetection
       │   Class1.cs
       ├─ImageProcessing
       │   Class1.cs
       ├─Logging
       │   Class1.cs
       ├─Resources
       │   Class1.cs
       └─Tests
           BaslerAdapterTests.cs
           UnitTest1.cs
       ```
     - 更新 `AstraAOI.csproj`，移除對子專案的 `<ProjectReference>`，直接包含所有 `.cs` 檔案：
       ```xml
       <ItemGroup>
         <Compile Include="AutoProcessIntegration\*.cs" />
         <Compile Include="CameraControl\*.cs" />
         <Compile Include="Classification\*.cs" />
         <Compile Include="DefectDetection\*.cs" />
         <Compile Include="ImageProcessing\*.cs" />
         <Compile Include="Logging\*.cs" />
         <Compile Include="Resources\*.cs" />
       </ItemGroup>
       ```
  2. **明確主程序入口**：
     - 檢查 `Program.cs` 是否正確初始化應用程式。如果需要 GUI，考慮模仿 `TY_AXM25_DOE`，使用 Windows Forms 或其他 UI 框架（例如 WPF）。
     - 示例：
       ```csharp
       using System;
       using System.Windows.Forms;

       namespace AstraAOI
       {
           static class Program
           {
               [STAThread]
               static void Main()
               {
                   Application.EnableVisualStyles();
                   Application.SetCompatibleTextRenderingDefault(false);
                   Application.Run(new MainForm()); // 假設有一個 MainForm
               }
           }
       }
       ```
  3. **獨立測試專案**：
     - 保留 `Tests` 作為獨立測試專案（`AstraAOI.Tests.csproj`），移除 `TestProject.csproj` 以避免混淆。
     - 確保測試專案正確引用 xUnit 和主專案：
       ```xml
       <ItemGroup>
         <PackageReference Include="xunit" Version="2.9.0" />
         <PackageReference Include="xunit.runner.visualstudio" Version="2.9.0" />
         <PackageReference Include="Microsoft.NET.Test.Sdk" Version="17.10.0" />
         <ProjectReference Include="..\AstraAOI.csproj" />
       </ItemGroup>
       ```

---

### 3. 專案如何維護/擴充

#### **AstraAOI 的維護與擴充性**
- **現有問題**：
  - **多專案結構複雜**：每個模組（`CameraControl`、`ImageProcessing` 等）都是一個獨立專案，增加了依賴管理的難度（例如 DLL 引用、NuGet 套件）。
  - **測試專案混亂**：`Tests` 資料夾包含兩個 `.csproj`（`Tests.csproj` 和 `TestProject.csproj`），可能導致建置和測試執行問題。
  - **依賴問題**：如 `Basler.Pylon.dll` 路徑錯誤或 xUnit 套件缺失，導致建置失敗。
  - **缺乏日誌/資源管理**：未見類似 `TY_AXM25_DOE` 的日誌（`RawData`、`Log`）或多語言支援（`Resources/Language`），可能影響長期維護。

- **擴充性挑戰**：
  - 添加新功能模組需要新建 `.csproj` 並配置依賴，增加了工作量。
  - 測試覆蓋不清晰，`BaslerAdapterTests.cs` 的錯誤表明測試框架未正確配置。

#### **TY_AXM25_DOE 的維護與擴充性**
- **優勢**：
  - **單一專案結構**：所有功能模組（`AutoProcess`、`IO` 等）以資料夾形式組織，減少了跨專案依賴的複雜性。
  - **集中化的依賴管理**：所有 DLL（`Basler.Pylon.dll`、`MathNet.Numerics.dll` 等）集中在 `bin/Debug`，並在 `.csproj` 中明確引用。
  - **日誌與資源管理**：包含 `RawData`、`Log` 和 `TestResult` 資料夾，支援日誌記錄和測試結果追蹤，方便長期維護。
  - **多語言支援**：`Resources/Language` 和 `.resx` 檔案支援多語言，增強了國際化能力。
  - **Windows Forms 架構**：GUI 提供直觀的用戶交互，易於擴充新功能（例如新增表單或控制項）。

- **擴充性**：
  - 添加新功能只需在主專案中新增資料夾和檔案（例如在 `AutoProcess` 中新增狀態機）。
  - 外部 DLL 管理清晰，易於升級或替換第三方庫。
  - 日誌和測試結果資料夾結構化，方便追蹤問題和擴充測試案例。

#### **建議調整 AstraAOI**
1. **簡化為單一專案結構**：
   - 將所有子專案（`AutoProcessIntegration`、`CameraControl` 等）合併到 `AstraAOI.csproj`，改用資料夾組織，類似 `TY_AXM25_DOE`。
   - 優點：
     - 減少依賴管理的複雜性。
     - 降低建置失敗的風險（例如 DLL 路徑錯誤）。
     - 便於維護和添加新模組（只需新增資料夾和檔案）。
   - 步驟：
     - 將子專案的 `.cs` 檔案移動到 `AstraAOI` 資料夾下的對應子資料夾。
     - 更新 `AstraAOI.csproj`，移除 `<ProjectReference>`，改為直接包含檔案：
       ```xml
       <ItemGroup>
         <Compile Include="AutoProcessIntegration\*.cs" />
         <Compile Include="CameraControl\*.cs" />
         <!-- 其他模組 -->
       </ItemGroup>
       ```
     - 將外部 DLL（如 `Basler.Pylon.dll`）複製到專案資料夾（例如 `AstraAOI/lib`），並更新引用：
       ```xml
       <ItemGroup>
         <Reference Include="Basler.Pylon">
           <HintPath>lib\Basler.Pylon.dll</HintPath>
         </Reference>
       </ItemGroup>
       ```

2. **增強日誌與資源管理**：
   - 模仿 `TY_AXM25_DOE`，新增 `Log` 和 `RawData` 資料夾，用於儲存運行日誌和測試結果。
   - 示例結構：
     ```
     D:\astra_aoi\AstraAOI
     ├─Log
     ├─RawData
     └─TestResult
     ```
   - 在 `Logging` 模組中實現日誌功能（例如使用 `Serilog` 或 `NLog`），確保記錄應用程式運行和錯誤資訊。

3. **改進測試專案**：
   - 合併 `Tests.csproj` 和 `TestProject.csproj` 為單一測試專案（例如 `AstraAOI.Tests.csproj`）。
   - 確保測試專案正確引用 xUnit 和主專案：
     ```xml
     <Project Sdk="Microsoft.NET.Sdk">
       <PropertyGroup>
         <TargetFramework>net8.0</TargetFramework>
         <IsTestProject>true</IsTestProject>
       </PropertyGroup>
       <ItemGroup>
         <PackageReference Include="xunit" Version="2.9.0" />
         <PackageReference Include="xunit.runner.visualstudio" Version="2.9.0" />
         <PackageReference Include="Microsoft.NET.Test.Sdk" Version="17.10.0" />
         <ProjectReference Include="..\AstraAOI.csproj" />
       </ItemGroup>
     </Project>
     ```
   - 修正 `BaslerAdapterTests.cs`，確保包含 `using Xunit;` 和正確的 `[Fact]` 屬性：
     ```csharp
     using Xunit;

     public class BaslerAdapterTests
     {
         [Fact]
         public void TestBaslerAdapter()
         {
             // 測試程式碼
         }
     }
     ```

4. **支援多語言（可選）**：
   - 如果需要國際化，新增 `Resources/Language` 資料夾，模仿 `TY_AXM25_DOE` 的 `.resx` 檔案結構（例如 `MainForm.zh-TW.resx`）。

5. **依賴管理**：
   - 將所有外部 DLL（例如 `Basler.Pylon.dll`）集中到 `AstraAOI/lib` 資料夾，並在 `.csproj` 中使用相對路徑引用。
   - 考慮使用 NuGet 套件管理第三方庫（例如 `MathNet.Numerics`），減少手動管理 DLL 的風險：
     ```
     dotnet add package MathNet.Numerics
     ```

6. **建置與測試流程**：
   - 在 `D:\astra_aoi\AstraAOI` 中執行以下命令，確保建置成功：
     ```
     dotnet restore
     dotnet build
     dotnet test ..\Tests\AstraAOI.Tests.csproj
     ```
   - 在 `.gitlab-ci.yml` 中配置自動化建置和測試流程，模仿 `TY_AXM25_DOE` 的 CI/CD 設置。

---

### 4. 具體調整步驟

1. **合併子專案**：
   - 將 `AutoProcessIntegration`、`CameraControl` 等子專案的 `.cs` 檔案移動到 `D:\astra_aoi\AstraAOI` 下的對應資料夾。
   - 更新 `AstraAOI.csproj`，移除 `<ProjectReference>`，直接包含所有 `.cs` 檔案。
   - 刪除子專案的 `.csproj` 檔案（例如 `AutoProcessIntegration.csproj`）。

2. **修正測試專案**：
   - 合併 `Tests.csproj` 和 `TestProject.csproj` 為單一 `AstraAOI.Tests.csproj`。
   - 確保測試專案引用 xUnit 套件並包含 `using Xunit;`。
   - 將 `BaslerAdapterTests.cs` 和 `UnitTest1.cs` 移到 `D:\astra_aoi\AstraAOI\Tests`。

3. **配置外部 DLL**：
   - 將 `Basler.Pylon.dll` 等外部 DLL 複製到 `AstraAOI/lib`。
   - 更新 `AstraAOI.csproj` 和 `AstraAOI.Tests.csproj` 的 DLL 引用：
     ```xml
     <ItemGroup>
       <Reference Include="Basler.Pylon">
         <HintPath>lib\Basler.Pylon.dll</HintPath>
       </Reference>
     </ItemGroup>
     ```

4. **新增日誌功能**：
   - 在 `Logging` 模組中實現日誌記錄（例如使用 `Serilog`）：
     ```
     dotnet add package Serilog
     dotnet add package Serilog.Sinks.File
     ```
   - 配置日誌輸出到 `Log` 資料夾：
     ```csharp
     using Serilog;

     Log.Logger = new LoggerConfiguration()
         .WriteTo.File("Log\\log-.txt", rollingInterval: RollingInterval.Day)
         .CreateLogger();
     ```

5. **驗證建置**：
   - 執行以下命令，檢查建置是否成功：
     ```
     dotnet restore
     dotnet build
     dotnet test D:\astra_aoi\AstraAOI\Tests\AstraAOI.Tests.csproj
     ```

---

### 5. 結論

- **如何進入主程序**：
  - `AstraAOI` 的 `Program.cs` 應明確定義應用程式入口，建議模仿 `TY_AXM25_DOE` 的 Windows Forms 結構（如果需要 GUI）或明確初始化各模組。
  - 簡化為單一專案結構，減少依賴問題，提升建置成功率。

- **專案維護/擴充**：
  - 採用 `TY_AXM25_DOE` 的單一專案 + 資料夾結構，簡化依賴管理。
  - 建立獨立的測試專案，確保 xUnit 配置正確。
  - 新增日誌和資源管理，增強長期維護性。
  - 使用 NuGet 管理第三方庫，減少手動 DLL 管理的風險。

- **下步驟**：
  - 請確認是否需要 GUI（例如 Windows Forms 或 WPF）。如果需要，我可以提供更詳細的 `Program.cs` 和表單程式碼範例。
  - 提供 `AstraAOI.csproj` 和 `BaslerAdapterTests.cs` 的內容，我可以幫您進一步修正依賴和測試配置。
  - 如果仍有建置錯誤，請分享完整的錯誤訊息（例如 `dotnet build` 或 Visual Studio 輸出視窗）。

<img width="1152" height="265" alt="{3D87723D-B516-447C-A86F-B0A967A4DBCE}" src="https://github.com/user-attachments/assets/f900097d-f8f2-46df-96d6-02841387f3b0" />

# ThirdParty 資料夾的建置位置與引用方式

你現在的專案是以解決方案為根目錄，底下有主目錄 AstraAOI 與多個 class library。為了讓多個模組都能共用同一份外部 DLL，我建議你把 ThirdParty 放在「解決方案根目錄」與 .sln 同層級。這樣路徑清楚、可被所有子專案引用，未來也好維護與替換。

---

## 建議的位置與結構

```
D:.
│  .gitignore
│  .gitlab-ci.yml
│  AstraAOI.sln
│  global.json
│  README.md
│
├─ThirdParty
│  └─Basler
│      ├─x64
│      │  ├─Basler.Pylon.dll
│      │  ├─PylonC.dll
│      │  ├─PylonC.NET.dll
│      │  └─PylonC.NETSupportLibrary.dll
│      └─notes.txt   # 紀錄來源、版本、取得日期
│
└─AstraAOI
   ...（你的現有結構）
```

- **理由:**  
  - **共用性:** 所有子專案都能用相對路徑引用，避免重複拷貝。  
  - **清晰度:** 外部依賴與原始碼分離，替換/升級時風險小。  
  - **可擴充:** 未來可在 ThirdParty 下增其他廠商（e.g., OpenCV, NI, Keyence）。

---

## 在 AstraAOI.csproj 中的引用設定

你的主程式目前在 D:\astra_aoi\AstraAOI\AstraAOI.csproj。從該路徑回到根目錄需要「..」，因此引用路徑如下：

```xml
<ItemGroup>
  <Reference Include="Basler.Pylon">
    <HintPath>..\ThirdParty\Basler\x64\Basler.Pylon.dll</HintPath>
    <Private>true</Private> <!-- CopyLocal: 複製到輸出資料夾 -->
  </Reference>
</ItemGroup>
```

- **HintPath:** 指向解決方案根的 ThirdParty。  
- **Private:** 確保建置時 DLL 會被複製到 bin\… 旁。

---

## 複製原生依賴到輸出目錄

Basler.Pylon.dll 在執行時還需要原生相依（PylonC.dll 等）與 EXE 同目錄。最簡單做法是把它們標成 Content 並複製到輸出：

```xml
<ItemGroup>
  <None Include="..\ThirdParty\Basler\x64\PylonC.dll">
    <Link>PylonC.dll</Link>
    <CopyToOutputDirectory>PreserveNewest</CopyToOutputDirectory>
  </None>
  <None Include="..\ThirdParty\Basler\x64\PylonC.NET.dll">
    <Link>PylonC.NET.dll</Link>
    <CopyToOutputDirectory>PreserveNewest</CopyToOutputDirectory>
  </None>
  <None Include="..\ThirdParty\Basler\x64\PylonC.NETSupportLibrary.dll">
    <Link>PylonC.NETSupportLibrary.dll</Link>
    <CopyToOutputDirectory>PreserveNewest</CopyToOutputDirectory>
  </None>
</ItemGroup>
```

- **Link:** 讓它們在專案中顯示為根檔案，實體仍在 ThirdParty。  
- **CopyToOutputDirectory:** 確保執行時找得到原生 DLL。

如有其他需要（GenTL、DirectShow/TWAIN），同樣加入。

---

## 如果你偏好放在 AstraAOI 底下

也可以放在 AstraAOI/ThirdParty，結構如下：

```
D:\astra_aoi\AstraAOI\ThirdParty\Basler\x64\...
```

此時 HintPath 改為：

```xml
<HintPath>ThirdParty\Basler\x64\Basler.Pylon.dll</HintPath>
```

- **優點:** 掛靠主程式資料夾，打包容易。  
- **缺點:** 其他 class library 若需直接引用，路徑就不一致，維護成本高。  
- 因你是多專案架構，我仍建議「解決方案根目錄」放置。

---

## .gitignore 與版本標註

- **是否納入版本控制：**
  - 若你的 CI/CD 或同事環境也缺官方 SDK，建議「暫時納入」以確保可建置。
  - 未來改回官方安裝後，再移除 ThirdParty 並改用系統路徑。
- **.gitignore 建議：**
  - 不要忽略 ThirdParty（暫時），但可忽略大型未用的套件或壓縮檔。
- **notes.txt 建議內容：**
  - 來源專案路徑、檔案版本、Hash（確保一致性）、取得日期、相依清單。

---

## 對其他子專案的引用策略

- **原則:** 只有需要直接呼叫 Basler API 的專案才引用 DLL。  
- **建議:** 由 CameraControl 模組（或主程式）統一持有對 Basler 的引用，其他模組透過介面 ICameraController 解耦，避免擴散相依。

---

## 常見陷阱與檢查

- **平台目標:** 專案設定成 x64，避免 Any CPU 導致找不到原生 DLL。  
- **PATH 汙染:** 不依賴系統 PATH，全部以「複製到輸出」保證本地可執行。  
- **版本不一致:** 所有 Basler DLL 應成套，混用不同專案來源易出現 DllNotFoundException 或 EntryPointNotFoundException。  
- **CI 上的路徑:** 在 CI 中同樣會有 ThirdParty，因此不需要額外安裝 Basler。

---

## 建立資料夾與拷貝的快速指令

```powershell
# 在解決方案根目錄執行
cd D:\astra_aoi
mkdir ThirdParty\Basler\x64

# 將找到的 DLL 拷貝到共用資料夾（請選一組來源，保持一致）
copy "D:\TY_AXM25_DOE\TY_AXM25_DOE\bin\Debug\Basler.Pylon.dll" ".\ThirdParty\Basler\x64\"
copy "D:\TY_AXM25_DOE\TY_AXM25_DOE\bin\Debug\PylonC*.dll" ".\ThirdParty\Basler\x64\"
```

---

## 建議的 Git commit 訊息

```plaintext
chore(third-party): add Basler runtime DLLs under solution-level ThirdParty with consistent references

- Added ThirdParty/Basler/x64 with Basler.Pylon and native dependencies
- Updated AstraAOI.csproj to reference HintPath and copy native DLLs
- Documented source and version in ThirdParty/Basler/notes.txt
```

---

非常清楚，和碩。你現在的架構已經具備乾淨的入口點與 GUI 注入流程，我們要在此基礎上擴充：

1. ✅ 加入 Epson RC+ 的機器手臂控制模組（抽象化）
2. ✅ 建立 AOI 流程的狀態機模組（可擴充、可測試）
3. ✅ 在 `Startup.cs` 中注入相機與機器手臂模組，並傳入 GUI
4. ✅ 保持架構的可擴充性（未來 DI、Logging、Mock 測試）

---

## 🧱 建議的目錄結構擴充

```plaintext
AstraAOI/
├── Program.cs
├── Startup.cs
├── ErrorHandler.cs
├── CameraControl/
│   ├── ICameraController.cs
│   └── BaslerAdapter.cs
├── RobotControl/
│   ├── IRobotController.cs
│   └── EpsonRobotAdapter.cs
├── StateMachine/
│   ├── IAoiStateMachine.cs
│   └── AoiStateMachine.cs
├── UI/
│   └── MainForm.cs
```

---

## ✅ 1. RobotControl 抽象化（Epson RC+）

```csharp
// RobotControl/IRobotController.cs
namespace AstraAOI.RobotControl
{
    public interface IRobotController
    {
        void Connect();
        void MoveTo(string pointId);
        void Reset();
        bool IsConnected { get; }
    }
}
```

```csharp
// RobotControl/EpsonRobotAdapter.cs
using System;

namespace AstraAOI.RobotControl
{
    public class EpsonRobotAdapter : IRobotController
    {
        public bool IsConnected { get; private set; }

        public void Connect()
        {
            // 模擬 Epson RC+ 連線
            IsConnected = true;
        }

        public void MoveTo(string pointId)
        {
            if (!IsConnected)
                throw new InvalidOperationException("Robot not connected.");

            Console.WriteLine($"[Robot] Moving to point: {pointId}");
        }

        public void Reset()
        {
            Console.WriteLine("[Robot] Resetting position.");
        }
    }
}
```

---

## ✅ 2. AOI 狀態機模組

```csharp
// StateMachine/IAoiStateMachine.cs
namespace AstraAOI.StateMachine
{
    public interface IAoiStateMachine
    {
        void RunCycle();
    }
}
```

```csharp
// StateMachine/AoiStateMachine.cs
using AstraAOI.CameraControl;
using AstraAOI.RobotControl;

namespace AstraAOI.StateMachine
{
    public class AoiStateMachine : IAoiStateMachine
    {
        private readonly ICameraController _camera;
        private readonly IRobotController _robot;

        public AoiStateMachine(ICameraController camera, IRobotController robot)
        {
            _camera = camera;
            _robot = robot;
        }

        public void RunCycle()
        {
            Console.WriteLine("[AOI] Initializing...");
            _robot.MoveTo("CheckPoint");
            Console.WriteLine("[AOI] Checking...");
            _robot.MoveTo("CapturePoint");
            var image = _camera.GrabOne();
            Console.WriteLine($"[AOI] Captured image: {image.Width}x{image.Height}");
            _robot.Reset();
            Console.WriteLine("[AOI] Cycle complete.");
        }
    }
}
```

---

## ✅ 3. Startup.cs 擴充注入流程

```csharp
using System.Windows.Forms;
using AstraAOI.CameraControl;
using AstraAOI.RobotControl;
using AstraAOI.StateMachine;
using AstraAOI.UI;

namespace AstraAOI
{
    public static class Startup
    {
        public static void Launch()
        {
            Application.EnableVisualStyles();
            Application.SetCompatibleTextRenderingDefault(false);

            var camera = new BaslerAdapter();
            var robot = new EpsonRobotAdapter();
            var stateMachine = new AoiStateMachine(camera, robot);

            camera.Open();
            robot.Connect();

            var mainForm = new MainForm(camera, robot, stateMachine);
            Application.Run(mainForm);

            camera.Close();
        }
    }
}
```

---

## ✅ 4. MainForm.cs 接收新模組（簡化版）

```csharp
public partial class MainForm : Form
{
    private readonly ICameraController _camera;
    private readonly IRobotController _robot;
    private readonly IAoiStateMachine _stateMachine;

    public MainForm(ICameraController camera, IRobotController robot, IAoiStateMachine stateMachine)
    {
        _camera = camera;
        _robot = robot;
        _stateMachine = stateMachine;
        InitializeComponent();
    }

    private void btnRunCycle_Click(object sender, EventArgs e)
    {
        _stateMachine.RunCycle();
    }
}
```

---

## 📝 建議的 Git commit 訊息

```plaintext
feat(aoi): integrate robot control and AOI state machine into startup and UI

- Added EpsonRobotAdapter for RC+ simulation
- Created IAoiStateMachine and AoiStateMachine for AOI workflow
- Extended Startup.cs to inject camera, robot, and state machine
- Updated MainForm to trigger AOI cycle via UI
```

---

如果你想，我可以幫你補一份 `AOIWorkflow.md`，記錄狀態機流程圖、點位命名規則、模組責任與測試策略。要不要來一份？