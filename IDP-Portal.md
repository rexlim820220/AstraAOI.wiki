在`AXM25Machine.cs`的`AXM25Machine`class內出現了以下兩個錯誤:

```
namespace TY_AXM25_DOE
{
    public class AXM25Machine : MtdEquipmentBase
    {
        private readonly Assem_Form mainForm;
        private readonly string CONFIG_FILE_PATH = @"D:\TY_AXM25_DOE_Para\Para\config.ini";
        public MachineConfig machineConfig;
        public MachineComponent machineComponent;
        public SimpleArmMachine StateMachine_Arm;
    }
}
```

1. 不一致的存取範圍: 欄位類型 'MachineConfig' 比欄位 'AXM25Machine.machineConfig' 的存取範圍小
2. 不一致的存取範圍: 欄位類型 'MachineComponent' 比欄位 'AXM25Machine.machineComponent' 的存取範圍小
