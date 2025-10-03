現在在`Assem_Form.cs`內還有三個問題:

1. 未提供任何可對應到 'SimpleArmMachine.SimpleArmMachine(string, AlarmState, int, Assem_Form, MtdEquipmentBaseInterface, SimpleIOManager, SimpleCamera)' 之必要型式參數 'alarmID' 的引數
2. 'SimpleIOManager' 未包含 'DigitalInputCollection' 的定義，也找不到可接受類型 'SimpleIOManager' 第一個引數的可存取擴充方法 'DigitalInputCollection' (是否遺漏 using 指示詞或組件參考?)
3. 'SimpleIOManager' 未包含 'DigitalOutputCollection' 的定義，也找不到可接受類型 'SimpleIOManager' 第一個引數的可存取擴充方法 'DigitalOutputCollection' (是否遺漏 using 指示詞或組件參考?)

關於問題2和3，我查到了`DigitalInputCollection`和'DigitalOutputCollection' 有定義在`IO_Components.cs`內，如下:

```
namespace MtdComponent
    public class BasicComponent
    {
        public Dictionary<string, InputControl> DigitalInputCollection { get; protected set; } = null;//All DI 
        public Dictionary<string, OutputControl> DigitalOutputCollection { get; private set; } = null;//All DO
```