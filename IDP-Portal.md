我找到了!

類別名稱`MachineComponent`其實是定義在namespace `IO`內，我忘記告訴你了!

```
using System;
using System.Collections.Generic;
using System.Linq;
using System.Text;
using System.Threading.Tasks;
using MtdLibrary;
using MtdComponent;
using System.Windows.Forms;
using IoControl;

namespace IO
{
    class MachineComponent:BasicComponent
    {
        private static MachineComponent singletonMachineComponent = null;
        // Build Components var

        public static MachineComponent GetMachineComponent()
        {
            if (singletonMachineComponent == null)
            {
                throw new System.ArgumentException("Machine Component cannot be null", "Machine Component");
            }
            return singletonMachineComponent;
        }
        public static MachineComponent SetMachineComponent(string ioTablePath, Control.ControlCollection Controls, ConfigBase configBase)
        {
            if (singletonMachineComponent == null)
            {
                singletonMachineComponent = new MachineComponent(ioTablePath, Controls, configBase);
            }
            return singletonMachineComponent;
        }
        #region ComponentDefine
        #region Manual Button
        // DI
        //public InputControl input_Button_Start = null;
        //public InputControl input_Button_Stop = null;
        //public InputControl input_Button_Reset = null;
        //public InputControl input_Button_Pause_Continue = null;
        // DO
        //public OutputControl output_ManualLight_Start = null;
        //public OutputControl output_ManualLight_Stop = null;
        //public OutputControl output_ManualLight_Reset = null;
        //public OutputControl output_ManualLight_Pause_Continue = null;

        // Robot DI
        public InputControl robot_CheckCable_Sensor = null;
        public InputControl robot_Shell_Sensor = null;
        public InputControl robot_PCB_Sensor = null;
        public InputControl robot_HandShake_ClampOnPickPos = null;
        public InputControl robot_HandShake_ShellIsReady = null;
        public InputControl robot_HandShake_PCBIsReady = null;
        public InputControl robot_Automator_ISAIsReady = null;

        // Clamp DI
        public InputControl clamp_OPReady = null;
        public InputControl clamp_CheckCable_Sensor = null;
        public InputControl clamp_In_Sensor = null;
        public InputControl clamp_Out_Sensor = null;
        public InputControl clamp_HandShake_RbReadyToPick = null;

        // Robot DO
        public OutputControl robot_HandShake_ReadyToPick = null;
        public OutputControl robot_HandShake_ReadyToPlace = null;
        public OutputControl robot_HandShake_ReadyToInsert = null;

        // Clamp DO
        public OutputControl clamp_HandShake_WaitCable = null;
        public OutputControl clamp_HandShake_OnPickPos = null;
        public OutputControl clamp_HandShake_ReadyToPlace = null;

        // Cylinder
        public Cylinder robot_PickCable_2In2Out_Cylinder = null;
        public Cylinder clamp_ClampZ_2In2Out_Cylinder = null;
        public Cylinder clamp_ClampX_2In2Out_Cylinder = null;
        public Cylinder clamp_PickCable_2In2Out_Cylinder = null;

        #endregion Manual Button

        #endregion
        private MachineComponent(string ioTablePath, Control.ControlCollection Controls, ConfigBase configBase) :
                                base(ioTablePath, Controls, configBase)
        { }

        protected override void BuildComponents()
        {
            try
            {
                // Manual Button
                //input_Button_Start = DigitalInputCollection["ManualButton_Start"];
                //input_Button_Stop = DigitalInputCollection["ManualButton_Stop"];
                //input_Button_Reset = DigitalInputCollection["ManualButton_Reset"];
                //input_Button_Pause_Continue = DigitalInputCollection["ManualButton_Pause_Continue"];
                //output_ManualLight_Start = DigitalOutputCollection["ManualLight_Start"];
                //output_ManualLight_Stop = DigitalOutputCollection["ManualLight_Stop"];
                //output_ManualLight_Reset = DigitalOutputCollection["ManualLight_Reset"];
                //output_ManualLight_Pause_Continue = DigitalOutputCollection["ManualLight_Pause_Continue"];
                //PressureSensor

                // IO 
                robot_CheckCable_Sensor = DigitalInputCollection["Robot_CheckCable_Sensor"];
                robot_Shell_Sensor = DigitalInputCollection["Robot_Shell_Sensor"];
                robot_PCB_Sensor = DigitalInputCollection["Robot_PCB_Sensor"];
                robot_HandShake_ClampOnPickPos = DigitalInputCollection["Robot_HandShake_ClampOnPiskPos"];
                robot_HandShake_ShellIsReady = DigitalInputCollection["Robot_HandShake_ShellIsReady"];
                robot_HandShake_PCBIsReady = DigitalInputCollection["Robot_HandShake_PCBIsReady"];
                robot_Automator_ISAIsReady = DigitalInputCollection["Robot_ISA_Automator"]; // Pisces_Zhang's practice

                clamp_OPReady = DigitalInputCollection["Clamp_OPReady"];
                clamp_CheckCable_Sensor = DigitalInputCollection["Clamp_CheckCable_Sensor"];
                clamp_In_Sensor = DigitalInputCollection["Clamp_In_Sensor"];
                clamp_Out_Sensor = DigitalInputCollection["Clamp_Out_Sensor"];
                clamp_HandShake_RbReadyToPick = DigitalInputCollection["Clamp_HandShake_RbReadyToPick"];

                robot_HandShake_ReadyToPick = DigitalOutputCollection["Robot_HandShake_ReadyToPick"];
                robot_HandShake_ReadyToPlace = DigitalOutputCollection["Robot_HandShake_ReadyToPlace"];
                robot_HandShake_ReadyToInsert = DigitalOutputCollection["Robot_HandShake_ReadyToInsert"];

                clamp_HandShake_WaitCable = DigitalOutputCollection["Clamp_HandShake_WaitCable"];
                clamp_HandShake_OnPickPos = DigitalOutputCollection["Clamp_HandShake_OnPickPos"];
                clamp_HandShake_ReadyToPlace = DigitalOutputCollection["Clamp_HandShake_ReadyToPlace"];

                robot_PickCable_2In2Out_Cylinder = CylinderCollection["Robot_PickCable_2In2Out_Cylinder"];
                clamp_ClampZ_2In2Out_Cylinder = CylinderCollection["Clamp_ClampZ_2In2Out_Cylinder"];
                clamp_ClampX_2In2Out_Cylinder = CylinderCollection["Clamp_ClampX_2In2Out_Cylinder"];
                clamp_PickCable_2In2Out_Cylinder = CylinderCollection["Clamp_PickCable_2In2Out_Cylinder"];


            }
            catch (Exception ex)
            {
                MessageBox.Show(ex + " \n建立元件異常，請確認所輸入的名字是否與IOTable對應", "錯誤", MessageBoxButtons.OK, MessageBoxIcon.Error,
                                    MessageBoxDefaultButton.Button1, MessageBoxOptions.DefaultDesktopOnly);
                return;
            }
        }
    }
}
```

