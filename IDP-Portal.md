這兩個部分也幫我改一下，好嗎?

```
foreach (var output in _ioManager.DigitalOutputCollection)
            {
                if (output.DeviceType == "cylinderCTRL_")
                {
                    var cylinder = new MtdComponent.CylinderControl
                    {
                        Name = $"cylinderCTRL_{output.Key}",
                        CylinderDisplayText = output.Key switch
                        {
                            "Gripper" => "夾爪",
                            _ => output.Key
                        },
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
                        OutputCheckBoxText = output.Key switch
                        {
                            "Safety_Buzzer" => "報警器",
                            _ => output.Key
                        },
                        OutputCheckBoxOffText = "OFF",
                        OutputCheckBoxOnText = "ON",
                        OutputCheckBoxTextAlign = System.Drawing.ContentAlignment.MiddleCenter,
                        Location = new System.Drawing.Point(20, 20 + 40 * dioPage.Controls.Count),
                        Size = new System.Drawing.Size(150, 30),
                    };
                    dioPage.Controls.Add(checkbox);
                }
            }
```