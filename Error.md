```

TestCsharpMotion\Assem_Form.cs:152:            _lblPositionASensor.Text = $"Position A Sensor: {(await _ioManager.HasItemAtPositionAsync("PositionA_Sensor") ? "On" : "Off")}";
TestCsharpMotion\Assem_Form.cs:153:            _lblPositionCSensor.Text = $"Position C Sensor: {(await _ioManager.HasItemAtPositionAsync("PositionC_Sensor") ? "On" : "Off")}";
TestCsharpMotion\Assem_Form.cs:161:                    label.Text = $"{sensorName}: {(await _ioManager.HasItemAtPositionAsync(sensorName) ? "On" : "Off")}";
TestCsharpMotion\Assem_Form.cs:200:                    if (await _ioManager.HasItemAtPositionAsync("PositionA_Sensor"))
TestCsharpMotion\IOManager.cs:91:        public async Task<bool> HasItemAtPositionAsync(string sensorName)
TestCsharpMotion\SensorManager.cs:20:            return await _ioManager.HasItemAtPositionAsync(sensorName);
TestCsharpMotion\StateMachine.cs:46:                            if (await _ioManager.HasItemAtPositionAsync("PositionA_Sensor"))
TestCsharpMotion\StateMachine.cs:128:                            while (await _ioManager.HasItemAtPositionAsync("PositionC_Sensor") && !cancellationToken.IsCancellationRequested)
```