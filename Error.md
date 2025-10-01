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
        public int CardIndex { get; }
        public int Port { get; }
        public byte Bit { get; }

        public InputControl(string name, int cardIndex, int port, byte bit, IIOCard ioCard)
        {
            Name = name;
            CardIndex = cardIndex;
            Port = port;
            Bit = bit;
            _ioCard = ioCard;
        }

        public async Task<bool> ReadStateAsync()
        {
            var result = await _ioCard.ReadInputBitAsync(CardIndex, Port, Bit);
            return result.IsSuccess ? result.Value : false;
        }
    }

    public class OutputControl
    {
        private readonly IIOCard _ioCard;
        public string Name { get; }
        public int CardIndex { get; }
        public int Port { get; }
        public byte Bit { get; }

        public OutputControl(string name, int cardIndex, int port, byte bit, IIOCard ioCard)
        {
            Name = name;
            CardIndex = cardIndex;
            Port = port;
            Bit = bit;
            _ioCard = ioCard;
        }

        public async Task<ErrorCode> SetStateAsync(bool state)
        {
            return await _ioCard.WriteOutputBitAsync(CardIndex, Port, Bit, state);
        }

        public async Task<bool> ReadStateAsync()
        {
            var result = await _ioCard.ReadOutputBitAsync(CardIndex, Port, Bit);
            return result.IsSuccess ? result.Value : false;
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
                var lines = File.ReadAllLines(csvPath).Skip(1); // 跳過標頭
                foreach (var line in lines)
                {
                    var parts = line.Split(',').Select(p => p.Trim()).ToArray();
                    if (parts.Length < 5) continue; // 確保有 5 欄

                    string key = parts[0];
                    int cardIndex = int.Parse(parts[1]);
                    bool isInput = parts[2].Equals("I", StringComparison.OrdinalIgnoreCase);
                    int port = int.Parse(parts[3]);
                    byte bit = byte.Parse(parts[4]);

                    if (isInput)
                        DigitalInputCollection[key] = new InputControl(key, cardIndex, port, bit, _ioCard);
                    else
                        DigitalOutputCollection[key] = new OutputControl(key, cardIndex, port, bit, _ioCard);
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

        public IIOCard GetIOCard() => _ioCard;
    }
}
```