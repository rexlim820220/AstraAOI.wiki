
```
using System;
using System.Collections.Generic;
using System.IO;
using MtdFramework;

namespace TestCsharpMotion
{
    public class SimpleIOManager
    {
        private readonly Dictionary<string, IOItem> _inputs = new Dictionary<string, IOItem>();
        private readonly Dictionary<string, IOItem> _outputs = new Dictionary<string, IOItem>();

        public class IOItem
        {
            public string Key { get; set; }
            public int CardIndex { get; set; }
            public string Type { get; set; } // "I" or "O"
            public int Port { get; set; }
            public int Bit { get; set; }
            public string DeviceType { get; set; }
            public bool Status { get; set; }
        }

        public SimpleIOManager()
        {
            LoadIOTable("IOTable.csv");
        }

        private void LoadIOTable(string path)
        {
            var lines = File.ReadAllLines(path);
            foreach (var line in lines.Skip(1)) // Skip header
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

        public bool GetInputStatus(string key)
        {
            return _inputs.TryGetValue(key, out var item) ? item.Status : false;
        }

        public void SetInputStatus(string key, bool status)
        {
            if (_inputs.TryGetValue(key, out var item))
                item.Status = status;
        }

        public bool GetOutputStatus(string key)
        {
            return _outputs.TryGetValue(key, out var item) ? item.Status : false;
        }

        public void SetOutputStatus(string key, bool status)
        {
            if (_outputs.TryGetValue(key, out var item))
                item.Status = status;
        }
    }
}
```