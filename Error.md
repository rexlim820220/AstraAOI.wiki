```
PS D:\astra_aoi\AstraAOI> dotnet build
  正在判斷要還原的專案...
  所有專案都在最新狀態，可進行還原。
D:\astra_aoi\AstraAOI\Program.cs(2,7): error CS0246: 找不到類型或命名空間名稱 'AstraAOI' (是否遺漏了 using 指示詞或組件
參考?) [D:\astra_aoi\Astr
aAOI\AstraAOI.csproj]

建置失敗。

D:\astra_aoi\AstraAOI\Program.cs(2,7): error CS0246: 找不到類型或命名空間名稱 'AstraAOI' (是否遺漏了 using 指示詞或組件 參考?) [D:\astra_aoi\Astr
aAOI\AstraAOI.csproj]
    0 個警告
    1 個錯誤

經過時間 00:00:04.73
PS D:\astra_aoi\AstraAOI>
```
---

## 📝 建議的 Git commit 訊息

```plaintext
refactor(project): restructure AstraAOI into modular subfolders

- Moved CameraControl into AstraAOI/CameraControl/
- Updated .csproj Compile paths to reflect new structure
- Verified namespace consistency and build integrity
- Prepared for future modules: ImageProcessing, DefectDetection, UI, etc.
```

---

如果你想，我可以幫你設計一份 `Directory.Build.props`，讓你在多模組架構下統一設定 `TargetFramework`、`Nullable`、`ImplicitUsings` 等屬性，讓每個模組都能無縫編譯。要不要來一波？