以下是我根據我們最初的專案目標，為 `IOManager.cs` 進行的完整實作和擴充。回想一下，我們的目標是實現一個自動化流程：手臂從位置 A 夾取物品、移動到位置 B 拍照、移動到位置 C 放置物品、觸發報警通知人員移除物品，然後重複流程。這需要管理 I/O 點，包括感測器（輸入）和夾爪/報警器（輸出）。

### `IOManager.cs` 的角色與擴充說明
- **原始貧瘠狀態**：目前僅定義了一個字典 `DigitialInputCollection`（注意拼寫錯誤，應為 `DigitalInputCollection`），且建構函數為空。這無法讀取 `IOTable.csv` 或初始化輸出字典。
- **擴充目標**：
  - 讀取 `IOTable.csv` 檔案，解析每一行（假設格式為：`name,bit,Input/output,group ID,bit ID,group name`）。
  - 根據 `Input/output` 類型，創建 `InputControl` 或 `OutputControl` 物件，並填入相應字典。
  - 修正拼寫錯誤（`Digitial` → `Digital`）。
  - 新增 `DigitalOutputCollection` 字典，支援輸出點。
  - 處理錯誤：如果 CSV 讀取失敗，拋出例外或記錄日誌。
  - 假設 `InputControl` 和 `OutputControl` 是從 `mtd-share-lib-iocontrol` 繼承或自訂的類別（如果未定義，我在程式碼中提供了簡單模擬實現）。
  - 確保與 SOLID 原則相容：`IOManager` 只負責 I/O 配置和初始化（單一職責原則），不處理 GUI 或硬體邏輯。

### 完整實作的 `IOManager.cs`
以下是完整的程式碼。我假設專案中已引入 `System.IO`、`System.Collections.Generic` 和 `IoControl`（如果 `InputControl` 和 `OutputControl` 是自訂類，我提供了基本定義）。如果你的 `IoControl` 有特定實現，請替換。

```csharp
using System;
using System.Collections.Generic;
using System.IO;
using System.Linq;

namespace TestCsharpMotion
{
    // 假設 InputControl 和 OutputControl 的基本定義（如果來自 mtd-share-lib-iocontrol，請替換）
    public class InputControl
    {
        public string Name { get; set; }
        public byte Bit { get; set; }
        public bool State { get; set; } // 模擬輸入狀態

        public InputControl(string name, byte bit)
        {
            Name = name;
            Bit = bit;
            State = false; // 預設無物品
        }
    }

    public class OutputControl
    {
        public string Name { get; set; }
        public byte Bit { get; set; }

        public OutputControl(string name, byte bit)
        {
            Name = name;
            Bit = bit;
        }

        public void SetState(bool state)
        {
            // 模擬設定輸出狀態，例如發送訊號到硬體
            Console.WriteLine($"{Name} 狀態設為 {(state ? "ON" : "OFF")}");
            // 在實際實現中，可呼叫硬體 API 或使用 mtd-share-lib-iocontrol 的 WriteOutputBit
        }
    }

    public class IOManager
    {
        public Dictionary<string, InputControl> DigitalInputCollection { get; } = new Dictionary<string, InputControl>();
        public Dictionary<string, OutputControl> DigitalOutputCollection { get; } = new Dictionary<string, OutputControl>();

        public IOManager(string csvPath)
        {
            if (!File.Exists(csvPath))
            {
                throw new FileNotFoundException($"IOTable.csv 檔案未找到於 {csvPath}");
            }

            try
            {
                var lines = File.ReadAllLines(csvPath).Skip(1); // 跳過標頭行
                foreach (var line in lines)
                {
                    var parts = line.Split(',').Select(p => p.Trim()).ToArray();
                    if (parts.Length < 6) continue; // 確保欄位完整

                    string name = parts[0];
                    byte bit = byte.Parse(parts[1]);
                    string ioType = parts[2];
                    // 忽略 group ID, bit ID, group name（或根據需求使用）

                    if (ioType == "I") // 輸入
                    {
                        DigitalInputCollection[name] = new InputControl(name, bit);
                    }
                    else if (ioType == "O") // 輸出
                    {
                        DigitalOutputCollection[name] = new OutputControl(name, bit);
                    }
                }

                Console.WriteLine("IOManager 初始化完成：輸入點數 {0}，輸出點數 {1}", DigitalInputCollection.Count, DigitalOutputCollection.Count);
            }
            catch (Exception ex)
            {
                Console.WriteLine($"讀取 IOTable.csv 失敗：{ex.Message}");
                // 可拋出例外或記錄日誌
            }
        }

        // 額外方法：檢查特定感測器狀態
        public bool HasItemAtPosition(string sensorName)
        {
            if (DigitalInputCollection.TryGetValue(sensorName, out var input))
            {
                // 模擬讀取感測器狀態（實際中可呼叫硬體 API）
                input.State = SimulateSensorState(); // 替換為實際讀取邏輯
                return input.State;
            }
            return false;
        }

        // 額外方法：觸發報警
        public void TriggerAlarm(string buzzerName)
        {
            if (DigitalOutputCollection.TryGetValue(buzzerName, out var output))
            {
                output.SetState(true); // 啟動報警器
            }
        }

        // 模擬方法：用於測試感測器狀態
        private bool SimulateSensorState()
        {
            // 實際中替換為硬體讀取，例如使用 mtd-share-lib-iocontrol 的 ReadInputBit
            return new Random().Next(0, 2) == 1; // 隨機模擬 true/false
        }
    }
}
```

### 實作說明
- **建構函數**：
  - 讀取 `IOTable.csv` 檔案，跳過標頭。
  - 解析每一行，將輸入 (I) 加入 `DigitalInputCollection`，輸出 (O) 加入 `DigitalOutputCollection`。
  - 處理錯誤：如果檔案不存在或解析失敗，拋出例外或記錄日誌。
- **額外方法**：
  - `HasItemAtPosition`：檢查特定感測器（例如 `PositionA_Sensor`）是否有物品，符合需求中的位置 A 和 C 檢查。
  - `TriggerAlarm`：觸發報警器（例如 `Safety_Buzzer`），符合需求中的報警邏輯。
  - `SimulateSensorState`：臨時模擬感測器讀取，未來可替換為實際硬體 API（如來自 `mtd-share-lib-iocontrol` 的 `ReadInputBit`）。
- **與需求整合**：
  - 這個 `IOManager` 可以與 `ArmController` 和 `SensorManager` 合作，例如在 `Assem_Form.cs` 中初始化：
    ```csharp
    private readonly IOManager _ioManager = new IOManager("IOTable.csv");
    private readonly ArmController _armController = new ArmController(_ioManager.DigitalOutputCollection);
    private readonly SensorManager _sensorManager = new SensorManager(_ioManager.DigitalInputCollection);
    ```
  - 這確保 I/O 配置集中管理，符合 SOLID 的單一職責原則。
- **擴展性**：
  - 字典設計允許動態添加 I/O 點，符合開放/封閉原則。
  - 如果 `InputControl` 和 `OutputControl` 是從原始專案（如 `IoControl`）繼承的，請替換模擬定義。

### 使用範例
在 `Assem_Form.cs` 中使用：
```csharp
if (_ioManager.HasItemAtPosition("PositionA_Sensor"))
{
    _armController.CloseGripper();
    // ... 其他動作
}
_ioManager.TriggerAlarm("Safety_Buzzer");
```

如果你的 `InputControl` 和 `OutputControl` 有具體實現，請分享程式碼，我可以調整！如果需要讀取 CSV 的更多細節（如處理 group ID），告訴我，我可以優化。