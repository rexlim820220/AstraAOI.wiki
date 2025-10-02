|嚴重性|程式碼|說明|
|-----|------|---|
|錯誤|CS7036|未提供任何可對應到 'VirtualIOCard.VirtualIOCard(CardType, int, VirtualDioForm)' 之必要型式參數 'cardType' 的引數|
|錯誤|CS0246|找不到類型或命名空間名稱 'IIOCard' (是否遺漏了 using 指示詞或組件參考?)|
|錯誤|CS0246|找不到類型或命名空間名稱 'IIOCard' (是否遺漏了 using 指示詞或組件參考?)|
|錯誤|CS0246|找不到類型或命名空間名稱 'IIOCard' (是否遺漏了 using 指示詞或組件參考?)|
|錯誤|CS0246|找不到類型或命名空間名稱 'IIOCard' (是否遺漏了 using 指示詞或組件參考?)|
|錯誤|CS0246|找不到類型或命名空間名稱 'IIOCard' (是否遺漏了 using 指示詞或組件參考?)|
|錯誤|CS0246|找不到類型或命名空間名稱 'IIOCard' (是否遺漏了 using 指示詞或組件參考?)|
|錯誤|CS0246|找不到類型或命名空間名稱 'IIOCard' (是否遺漏了 using 指示詞或組件參考?)|
|錯誤|CS0246|找不到類型或命名空間名稱 'ErrorCode' (是否遺漏了 using 指示詞或組件參考?)|
|錯誤|CS0246|找不到類型或命名空間名稱 'ErrorCode' (是否遺漏了 using 指示詞或組件參考?)|
|錯誤|CS1503|引數 2: 無法從 'IoControl.VirtualIOCard' 轉換成 'IIOCard'|
|錯誤|CS8370|在 C# 7.3 中無法使用 '建立具目標類型的物件' 功能。請使用語言版本 9.0 或更高的版本。|
|錯誤|CS8370|在 C# 7.3 中無法使用 '建立具目標類型的物件' 功能。請使用語言版本 9.0 或更高的版本。|
|錯誤|CS8370|在 C# 7.3 中無法使用 '建立具目標類型的物件' 功能。請使用語言版本 9.0 或更高的版本。|
|錯誤|CS0103|名稱 'ErrorMessage' 不存在於目前的內容中|
|錯誤|CS0103|名稱 'ErrorCode' 不存在於目前的內容中|
|錯誤|CS0103|名稱 'ErrorCode' 不存在於目前的內容中	TestCsharpMotion|
|錯誤|CS1061|'VirtualIOCard' 未包含 'SetInputState' 的定義，也找不到可接受類型 'VirtualIOCard' 第一個引數的可存取擴充方法 'SetInputState' (是否遺漏 using 指示詞或組件參考?)|
|錯誤|CS1061|'VirtualIOCard' 未包含 'SetInputState' 的定義，也找不到可接受類型 'VirtualIOCard' 第一個引數的可存取擴充方法 'SetInputState' (是否遺漏 using 指示詞或組件參考?)|
|錯誤|CS1061|'VirtualIOCard' 未包含 'GetInputState' 的定義，也找不到可接受類型 'VirtualIOCard' 第一個引數的可存取擴充方法 'GetInputState' (是否遺漏 using 指示詞或組件參考?)|
|錯誤|CS1061|'VirtualIOCard' 未包含 'GetInputState' 的定義，也找不到可接受類型 'VirtualIOCard' 第一個引數的可存取擴充方法 'GetInputState' (是否遺漏 using 指示詞或組件參考?)|

我想請你幫我修改IOManager的建構子，讓他變成只吃`VirtualIOCard ioCard`這個參數就好:

```
namespace TestCsharpMotion
{
    public class IOManager
    {
        private readonly VirtualIOCard _ioCard;
        public Dictionary<string, InputControl> DigitalInputCollection { get; } = new Dictionary<string, InputControl>();
        public Dictionary<string, OutputControl> DigitalOutputCollection { get; } = new Dictionary<string, OutputControl>();

        public IOManager(string csvPath, VirtualIOCard ioCard) // => public IOManager(VirtualIOCard ioCard)
        {
            _ioCard = ioCard ?? throw new ArgumentNullException(nameof(ioCard));
            LoadIOTable(csvPath);
        }

        private void LoadIOTable(string csvPath)
        {
            if (!File.Exists(csvPath))
                throw new FileNotFoundException($"IOTable.csv not found at {csvPath}");

            try
            {
                var lines = File.ReadAllLines(csvPath).Skip(1);
                foreach (var line in lines)
                {
                    var parts = line.Split(',').Select(p => p.Trim()).ToArray();
                    if (parts.Length < 6) continue; // 確保有 6 欄

                    string key = parts[0];
                    int cardIndex = int.Parse(parts[1]);
                    bool isInput = parts[2].Equals("I", StringComparison.OrdinalIgnoreCase);
                    int port = int.Parse(parts[3]);
                    byte bit = byte.Parse(parts[4]);
                    string deviceType = parts[5];

                    if (isInput)
                        DigitalInputCollection[key] = new InputControl(key, cardIndex, port, bit, deviceType, _ioCard);
                    else
                        DigitalOutputCollection[key] = new OutputControl(key, cardIndex, port, bit, deviceType, _ioCard);
                }
            }
            catch (Exception ex)
            {
                throw new InvalidOperationException($"Failed to load IOTable.csv: {ex.Message}", ex);
            }
        }

        public async Task<bool> HasItemAtPositionAsync(string sensorName)
        {
            return DigitalInputCollection.TryGetValue(sensorName, out var input)
                ? await input.ReadStateAsync()
                : false;
        }

        public async Task<ErrorCode> TriggerAlarmAsync(string buzzerName)
        {
            if (DigitalOutputCollection.TryGetValue(buzzerName, out var output))
                return await output.SetStateAsync(true);
            return ErrorCode.InvalidPortOrBit;
        }

        public VirtualIOCard GetIOCard() => _ioCard;
    }
} 
```

理由是因為在`Program.cs`，我們已經把`ioTable`透過`virtualDioForm`丟到`VirtualIOCard`內了。所以，你在重構後的IOManager建構子內，應該想辦法從`ioCard`得出`ioTable`的路徑。有辦法做到嗎?