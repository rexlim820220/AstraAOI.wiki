在`TY_AXM25Form.cs`中，以下的語法:

```
        private void Assem_Form_Load(object sender, EventArgs e)
        {
            // 動態生成 I/O 元件
            foreach (var input in _ioManager.DigitalInputCollection)
            {
                var label = new IoControl.InputLabel
                {
                    Name = $"inputLB_{input.Key}",
                    InputLabelText = input.Key switch
                    {
                        "Safety_EmergencyStop" => "急停",
                        "Safety_DoorSensor" => "安全門",
                        "Upper_In_Sensor" => "位置 A 感測器",
                        "Upper_Out_Sensor" => "位置 C 感測器",
                        _ => input.Key
                    },
```

觸發了以下的錯誤(CS8370):

```
在 C# 7.3 中無法使用 '遞迴模式' 功能。請使用語言版本 8.0 或更高的版本。
```