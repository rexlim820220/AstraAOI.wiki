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

謝謝你協助我修改了`_ioCard.ReadInputBit`。接下來，我要請你協助看一下以下的代碼:

```
    public class OutputControl
    {
        private readonly VirtualIOCard _ioCard;
        public string Name { get; }
        public int CardIndex { get; }
        public byte Port { get; }
        public byte Bit { get; }
        public string DeviceType { get; }

        public OutputControl(string name, int cardIndex, byte port, byte bit, string deviceType, VirtualIOCard ioCard)
        {
            Name = name;
            CardIndex = cardIndex;
            Port = port;
            Bit = bit;
            DeviceType = deviceType;
            _ioCard = ioCard;
        }

        public async Task<ErrorCode> SetStateAsync(bool state)
        {
            return await _ioCard.WriteOutputBit(Port, Bit, state); // 'ErrorCode' 未包含 'GetAwaiter' 的定義，也找不到可接受類型 'ErrorCode' 第一個引數的可存取擴充方法 'GetAwaiter' (是否遺漏 using 指示詞或組件參考?)
        }

        public async Task<bool> ReadStateAsync()
        {
            bool bitValue = false;
            var result = await Task.Run(() => _ioCard.ReadInputBit((byte)Port, Bit, out bitValue));
            return result == ErrorCode.Success ? bitValue : false;
        }
    }
```

問題:為甚麼`OutputControl`要實作一個跟`InputControl`一模一樣的介面?它們之間的業務不能共用嗎?
然後我在`SetStateAsync`裡面遇到了一個問題:「 'ErrorCode' 未包含 'GetAwaiter' 的定義，也找不到可接受類型 'ErrorCode' 第一個引數的可存取擴充方法 'GetAwaiter' (是否遺漏 using 指示詞或組件參考?)」我看不懂，要怎麼修改它?