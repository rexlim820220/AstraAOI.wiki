原本是這樣:

```
D:\ASTRA_AOI
├─AstraAOI
│  ├─bin
│  │  └─Debug
│  │      ├─net8.0
│  │      └─net8.0-windows
│  │          └─runtimes
│  │              └─win
│  │                  └─lib
│  │                      └─net8.0
│  └─obj
│      └─Debug
│          ├─net8.0
│          │  ├─ref
│          │  └─refint
│          └─net8.0-windows
│              ├─ref
│              └─refint
└─CameraControl
```

現在要改成這樣:

```
AstraAOI/
├── SharedLibraries/               # 共用邏輯（狀態機、工具類別）
│   └── StateMachine/
│   └── Utilities/
└── AstraAOI/
    ├── CameraControl/             # 攝影機控制模組（Basler SDK 封裝）
    ├── ImageProcessing/           # 影像前處理模組（OpenCV、濾波、ROI）
    ├── DefectDetection/           # 瑕疵分析模組（模板比對、輪廓分析）
    ├── Classification/            # 結果判斷模組（OK / NG / 疑似）
    ├── UI/                        # 使用者介面（WinForms / WPF）
    ├── Logging/                   # 資料儲存與紀錄（Log、JSON、MQTT）
    ├── AutoProcessIntegration/    # 與 AutoProcess 模組整合（流程節點）
    ├── Resources/                 # 多語系與影像資源
    ├── Tests/                     # 單元測試與模擬測試
    └── AstraAOI.csproj            # 專案設定檔（.NET SDK 8.0）

```