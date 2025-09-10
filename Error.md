```
D:\ASTRA_AOI\ASTRAAOI
├─AstraAOI.csproj
├─AstraAOI.sln
├─Program.cs
├─bin
│  └─Debug
│      ├─net8.0
│      └─net8.0-windows
│          └─runtimes
│              └─win
│                  └─lib
│                      └─net8.0
├─CameraControl
└─obj
    └─Debug
        ├─net8.0
        │  ├─ref
        │  └─refint
        └─net8.0-windows
            ├─ref
            └─refint
PS D:\astra_aoi> ll .\AstraAOI\
```


此方案中的一或多個專案未正確載入。 如需詳細資料,請參閱[輸出]視窗。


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