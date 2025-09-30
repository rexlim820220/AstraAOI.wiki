手臂需要將放在位置A的物品夾起來, 移動到位置B,  相機拍照後, 再移動到位置C, 把物品放下，接著報警請人員拿走位置C上的物品, 重複上述動作直到完成。

```
using SharedLibraries.Core.Data;
using SharedLibraries.Hardware.IO;
using System;
using System.Collections.Generic;
using System.IO;
using System.Linq;
using System.Threading.Tasks;

namespace TestCsharpMotion
{
    public class InputControl
    {
        private readonly IIOCard _ioCard;
        public string Name { get; }
        public byte Bit { get; }

        public InputControl(string name, byte bit, IIOCard ioCard)
        {
            Name = name;
            Bit = bit;
            _ioCard = ioCard;
        }

        public async Task<bool> ReadStateAsync()
        {
            var result = await _ioCard.ReadInputBitAsync(0, Bit);
            return result.IsSuccess ? result.Value : false;
        }
    }

    public class OutputControl
    {
        private readonly IIOCard _ioCard;
        public string Name { get; }
        public byte Bit { get; }

        public OutputControl(string name, byte bit, IIOCard ioCard)
        {
            Name = name;
            Bit = bit;
            _ioCard = ioCard;
        }

        public async Task<ErrorCode> SetStateAsync(bool state)
        {
            return await _ioCard.WriteOutputBitAsync(0, Bit, state);
        }
    }

    public class IOManager
    {
        private readonly IIOCard _ioCard;
        public Dictionary<string, InputControl> DigitalInputCollection { get; } = new();
        public Dictionary<string, OutputControl> DigitalOutputCollection { get; } = new();

        public IOManager(string csvPath, IIOCard ioCard)
        {
            _ioCard = ioCard ?? throw new ArgumentNullException(nameof(ioCard));
            LoadIOTable(csvPath);
        }

        private void LoadIOTable(string csvPath)
        {
            if (!File.Exists(csvPath))
                throw new FileNotFoundException($"IOTable.csv not found at {csvPath}");

            try
            {
                var lines = File.ReadAllLines(csvPath).Skip(1); // Skip header
                foreach (var line in lines)
                {
                    var parts = line.Split(',').Select(p => p.Trim()).ToArray();
                    if (parts.Length < 4) continue;

                    string name = parts[0];
                    byte bit = byte.Parse(parts[1]);
                    bool isInput = parts[2].Equals("I", StringComparison.OrdinalIgnoreCase);

                    if (isInput)
                        DigitalInputCollection[name] = new InputControl(name, bit, _ioCard);
                    else
                        DigitalOutputCollection[name] = new OutputControl(name, bit, _ioCard);
                }
            }
            catch (Exception ex)
            {
                throw new InvalidOperationException($"Failed to load IOTable.csv: {ex.Message}", ex);
            }
        }

        public async Task<bool> HasItemAtPositionAsync(string sensorName)
        {
            return DigitalInputCollection.TryGetValue(sensorName, out var input)
                ? await input.ReadStateAsync()
                : false;
        }

        public async Task<ErrorCode> TriggerAlarmAsync(string buzzerName)
        {
            if (DigitalOutputCollection.TryGetValue(buzzerName, out var output))
                return await output.SetStateAsync(true);
            return ErrorCode.InvalidPortOrBit;
        }
    }
}
```