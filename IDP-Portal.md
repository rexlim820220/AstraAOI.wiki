```
private void Assem_Form_Load(object sender, EventArgs e)
{
    // 動態生成 I/O 元件
    foreach (var input in _ioManager.DigitalInputCollection)
    {
        var label = new IoControl.InputLabel
        {
            Name = $"inputLB_{input.Key}",
            InputLabelText = GetInputLabelText(input.Key)
        };
    }
}

private string GetInputLabelText(string key)
{
    switch (key)
    {
        case "Safety_EmergencyStop":
            return "急停";
        case "Safety_DoorSensor":
            return "安全門";
        case "Upper_In_Sensor":
            return "位置 A 感測器";
        case "Upper_Out_Sensor":
            return "位置 C 感測器";
        default:
            return key;
    }
}
```