在我引用了'IO`作為namespace後，一切都說得通了。但是又出現了以下錯誤，你可以一次幫我改對嗎?

嚴重性	程式碼	說明	專案	檔案	行	隱藏項目狀態
錯誤	CS0051	不一致的存取範圍: 參數類型 'MachineComponent' 比方法 'SimpleArmMachine.SimpleArmMachine(string, AlarmState, int, Assem_Form, MtdEquipmentBaseInterface, MachineComponent, SimpleCamera)' 的存取範圍小	TY_AXM25_DOE	D:\TY_AXM25_DOE\TY_AXM25_DOE\SimpleArmMachine.cs	55	作用中
錯誤	CS1061	'MachineComponent' 未包含 'GetInput' 的定義，也找不到可接受類型 'MachineComponent' 第一個引數的可存取擴充方法 'GetInput' (是否遺漏 using 指示詞或組件參考?)	TY_AXM25_DOE	D:\TY_AXM25_DOE\TY_AXM25_DOE\SimpleArmMachine.cs	66	作用中
錯誤	CS1061	'MachineComponent' 未包含 'GetInput' 的定義，也找不到可接受類型 'MachineComponent' 第一個引數的可存取擴充方法 'GetInput' (是否遺漏 using 指示詞或組件參考?)	TY_AXM25_DOE	D:\TY_AXM25_DOE\TY_AXM25_DOE\SimpleArmMachine.cs	66	作用中
錯誤	CS1061	'MachineComponent' 未包含 'GetOutput' 的定義，也找不到可接受類型 'MachineComponent' 第一個引數的可存取擴充方法 'GetOutput' (是否遺漏 using 指示詞或組件參考?)	TY_AXM25_DOE	D:\TY_AXM25_DOE\TY_AXM25_DOE\SimpleArmMachine.cs	71	作用中
錯誤	CS1061	'MachineComponent' 未包含 'GetOutput' 的定義，也找不到可接受類型 'MachineComponent' 第一個引數的可存取擴充方法 'GetOutput' (是否遺漏 using 指示詞或組件參考?)	TY_AXM25_DOE	D:\TY_AXM25_DOE\TY_AXM25_DOE\SimpleArmMachine.cs	73	作用中
錯誤	CS1061	'MachineComponent' 未包含 'GetOutput' 的定義，也找不到可接受類型 'MachineComponent' 第一個引數的可存取擴充方法 'GetOutput' (是否遺漏 using 指示詞或組件參考?)	TY_AXM25_DOE	D:\TY_AXM25_DOE\TY_AXM25_DOE\SimpleArmMachine.cs	76	作用中
錯誤	CS1061	'MachineComponent' 未包含 'GetInput' 的定義，也找不到可接受類型 'MachineComponent' 第一個引數的可存取擴充方法 'GetInput' (是否遺漏 using 指示詞或組件參考?)	TY_AXM25_DOE	D:\TY_AXM25_DOE\TY_AXM25_DOE\SimpleArmMachine.cs	117	作用中
錯誤	CS1061	'MachineComponent' 未包含 'GetInput' 的定義，也找不到可接受類型 'MachineComponent' 第一個引數的可存取擴充方法 'GetInput' (是否遺漏 using 指示詞或組件參考?)	TY_AXM25_DOE	D:\TY_AXM25_DOE\TY_AXM25_DOE\SimpleArmMachine.cs	123	作用中
錯誤	CS1061	'MachineComponent' 未包含 'GetInput' 的定義，也找不到可接受類型 'MachineComponent' 第一個引數的可存取擴充方法 'GetInput' (是否遺漏 using 指示詞或組件參考?)	TY_AXM25_DOE	D:\TY_AXM25_DOE\TY_AXM25_DOE\SimpleArmMachine.cs	123	作用中
錯誤	CS1061	'MachineComponent' 未包含 'GetOutput' 的定義，也找不到可接受類型 'MachineComponent' 第一個引數的可存取擴充方法 'GetOutput' (是否遺漏 using 指示詞或組件參考?)	TY_AXM25_DOE	D:\TY_AXM25_DOE\TY_AXM25_DOE\SimpleArmMachine.cs	128	作用中
錯誤	CS1061	'MachineComponent' 未包含 'GetInput' 的定義，也找不到可接受類型 'MachineComponent' 第一個引數的可存取擴充方法 'GetInput' (是否遺漏 using 指示詞或組件參考?)	TY_AXM25_DOE	D:\TY_AXM25_DOE\TY_AXM25_DOE\SimpleArmMachine.cs	134	作用中
錯誤	CS1061	'MachineComponent' 未包含 'GetInput' 的定義，也找不到可接受類型 'MachineComponent' 第一個引數的可存取擴充方法 'GetInput' (是否遺漏 using 指示詞或組件參考?)	TY_AXM25_DOE	D:\TY_AXM25_DOE\TY_AXM25_DOE\SimpleArmMachine.cs	134	作用中
錯誤	CS1061	'MachineComponent' 未包含 'GetInput' 的定義，也找不到可接受類型 'MachineComponent' 第一個引數的可存取擴充方法 'GetInput' (是否遺漏 using 指示詞或組件參考?)	TY_AXM25_DOE	D:\TY_AXM25_DOE\TY_AXM25_DOE\SimpleArmMachine.cs	148	作用中
錯誤	CS1061	'MachineComponent' 未包含 'GetInput' 的定義，也找不到可接受類型 'MachineComponent' 第一個引數的可存取擴充方法 'GetInput' (是否遺漏 using 指示詞或組件參考?)	TY_AXM25_DOE	D:\TY_AXM25_DOE\TY_AXM25_DOE\SimpleArmMachine.cs	148	作用中
錯誤	CS1061	'MachineComponent' 未包含 'GetOutput' 的定義，也找不到可接受類型 'MachineComponent' 第一個引數的可存取擴充方法 'GetOutput' (是否遺漏 using 指示詞或組件參考?)	TY_AXM25_DOE	D:\TY_AXM25_DOE\TY_AXM25_DOE\SimpleArmMachine.cs	157	作用中
錯誤	CS1061	'MachineComponent' 未包含 'GetOutput' 的定義，也找不到可接受類型 'MachineComponent' 第一個引數的可存取擴充方法 'GetOutput' (是否遺漏 using 指示詞或組件參考?)	TY_AXM25_DOE	D:\TY_AXM25_DOE\TY_AXM25_DOE\SimpleArmMachine.cs	163	作用中
錯誤	CS1061	'MachineComponent' 未包含 'GetOutput' 的定義，也找不到可接受類型 'MachineComponent' 第一個引數的可存取擴充方法 'GetOutput' (是否遺漏 using 指示詞或組件參考?)	TY_AXM25_DOE	D:\TY_AXM25_DOE\TY_AXM25_DOE\SimpleArmMachine.cs	165	作用中
錯誤	CS1061	'MachineComponent' 未包含 'GetOutput' 的定義，也找不到可接受類型 'MachineComponent' 第一個引數的可存取擴充方法 'GetOutput' (是否遺漏 using 指示詞或組件參考?)	TY_AXM25_DOE	D:\TY_AXM25_DOE\TY_AXM25_DOE\SimpleArmMachine.cs	202	作用中
錯誤	CS1061	'MachineComponent' 未包含 'GetOutput' 的定義，也找不到可接受類型 'MachineComponent' 第一個引數的可存取擴充方法 'GetOutput' (是否遺漏 using 指示詞或組件參考?)	TY_AXM25_DOE	D:\TY_AXM25_DOE\TY_AXM25_DOE\SimpleArmMachine.cs	203	作用中
錯誤	CS0117	'AlarmState' 未包含 'None' 的定義	TY_AXM25_DOE	D:\TY_AXM25_DOE\TY_AXM25_DOE\TY_AXM25Form.cs	28	作用中
錯誤	CS1061	'KeyValuePair<string, OutputControl>' 未包含 'DeviceType' 的定義，也找不到可接受類型 'KeyValuePair<string, OutputControl>' 第一個引數的可存取擴充方法 'DeviceType' (是否遺漏 using 指示詞或組件參考?)	TY_AXM25_DOE	D:\TY_AXM25_DOE\TY_AXM25_DOE\TY_AXM25Form.cs	53	作用中
錯誤	CS1061	'KeyValuePair<string, OutputControl>' 未包含 'DeviceType' 的定義，也找不到可接受類型 'KeyValuePair<string, OutputControl>' 第一個引數的可存取擴充方法 'DeviceType' (是否遺漏 using 指示詞或組件參考?)	TY_AXM25_DOE	D:\TY_AXM25_DOE\TY_AXM25_DOE\TY_AXM25Form.cs	67	作用中
錯誤	CS1061	'MachineComponent' 未包含 'GetInputStatus' 的定義，也找不到可接受類型 'MachineComponent' 第一個引數的可存取擴充方法 'GetInputStatus' (是否遺漏 using 指示詞或組件參考?)	TY_AXM25_DOE	D:\TY_AXM25_DOE\TY_AXM25_DOE\TY_AXM25Form.cs	144	作用中
錯誤	CS1061	'MachineComponent' 未包含 'GetInputStatus' 的定義，也找不到可接受類型 'MachineComponent' 第一個引數的可存取擴充方法 'GetInputStatus' (是否遺漏 using 指示詞或組件參考?)	TY_AXM25_DOE	D:\TY_AXM25_DOE\TY_AXM25_DOE\TY_AXM25Form.cs	145	作用中
錯誤	CS1061	'MachineComponent' 未包含 'GetOutputStatus' 的定義，也找不到可接受類型 'MachineComponent' 第一個引數的可存取擴充方法 'GetOutputStatus' (是否遺漏 using 指示詞或組件參考?)	TY_AXM25_DOE	D:\TY_AXM25_DOE\TY_AXM25_DOE\TY_AXM25Form.cs	147	作用中
錯誤	CS1061	'MachineComponent' 未包含 'GetInputStatus' 的定義，也找不到可接受類型 'MachineComponent' 第一個引數的可存取擴充方法 'GetInputStatus' (是否遺漏 using 指示詞或組件參考?)	TY_AXM25_DOE	D:\TY_AXM25_DOE\TY_AXM25_DOE\TY_AXM25Form.cs	153	作用中
錯誤	CS1061	'MachineComponent' 未包含 'GetInputStatus' 的定義，也找不到可接受類型 'MachineComponent' 第一個引數的可存取擴充方法 'GetInputStatus' (是否遺漏 using 指示詞或組件參考?)	TY_AXM25_DOE	D:\TY_AXM25_DOE\TY_AXM25_DOE\TY_AXM25Form.cs	153	作用中
錯誤	CS1061	'MachineComponent' 未包含 'GetInputStatus' 的定義，也找不到可接受類型 'MachineComponent' 第一個引數的可存取擴充方法 'GetInputStatus' (是否遺漏 using 指示詞或組件參考?)	TY_AXM25_DOE	D:\TY_AXM25_DOE\TY_AXM25_DOE\TY_AXM25Form.cs	171	作用中
錯誤	CS1061	'MachineComponent' 未包含 'SetInputStatus' 的定義，也找不到可接受類型 'MachineComponent' 第一個引數的可存取擴充方法 'SetInputStatus' (是否遺漏 using 指示詞或組件參考?)	TY_AXM25_DOE	D:\TY_AXM25_DOE\TY_AXM25_DOE\TY_AXM25Form.cs	172	作用中
錯誤	CS1061	'MachineComponent' 未包含 'GetInputStatus' 的定義，也找不到可接受類型 'MachineComponent' 第一個引數的可存取擴充方法 'GetInputStatus' (是否遺漏 using 指示詞或組件參考?)	TY_AXM25_DOE	D:\TY_AXM25_DOE\TY_AXM25_DOE\TY_AXM25Form.cs	178	作用中
錯誤	CS1061	'MachineComponent' 未包含 'SetInputStatus' 的定義，也找不到可接受類型 'MachineComponent' 第一個引數的可存取擴充方法 'SetInputStatus' (是否遺漏 using 指示詞或組件參考?)	TY_AXM25_DOE	D:\TY_AXM25_DOE\TY_AXM25_DOE\TY_AXM25Form.cs	179	作用中
