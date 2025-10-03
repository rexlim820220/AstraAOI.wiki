SimpleIOManager.cs內的第32行報錯了:

```
        private void LoadIOTable(string path)
        {
            var lines = File.ReadAllLines(path);
            foreach (var line in lines.Skip(1)) // <= 'string[]' 未包含 'Skip' 的定義，也找不到可接受類型 'string[]' 第一個引數的可存取擴充方法 'Skip'
            {
                var parts = line.Split(',');
                var item = new IOItem
                {
                    Key = parts[0],
                    CardIndex = int.Parse(parts[1]),
                    Type = parts[2],
                    Port = int.Parse(parts[3]),
                    Bit = int.Parse(parts[4]),
                    DeviceType = parts[5],
                    Status = false
                };
                if (item.Type == "I")
                    _inputs[item.Key] = item;
                else if (item.Type == "O")
                    _outputs[item.Key] = item;
            }
        }

```

理由是'string[]' 未包含 'Skip' 的定義，也找不到可接受類型 'string[]' 第一個引數的可存取擴充方法 'Skip' (是否遺漏 using 指示詞或組件參考?)