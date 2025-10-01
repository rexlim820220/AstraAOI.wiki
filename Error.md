```
using SharedLibraries.Core.Data;
using System.Collections.Generic;
using System.Threading.Tasks;

namespace SharedLibraries.Hardware.IO
{
    public class VirtualIOCard : IIOCard
    {
        private readonly Dictionary<(int cardIndex, int port, int bit), bool> _inputStates = new();
        private readonly Dictionary<(int cardIndex, int port, int bit), bool> _outputStates = new();

        public async Task<IOResult<bool>> ReadInputBitAsync(int cardIndex, int port, int bit)
        {
            await Task.CompletedTask;
            bool state = _inputStates.TryGetValue((cardIndex, port, bit), out var value) ? value : false;
            return IOResult<bool>.Success(state);
        }

        public async Task<ErrorCode> WriteOutputBitAsync(int cardIndex, int port, int bit, bool state)
        {
            await Task.CompletedTask;
            _outputStates[(cardIndex, port, bit)] = state;
            return ErrorCode.Success;
        }

        public async Task<IOResult<bool>> ReadOutputBitAsync(int cardIndex, int port, int bit)
        {
            await Task.CompletedTask;
            bool state = _outputStates.TryGetValue((cardIndex, port, bit), out var value) ? value : false;
            return IOResult<bool>.Success(state);
        }

        public void SetInputState(int cardIndex, int port, int bit, bool state)
        {
            _inputStates[(cardIndex, port, bit)] = state;
        }

        public bool GetInputState(int cardIndex, int port, int bit)
        {
            return _inputStates.TryGetValue((cardIndex, port, bit), out var value) ? value : false;
        }
    }
}
```