### 1. 專案寫法是否符合SOLID原則？

從您提供的專案結構（tree輸出）來看，這是一個典型的.NET解決方案（solution），包含主應用程式專案（TestCsharpMotion.csproj）和一個共享庫專案（MtdCV.csproj，位於SharedLibraries/mtd-share-lib-mtdcv下）。SOLID原則主要是針對物件導向設計（OOP）的程式碼層級原則，而不是專案檔案結構本身。它們強調類別、介面和模組的設計品質，以提高可維護性、可擴展性和可重用性。然而，專案結構可以間接支持或違反SOLID，因為它影響模組的分離和依賴管理。

基於提供的結構，我無法直接存取您的程式碼（例如類別定義、介面使用或依賴注入），因此我的評估主要是基於結構層級的推斷。以下是對每個SOLID原則的分析：

- **Single Responsibility Principle (SRP, 單一責任原則)**: 
  - 您的結構看起來有初步支持。主專案（TestCsharpMotion）似乎負責應用邏輯（如ArmController.cs、SensorManager.cs、StateMachine.cs），而共享庫（MtdCV）專注於電腦視覺（CV）相關功能（如影像處理、邊緣偵測、OCR等，從資源檔和類別名稱推斷）。這將責任分離到不同專案，避免主專案變成「神類」（God Class）。然而，如果主專案直接緊耦合到MtdCV的內部實現（而不透過介面），或MtdCV內的類別承擔多重責任（如同時處理UI和邏輯），則可能違反SRP。建議檢查MtdCV內的類別是否每個只做一件事。

- **Open-Closed Principle (OCP, 開閉原則)**: 
  - 結構上，使用共享庫有助於OCP，因為您可以擴展MtdCV的功能而不修改主專案（例如新增影像處理演算法）。bin和obj下的輸出顯示有資源檔和DLL，這暗示MtdCV是可重用的模組。但如果主專案硬編碼依賴MtdCV的具體類別（而非抽象介面），擴展時可能需要修改既有程式碼，違反OCP。從名稱看，MtdCV有許多Form和UI資源（如CcdBasicFunctionUI.resx），如果這些UI元件與核心邏輯混合，可能不易擴展。

- **Liskov Substitution Principle (LSP, 里氏替換原則)**: 
  - 這原則關於繼承和子類別的可替換性。結構中沒有明顯的繼承樹可見，但如果MtdCV內有基類（如BasicFunctions下的元件）和衍生類，需確保子類不違反基類的行為契約。您的結構分離了共享庫，這有助於模組化，但需檢查程式碼中是否有不當繼承（例如UI類別繼承自邏輯類別）。

- **Interface Segregation Principle (ISP, 介面隔離原則)**: 
  - 結構支持這一點，因為共享庫可以暴露細粒度的介面給主專案使用，而非一個大介面。從類別名稱看（如AutoInitialCCD.cs、ImgProcessEdgeBasic_Circle.resources），似乎有專門的介面或類別處理特定CV任務，這是好的。但如果MtdCV暴露一個「萬能」介面包含所有功能，主專案可能被迫依賴不必要的部分，違反ISP。

- **Dependency Inversion Principle (DIP, 依賴倒置原則)**: 
  - 這是結構最能支持的點。主專案依賴共享庫（從輸出看，有TestCsharpMotion.SharedLibraries...資源），這符合高層模組依賴抽象而非實現。如果您使用依賴注入（DI）框架（如.NET的內建DI）來注入MtdCV的介面，這會很好。但如果主專案直接new MtdCV的具體類別，則違反DIP。bin下的DLL（如TestCsharpMotion.dll引用MtdCV相關）暗示有專案引用，這是標準做法，但需確認是否有抽象層。

