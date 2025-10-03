我目前在建置時沒有error，但是執行時出現以下錯誤:

1. IOTable中未標明 Gripper的LinkType
2. IOTable中未標明 Safety_Buzzer的LinkType
3. System.Collections.Generic.KeyNotFoundException: 指定的索引鍵不在字典中。於 System.Collections.Generic.Dictionary 2.get_Item(TKey key)於IO.MachineComponent.BuildComponents() 於`D:\TY_AXM25_DOE\TY_AXM25_DOE\IO\MachineComponent.cs:` 行72建立元件異常,請確認所輸入的名字是否與IOTable對應

因此被系統trap進TY_AXM25Form.cs以下的excpetion內了:

```
            // 綁定狀態機事件
            _armMachine.StateChanged += (s, args) =>
            {
                if (InvokeRequired)
                {
                    Invoke((MethodInvoker)delegate
                    {
                        UpdateUI(args.Message);
                    });
                }
                else
                {
                    UpdateUI(args.Message);
                }
            };

```

GUI沒有初始化成功。