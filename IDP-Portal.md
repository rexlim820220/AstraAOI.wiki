我剛剛有說過，`IOTable.csv`和`xxxForm.Designer.cs`裡面的欄位名稱是要對得起來的，而這些名稱不是無中生有的，都是嚴謹的定義在`SharedLibraries/mtd-share-lib-mtdcomponent/IOComponents.cs`內的。

在比較了你重新生成的'xxxForm.Designer.cs`和`IOTable.csv`內的差異後，我還是發現兩者無法align。以下是你之前生成給我的`IOTable.csv`的內容:


Key | CardIndex | DI/DO | Port | Bit | DeviceType
-- | -- | -- | -- | -- | --
Safety_EmergencyStop | 0 | I | 0 | 0 | inputLB_ |  
Safety_DoorSensor | 0 | I | 0 | 1 | inputLB_ |  
Safety_Total_2In_PressureSensor_Arrive | 0 | I | 0 | 2 | pressureSensorLB_
Safety_Total_2In_PressureSensor_Warn | 0 | I | 0 | 3 | pressureSensorLB_
Start_Button_Input | 0 | I | 0 | 4 | inputLB_ |  
Reset_Button_Input | 0 | I | 0 | 5 | inputLB_ |  
Pause_Button_Input | 0 | I | 0 | 6 | inputLB_ |  
Stop_Button_Input | 0 | I | 0 | 7 | inputLB_ |  
Upper_In_Sensor | 0 | I | 1 | 0 | inputLB_ |  
Upper_Buffer_Sensor | 0 | I | 1 | 1 | inputLB_ |  
Upper_Work_Sensor | 0 | I | 1 | 2 | inputLB_ |  
Upper_Out_Sensor | 0 | I | 1 | 3 | inputLB_ |  
[C0_I012] | 0 | I | 1 | 4 | None |  
Upper_BufferStoper_Sensor | 0 | I | 1 | 5 | inputLB_ |  
Lower_In_Sensor | 0 | I | 1 | 6 | inputLB_ |  
Lower_Out_Sensor | 0 | I | 1 | 7 | inputLB_ |  
UpperBuffer_Dis_2In2Out_Cylinder_Out | 0 | I | 2 | 0 | cylinderCTRL_
UpperBuffer_Dis_2In2Out_Cylinder_In | 0 | I | 2 | 1 | cylinderCTRL_
UpperWorkspace_Dis_2In2Out_Cylinder_Out | 0 | I | 2 | 2 | cylinderCTRL_
UpperWorkspace_Dis_2In2Out_Cylinder_In | 0 | I | 2 | 3 | cylinderCTRL_
UpperWorkspace_Up_2In2Out_Cylinder_Out | 0 | I | 2 | 4 | cylinderCTRL_
UpperWorkspace_Up_2In2Out_Cylinder_In | 0 | I | 2 | 5 | cylinderCTRL_
Upper_Vehicle_R_Sensor | 0 | I | 2 | 6 | inputLB_ |  
Upper_Vehicle_L_Sensor | 0 | I | 2 | 7 | inputLB_ |  
PCBFeeder_HandShake_Ready_In | 0 | I | 3 | 0 | inputLB_ |  
Gripper | 0 | O | 0 | 0 | cylinderCTRL_
Safety_Buzzer | 0 | O | 0 | 1 | outputLB_

現在，你要決定要保留哪個。因為我有說過我原本給你重構前的`AXM25Form.Designer.cs`的內容是正確，可以跑起來的，所以盡量用它有的名稱去找我們需要的元件吧。順便幫我更新`IOTable.csv`的內容，謝謝。