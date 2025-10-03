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

我在我的`IOManager.cs`裡面定義了一個`ReadStateAsync`，裡面呼叫了`_ioCard.ReadInputBit`:

```
        public async Task<bool> ReadStateAsync()
        {
            bool bitValue = false;
            var result = await _ioCard.ReadInputBit(Port, out bitValue);
            return result.IsSuccess ? result.Value : false;
        }
```

根據定義，他的介面為:

```
void VirtuallOCard.ReadInputBit(MtdLibrary.Data.IOData ioData, out bool onoff)
(+1 more)
```

但我看整個專案中多載這個介面的實作，共有以下幾個項目:

```

ShareLibraries\mtd-share-lib-iocontrol\IOCard\IOCard.cs:176:        public abstract void ReadInputBit(IOData ioData, out bool onoff);
ShareLibraries\mtd-share-lib-iocontrol\IOCard\IOCard.cs:177:        public bool ReadInputBitFromAllPorts(IOData ioData) {
ShareLibraries\mtd-share-lib-iocontrol\IOCard\IOCard.cs:187:        public abstract ErrorCode ReadInputBit(byte port, int index, out bool onoff);
ShareLibraries\mtd-share-lib-iocontrol\IOCard\IOCard_EtherCAT.cs:77:        public override void ReadInputBit(IOData ioData, out bool onoff)
ShareLibraries\mtd-share-lib-iocontrol\IOCard\IOCard_EtherCAT.cs:84:        public override Automation.BDaq.ErrorCode ReadInputBit(byte port, int index, out bool onoff)
ShareLibraries\mtd-share-lib-iocontrol\IOCard\RealIOCard.cs:108:        public override void ReadInputBit(IOData ioData, out bool onoff) {
ShareLibraries\mtd-share-lib-iocontrol\IOCard\RealIOCard.cs:125:        public override ErrorCode ReadInputBit(byte port, int index, out bool onoff) {
ShareLibraries\mtd-share-lib-iocontrol\IOCard\VirtualIOCard.cs:53:        public override void ReadInputBit(IOData ioData, out bool onoff) {
ShareLibraries\mtd-share-lib-iocontrol\IOCard\VirtualIOCard.cs:76:        public override ErrorCode ReadInputBit(byte port, int index, out bool onoff) {
```

問題:我該更改`IOManager.cs`裡面的`ReadStateAsync`實作，還是增加一個適用` _ioCard.ReadInputBit(Port, out bitValue)`的多載?