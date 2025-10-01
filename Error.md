```
    public class VirtualIOCard : IIOCard
    {
        private readonly byte[] _virtualInputPorts = new byte[256];
        private readonly byte[] _virtualOutputPorts = new byte[256];
        private readonly Dictionary<(int cardIndex, int port, int bit), bool> _inputStates = new();
        private readonly Dictionary<(int cardIndex, int port, int bit), bool> _outputStates = new();

        public Task<ErrorCode> InitializeAsync(int cardIndex)
        {
            // Simulate initialization
            Array.Clear(_virtualInputPorts, 0, _virtualInputPorts.Length);
            Array.Clear(_virtualOutputPorts, 0, _virtualOutputPorts.Length);
            return Task.FromResult(ErrorCode.Success);
        }
        public Task<IOResult<byte[]>> ReadAllInputPortAsync(int bufferSize)
        {
            byte[] values = new byte[bufferSize];
            Array.Copy(_virtualInputPorts, values, Math.Min(bufferSize, _virtualInputPorts.Length));
            return Task.FromResult(new IOResult<byte[]>(ErrorCode.Success, values));
        }
    }
}
```