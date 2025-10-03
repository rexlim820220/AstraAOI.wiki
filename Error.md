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

太好了!現在我的問題只剩下四個了!

我想請你看一下`Assem_Form.cs`裡面的這兩個函式:

```
        private void BtnSimulateItemA_Click(object sender, EventArgs e)
        {
            if (_ioManager.DigitalInputCollection.TryGetValue("Upper_In_Sensor", out var input))
            {
                var ioCard = _ioManager.GetIOCard();
                if (ioCard is VirtualIOCard virtualCard)
                {
                    bool currentState = virtualCard.virtualDio.GetInputState(input.CardIndex, input.Port, input.Bit); // 'VirtualIOCard.virtualDio' 由於其保護層級之故，所以無法存取
                    virtualCard.virtualDio.SetInputState(input.CardIndex, input.Port, input.Bit, !currentState);  // 'VirtualIOCard.virtualDio' 由於其保護層級之故，所以無法存取
                    Log($"Position A Sensor set to {(!currentState ? "On" : "Off")}");
                }
            }
        }

        private void BtnSimulateItemC_Click(object sender, EventArgs e)
        {
            if (_ioManager.DigitalInputCollection.TryGetValue("Upper_Out_Sensor", out var input))
            {
                var ioCard = _ioManager.GetIOCard();
                if (ioCard is VirtualIOCard virtualCard)
                {
                    bool currentState = virtualCard.virtualDio.GetInputState(input.CardIndex, input.Port, input.Bit); // 'VirtualIOCard.virtualDio' 由於其保護層級之故，所以無法存取
                    virtualCard.virtualDio.SetInputState(input.CardIndex, input.Port, input.Bit, !currentState); // 'VirtualIOCard.virtualDio' 由於其保護層級之故，所以無法存取
                    Log($"Position C Sensor set to {(!currentState ? "On" : "Off")}");
                }
            }
        }
```

其中`VirtualIOCard.virtualDio`的實作如下:

```
namespace IoControl {
    public class VirtualIOCard:IOCard {
        VirtualDioForm virtualDio;

        public VirtualIOCard(CardType cardType, int cardIndex, VirtualDioForm virtualDio) 
            : base(cardType,cardIndex) {
            this.virtualDio = virtualDio;
        }

        protected override bool InitialIO(CardType cardType) {
            switch (cardType) {
                case CardType.PCI1733_32DI:  
                case CardType.PCI1756_64DIO:                
                    portNumDI = 4;
                    break;
                case CardType.PCI1754_64DI:
                case CardType.PCI1758U_128DIO:
                    portNumDI = 8;
                    break;
                case CardType.AMAX_4856:
                    portNumDI = 4;
                    break;
            }
            DIValue = new byte[portNumDI];
            return true;
        }

        public override ErrorCode WriteOutputBit(byte port, int index, bool onoff) {
            ErrorCode errCode = ErrorCode.Success;
            mutex.WaitOne();
            byte value;
            ReadOutputPort(port, out value);
            value = SetBitOfByte(value, index, onoff);
            virtualDio.SetDoByte(cardIndex, port, value);
            mutex.ReleaseMutex();
            return errCode;
        }

        public override ErrorCode ReadOutputPort(byte port, out byte value) {
            byte[] allBytes = new byte[4];
            virtualDio.GetDoByteValue(cardIndex, ref allBytes);
            value = allBytes[port];
            return ErrorCode.Success;
        }

        public override void ReadInputBit(IOData ioData, out bool onoff) {
            throw new NotImplementedException();
        }

        public override ErrorCode ReadOutputBit(byte port, int index, out bool onoff) {
            onoff = virtualDio.GetBoolValue(cardIndex, index);
            return ErrorCode.Success;
        }

        public override ErrorCode ReadAllInputPort(byte[] value) {
            virtualDio.GetDiByteValue(cardIndex, ref value);
            return ErrorCode.Success;
        }
        public override ErrorCode ReadAllOutputPort(byte[] value)
        {
            //virtualDio.GetDoByteValue(cardIndex, ref value);
            return ErrorCode.Success;
        }

        public override ErrorCode ReadInputPort(byte port, out byte value) {
            throw new NotImplementedException();
        }

        public override ErrorCode ReadInputBit(byte port, int index, out bool onoff) {
            throw new NotImplementedException();
        }
    }
}

```

問題:你可以跟我解釋一下在`Assem_Form.cs`內呼叫`VirtualIOCard.virtualDio`的那四行代碼主要在負責的業務是什麼嗎?為了消除這個問題，我應該修改`Assem_Form.cs`的寫法，還是重構`VirtualIOCard`類別?