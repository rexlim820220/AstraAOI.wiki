```
foreach (var output in _ioManager.DigitalOutputCollection)
{
    if (output.DeviceType == "cylinderCTRL_")
    {
        var cylinder = new MtdComponent.CylinderControl
        {
            Name = $"cylinderCTRL_{output.Key}",
            CylinderDisplayText = GetCylinderDisplayText(output.Key),
            CheckBoxInText = "開",
            CheckBoxOutText = "夾",
            CheckBoxReleaseText = "Release",
            Location = new System.Drawing.Point(20, 20 + 40 * dioPage.Controls.Count),
            Size = new System.Drawing.Size(150, 96),
        };
        dioPage.Controls.Add(cylinder);
    }
    else if (output.DeviceType == "outputLB_")
    {
        var checkbox = new IoControl.OutputCheckBox
        {
            Name = $"outputCB_{output.Key}",
            OutputCheckBoxText = GetOutputCheckBoxText(output.Key),
            OutputCheckBoxOffText = "OFF",
            OutputCheckBoxOnText = "ON",
            OutputCheckBoxTextAlign = System.Drawing.ContentAlignment.MiddleCenter,
            Location = new System.Drawing.Point(20, 20 + 40 * dioPage.Controls.Count),
            Size = new System.Drawing.Size(150, 30),
        };
        dioPage.Controls.Add(checkbox);
    }
}

private string GetCylinderDisplayText(string key)
{
    switch (key)
    {
        case "Gripper":
            return "夾爪";
        default:
            return key;
    }
}

private string GetOutputCheckBoxText(string key)
{
    switch (key)
    {
        case "Safety_Buzzer":
            return "報警器";
        default:
            return key;
    }
}
```