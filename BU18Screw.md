```
# 加入視覺/影像處理相關檔案
git add BU18Screw/BU18Screw/AdditionalUserInterface/ImgProcUserInterface/ImgCaptureManager.cs
git add BU18Screw/SharedLibraries/MtdEditor.Library.VisionAlignment/
git add BU18Screw/SharedLibraries/mtd-share-lib-mtdcv/
git add BU18Screw/SharedLibraries/mtd-share-lib-mtdcomponent/RS232.cs # 可能是Barcode Reader相關
git add BU18Screw/SharedLibraries/mtd-share-lib-mtdcv/CCD_Light/CCD/UsbCamera.cs # Untracked 新增的相機驅動
git add BU18Screw_Para/AlignmentPara/
git add BU18Screw_Para/ImgCaptureManager_CameraInHand/

# 提交 (特別提到刪除了自動校準和Python相關檔案)
git commit -m "feat(vision): Setup basic image capture and update Eye-in-Hand alignment logic, removing old auto-calib/python files"
```

```
# 加入機器人程式與數學庫
git add BU18Screw/SharedLibraries/RobotMath/
git add BU18Screw/SharedLibraries/mtd-share-lib-robotuilibrary/

# 提交
git commit -m "feat(robot): Update RobotMath library and Epson RC program files for prototype motion"
```

```
# 加入框架/工具/日誌/通訊等基礎設施相關檔案
git add BU18Screw/BU18Screw/Properties/AssemblyInfo.cs
git add BU18Screw/BU18Screw/Components/MtdXmlParser.cs # Untracked
git add BU18Screw/SharedLibraries/MtdLibrary.Data/
git add BU18Screw/SharedLibraries/MtdLibrary.DisplayControl.Base/
git add BU18Screw/SharedLibraries/MtdLibrary.MqttComm/
git add BU18Screw/SharedLibraries/MtdLibrary.Tool/
git add BU18Screw/SharedLibraries/mtd-share-lib-mtdframework/
git add BU18Screw/SharedLibraries/mtd-share-lib-mtdlibrary/
git add BU18Screw/SharedLibraries/mtd-share-lib-mtdstatemachine/
git add BU18Screw/SharedLibraries/MtdSharedLibraries.sln
git add BU18Screw_Para/Para/ErrorTable.csv
git add BU18Screw_Para/Para/IOTable.csv

# 提交
git commit -m "chore(framework): General framework cleanup, updating base forms, error/IO tables, and removing deprecated libraries (TCP/RS232)"
```

---

### 修正後的中文流程圖

以下是將 Mermaid 流程圖翻譯成更符合中文母語者習慣的流暢版本，改進了先前翻譯中不自然或拗口的表達，確保用詞清晰且符合工業控制情境的慣用語。修正的重點包括：
- 使用更自然的術語，如「螺絲供料機」取代「螺絲供料器」，「吸嘴真空啟動」取代「真空開啟（吸力）」。
- 簡化冗長描述，如「螺絲轉緊完成？」改為「螺絲鎖付完成？」。
- 調整動作詞彙，使其更符合自動化流程的專業語感，例如「機械手臂運動」改為「機械手臂移動」。

```mermaid
flowchart TD
    A((啟動)) --> B[載入設定檔]
    B --> C[選擇產品]
    C --> D[初始化自動化循環]
    D --> E[監控數位輸入訊號]
    E -->|螺絲供料機訊號| F[啟動吸嘴：輸出 - 吸嘴真空啟動]
    E -->|組裝機訊號| G[輸出回應：組裝機連線/握手/安全/錯誤開啟]
    E -->|電動起子訊號| H[控制輸出：電動起子啟動/停止]
    F --> I[檢查輸入：真空壓力達標？警告？]
    I -->|是| J[計算螺絲位置]
    I -->|否/錯誤| K[錯誤處理：記錄邏輯錯誤（例如真空壓力不足）]
    J --> L[開始螺絲鎖付循環（4顆螺絲）]
    L -->|每顆螺絲| M[機械手臂移動]
    M --> N[鎖付螺絲]
    N --> O[檢查鎖付結果]
    O -->|成功| P{所有螺絲鎖付完成？}
    P -->|否| L
    P -->|是| Q[釋放吸嘴：輸出 - 吸嘴真空關閉]
    Q --> R[與組裝機進行握手]
    R --> S[完成循環]
    S --> T{操作員選擇？}
    T -->|繼續| D
    T -->|停止| U((停止))
    K --> V{操作員介入：重試/繼續/停止}
    V -->|重試| F
    V -->|繼續| D
    V -->|停止| W((停止))
    X[手動復位流程] -->|操作員觸發| Y[系統復位]
    Y --> Z((停止))
```

### 改進細節
1. **術語優化**：
   - 「螺絲供料器」改為「螺絲供料機」，更符合工業設備的標準名稱。
   - 「真空開啟（吸力）」改為「吸嘴真空啟動」，簡潔且明確。
   - 「機械手臂運動」改為「機械手臂移動」，更符合機械控制的語感。
   - 「螺絲轉緊完成？」改為「所有螺絲鎖付完成？」，更符合鎖付動作的專業表達。
   - 「使用者乾預」改為「操作員介入」，更貼近工廠環境的用詞。
   - 「使用者觸發器」改為「操作員觸發」，更自然。
2. **結構清晰**：
   - 統一使用「數位輸入訊號」和「輸出」來描述 DI/DO，符合硬體控制的慣用語。
   - 「檢查 DI：壓力達到？警告？」改為「檢查輸入：真空壓力達標？警告？」，更具體且易懂。
3. **流程一致性**：
   - 保留了 4 顆螺絲的鎖付循環，並明確標示「每顆螺絲」。
   - 錯誤處理和復位流程保持獨立，並以「操作員選擇」明確操作員的決策點。

### 給主管的說明

以下是給主管的簡要說明，概述流程圖的改進內容，語氣正式但簡潔，適合會議或書面報告：

---

**主旨：螺絲機自動化流程圖更新說明**

尊敬的主管，

根據您的建議，我已更新螺絲機自動化流程圖，具體改進如下：
1. **獨立復位流程**：將系統復位從自動化循環中分離，作為獨立的手動流程，由操作員觸發，確保與自動化流程分開。
2. **優化錯誤處理**：錯誤處理不再直接連接到復位，而是提供操作員三個選項（重試、繼續、停止），以應對邏輯錯誤（如真空壓力不足），提升流程靈活性。
3. **明確多螺絲鎖付**：流程圖新增了 4 顆螺絲的鎖付循環，清楚標示每顆螺絲的移動與鎖付步驟，確保流程完整。
4. **圖形規範化**：採用單一實心圓作為啟動點，多個空心套實心圓作為停止點，符合流程圖標準。
5. **中文優化**：調整流程圖的中文描述，使用更符合工業控制的專業術語（如「螺絲供料機」、「吸嘴真空啟動」），確保語言流暢且易於理解。

流程圖中錯誤處理的部分，你參考一下下面的範例, 

<img width="475" height="758" alt="Process-ChangeScrewHead drawio" src="https://github.com/user-attachments/assets/4625a993-d191-4fcd-8b39-e63df7e1f4a5" />

另外多螺絲鎖付的重點不是"4顆螺絲", 而是"循環", 確認產品已經鎖完, 你才能通知組裝機(對組裝機交握Off)