**總結評估**：
- **整體符合度**：中等偏上。您的結構採用多專案設計（應用 + 共享庫），這支持模組化和責任分離，有利於SOLID。但SOLID的真正符合取決於程式碼實現，例如是否使用介面、避免緊耦合、正確繼承等。從結構看，沒有明顯違反（如所有東西塞在單一專案），但潛在問題包括：UI資源混在邏輯專案（MtdCV有許多.resx檔，可能違反SRP，如果UI和核心邏輯未分離）；舊版.NET框架痕跡（如.NETFramework AssemblyAttributes.cs，可能表示遷移不完整）。
- **建議改進**：
  - 分離UI和核心邏輯：將MtdCV的UI部分移到另一個專案（如MtdCV.UI），讓核心為純類別庫。
  - 引入介面：在MtdCV暴露介面，讓主專案依賴抽象。
  - 使用DI：確保主專案透過構造函數注入依賴。
  - 檢查程式碼：運行靜態分析工具如SonarQube或Roslyn分析器，檢查SOLID違規。
  - 如果這是舊專案（從.net5.0和v4.7.2痕跡看），考慮升級到.NET 8+，以利用現代DI和模組化功能。

如果您能提供特定類別的程式碼片段，我可以更精確分析。

### 2. 建置時是否會連同小專案一起建置？

從您的結構看，主解決方案檔是根目錄的TestCsharpMotion.sln，而子專案MtdCV有自己的MtdCV.sln（在SharedLibraries/mtd-share-lib-mtdcv下）。這表示MtdCV原本可能是獨立解決方案，但現在巢狀在主專案下。關鍵在於主.sln是否「引用」了MtdCV.csproj作為專案引用（project reference）。

- **預設行為**：
  - 如果您在Visual Studio中開啟根TestCsharpMotion.sln，並且.sln檔內部有條目引用MtdCV.csproj（例如透過「加入現有專案」），那麼當您按下「建置解決方案」（Build Solution）或使用MSBuild建置TestCsharpMotion.sln時，它會自動建置所有引用的專案，包括MtdCV。這是.NET解決方案的標準機制：建置會依依賴順序（dependency order）執行，先建置共享庫，再建置主專案。
  - 從您的tree輸出看，bin和obj下有MtdCV相關的輸出（如MtdCV.dll、MtdCV.pdb、資源檔），這強烈暗示主建置已經包含MtdCV（因為主bin有Basler.Pylon.dll等，但obj有MtdCV資源）。此外，主專案的輸出有"TestCsharpMotion.SharedLibraries.mtd_share_lib_mtdcv..."，表示有引用。

- **確認方式**：
  - 開啟TestCsharpMotion.sln檔（純文字檔），檢查是否有像`Project("{FAE04EC0-301F-11D3-BF4B-00C04F79EFBC}") = "MtdCV", "SharedLibraries\mtd-share-lib-mtdcv\MtdCV.csproj", "{GUID}"`這樣的條目。如果有，則會一起建置。
  - 在Visual Studio中，檢查解決方案總管（Solution Explorer）：如果MtdCV顯示為子專案，則是的。
  - 使用MSBuild命令：運行`msbuild TestCsharpMotion.sln /t:Build`（在根目錄），觀察輸出是否包含MtdCV的建置訊息。

- **如果不會一起建置**：
  - 如果主.sln未引用MtdCV.csproj（例如MtdCV是獨立.sln），則按下主專案的「建置」只建置TestCsharpMotion，不會自動建置MtdCV。您需要手動建置MtdCV，或將其DLL手動複製到主bin。
  - 但從結構看，這不太可能，因為輸出混合了MtdCV檔案。

- **潛在問題與建議**：
  - 如果有建置錯誤（如依賴缺失），檢查.csproj檔的`<ProjectReference>`標籤是否指向MtdCV.csproj。
  - 巢狀.sln可能造成混亂；建議合併成單一.sln，只保留TestCsharpMotion.sln，並移除MtdCV.sln。
  - 使用`msbuild /t:Rebuild`強制重新建置所有，以測試。
  - 如果是x64/Debug配置，從tree看已經有輸出，所以很可能一起建置。

如果您提供.sln或.csproj檔內容，我可以更準確確認。