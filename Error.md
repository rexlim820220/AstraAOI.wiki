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

```
        public async Task<ErrorCode> TriggerAlarmAsync(string buzzerName)
        {
            if (DigitalOutputCollection.TryGetValue(buzzerName, out var output))
                return await output.SetStateAsync(true);
            return ErrorCode.InvalidPortOrBit;
        }
```
```
namespace Automation.BDaq
{
    public enum ErrorCode
    {
        WarningIntrNotAvailable = -1610612736,
        WarningParamOutOfRange = -1610612735,
        WarningPropValueOutOfRange = -1610612734,
        WarningPropValueNotSpted = -1610612733,
        WarningPropValueConflict = -1610612732,
        WarningVrgOfGroupNotSame = -1610612731,
        ErrorHandleNotValid = -536870912,
        ErrorParamOutOfRange = -536870911,
        ErrorParamNotSpted = -536870910,
        ErrorParamFmtUnexpted = -536870909,
        ErrorMemoryNotEnough = -536870908,
        ErrorBufferIsNull = -536870907,
        ErrorBufferTooSmall = -536870906,
        ErrorDataLenExceedLimit = -536870905,
        ErrorFuncNotSpted = -536870904,
        ErrorEventNotSpted = -536870903,
        ErrorPropNotSpted = -536870902,
        ErrorPropReadOnly = -536870901,
        ErrorPropValueConflict = -536870900,
        ErrorPropValueOutOfRange = -536870899,
        ErrorPropValueNotSpted = -536870898,
        ErrorPrivilegeNotHeld = -536870897,
        ErrorPrivilegeNotAvailable = -536870896,
        ErrorDriverNotFound = -536870895,
        ErrorDriverVerMismatch = -536870894,
        ErrorDriverCountExceedLimit = -536870893,
        ErrorDeviceNotOpened = -536870892,
        ErrorDeviceNotExist = -536870891,
        ErrorDeviceUnrecognized = -536870890,
        ErrorConfigDataLost = -536870889,
        ErrorFuncNotInited = -536870888,
        ErrorFuncBusy = -536870887,
        ErrorIntrNotAvailable = -536870886,
        ErrorDmaNotAvailable = -536870885,
        ErrorDeviceIoTimeOut = -536870884,
        ErrorSignatureNotMatch = -536870883,
        ErrorFuncConflictWithBfdAi = -536870882,
        ErrorVrgNotAvailableInSeMode = -536870881,
        ErrorVrgNotAvailableIn50ohmMode = -536870880,
        ErrorCouplingNotAvailableIn50ohmMode = -536870879,
        ErrorUndefined = -536805377,
        Success = 0
    }
}
```

