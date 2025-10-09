以下是一個使用 Markdown 語言撰寫的 Merge Request (MR) 描述範本，針對你將清理後的專案檔案（透過更新 `.gitignore` 和移除不必要檔案）合併回 `master` 分支的場景。這個描述清晰說明了變更內容、目的、影響，以及後續建置的注意事項，符合 Git 工作流程的最佳實踐。內容考慮到專案的高耦合度問題，並針對 DLL 缺失的潛在問題提供指引。

---

## Merge Request: 清理專案檔案並優化 .gitignore 以減少儲存庫冗餘

### 概述
此 Merge Request 將清理 C# 專案中的不必要檔案，更新 `.gitignore` 以防止建置輸出和暫存檔案被追蹤，並確保儲存庫結構更乾淨。同時，針對外部 DLL 依賴的缺失問題，提供明確的建置指引，避免克隆後建置失敗。

### 變更內容
- **移除不必要的建置輸出與暫存檔案**：
  - 刪除 `bin/` 和 `obj/` 資料夾中的所有建置產物（如 `.dll`, `.pdb`, `.exe` 等）。
  - 移除 Visual Studio 快取檔案（如 `.vs/`, `.suo`）。
  - 移除其他暫存檔案（如 `*.FileListAbsolute.txt`, `*.CopyComplete`, `build.force`, `TempPE/` 等）。
  - 移除 `RawData/` 中的日誌檔案（`*.log`）、測試檔案（`pingme.txt`, `download.error`, `.nomedia`）。

- **更新 .gitignore**：
  - 添加模式以排除建置輸出和暫存檔案：
    ```gitignore:disable-run
    bin/
    obj/
    *.pdb
    *.vshost.*
    .vs/
    *.suo
    *.FileListAbsolute.txt
    *.CopyComplete
    build.force
    TempPE/
    RawData/*.log
    pingme.txt
    download.error
    .nomedia
    ```
  - 保留外部 DLL 依賴（如 `lib/external/*.dll`），避免它們被忽略：
    ```gitignore
    !lib/*.dll
    !dependencies/*.dll
    ```

- **保留關鍵外部 DLL**：
  - 將必要的第三方 DLL（如 `AdvMotAPI.dll`, `Automation.BDaq.dll`, `Basler.Pylon.dll`, `NationalInstruments.Vision.dll`, `MvCameraControl.Net.dll`, `Keyence.AutoID.SDK.dll`, `MathNet.Numerics.dll`, `AMS.Profile.dll`, `libzbar-cil.dll` 等）移至專用資料夾 `lib/external/`，並確保它們被 Git 追蹤。
  - 這些 DLL 是硬體 SDK 或 NuGet 套件的依賴，必須存在以確保建置成功。

### 變更目的
- **減少儲存庫大小**：移除大量建置產物和暫存檔案，降低儲存庫的冗餘。
- **提高可維護性**：更新 `.gitignore` 防止未來不必要的檔案被提交。
- **確保建置穩定性**：明確記錄外部 DLL 的管理方式，解決克隆後建置失敗的問題（由於缺失硬體 SDK DLL 或 NuGet 套件）。

### 影響
- **對專案功能的影響**：無。所有刪除的檔案均為建置產物或暫存檔案，重新建置專案可自動生成。
- **對建置的影響**：
  - 克隆儲存庫後，需確保外部 DLL 可用，否則建置會因缺失依賴而失敗。
  - 已將關鍵 DLL 移至 `lib/external/`，並確保它們被 Git 追蹤。
  - 對於 NuGet 套件（如 `MathNet.Numerics`, `AMS.Profile`, `libzbar-cil`），需執行 `nuget restore`。
  - 硬體 SDK DLL（如 Advantech, Basler, NI, Hikvision, Keyence）需從官方網站下載，或使用提供的腳本安裝。

### 建置指引
為避免克隆後建置失敗，請按照以下步驟設置環境：
1. **還原 NuGet 套件**：
   ```bash
   nuget restore <solution>.sln
   ```
   或在 Visual Studio 中：Tools > NuGet Package Manager > Restore NuGet Packages。

2. **確保硬體 SDK DLL**：
   - 從以下來源下載並安裝 SDK，將 DLL 複製到 `lib/external/`：
     - **Advantech**（`AdvMotAPI.dll`, `Automation.BDaq.dll`）：從 Advantech DAQNavi 下載。
     - **Basler**（`Basler.Pylon.dll`, `PylonC.NET.dll`）：從 Basler pylon Camera Software Suite 下載。
     - **National Instruments**（`NationalInstruments.Vision.dll` 等）：從 NI Vision Development Module 下載。
     - **Hikvision**（`MvCameraControl.Net.dll`）：從 Hikvision MVS 下載。
     - **Keyence**（`Keyence.AutoID.SDK.dll`）：從 Keyence AutoID Network Navigator 下載。
   - 參考 `README.md` 中的詳細安裝步驟（已更新）。

3. **驗證 .csproj 引用**：
   - 檢查所有 `.csproj` 檔案中的 `<Reference>` 標籤，確保 `HintPath` 指向 `lib/external/` 中的 DLL，例如：
     ```xml
     <Reference Include="AdvMotAPI">
       <HintPath>..\lib\external\AdvMotAPI.dll</HintPath>
     </Reference>
     ```

4. **建置專案**：
   - 在 Visual Studio 中建置，或使用命令：
     ```bash
     msbuild <solution>.sln
     ```

### 測試
- 已在本地克隆儲存庫並成功建置，確認無缺失 DLL 錯誤。
- 所有子專案（`mtd-share-lib-iocontrol`, `mtd-share-lib-mtdcv`, `mtd-share-lib-motorcontrol` 等）均可正常編譯。
- 運行時測試需硬體環境，建議在目標機器上驗證。

### 注意事項
- **版權問題**：已確認提交的 DLL 符合 redistribution 許可（如有疑問，請聯繫硬體供應商）。
- **耦合度問題**：專案耦合度高，未來可考慮使用依賴注入（DI）或容器化（Docker）降低依賴問題。
- **後續改進**：建議建立私有 NuGet feed 來管理專有 DLL，或使用 CI/CD 自動下載 SDK。

### 相關提交
- 提交 1：移除 `bin/`, `obj/` 及其他暫存檔案。
- 提交 2：更新 `.gitignore` 並添加 `lib/external/` 資料夾。
- 提交 3：更新 `README.md` 以記錄外部依賴的安裝步驟。

### 審查要求
- 請檢查 `.gitignore` 是否涵蓋所有不必要檔案，並確保 `lib/external/` 的 DLL 未被排除。
- 確認 `.csproj` 中的 DLL 引用路徑正確。
- 如有硬體環境，建議在目標機器上測試建置與執行。

---

### 如何使用此範本
1. 在你的 Git 平台（如 GitLab、GitHub、Bitbucket）創建 Merge Request 時，將上述 Markdown 內容貼到描述欄位。
2. 根據實際提交內容，調整「相關提交」部分（可從 `git log` 獲取）。
3. 如果有特定的審查者或團隊要求，添加相關標籤或 @mention。
4. 提交前執行 `git clone` 和建置測試，確保描述中的指引有效。

### 客製化建議
- 如果你有特定的提交 SHA 或分支名稱，補充到「相關提交」中。
- 如果專案有 CI/CD 設定，提到相關流水線狀態（如「CI 已通過」）。
- 若有其他硬體或環境要求，添加到「建置指引」中。

如果你提供更具體的提交資訊（例如分支名、提交 SHA、專案名稱），我可以進一步客製化 MR 描述！
```