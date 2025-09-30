手臂需要將放在位置A的物品夾起來, 移動到位置B,  相機拍照後, 再移動到位置C, 把物品放下，接著報警請人員拿走位置C上的物品, 重複上述動作直到完成。

```
using SharedLibraries.Core.Data;
using SharedLibraries.Hardware.IO;
using System;
using System.Threading;
using System.Threading.Tasks;
using System.Windows.Forms;

namespace TestCsharpMotion
{
    public partial class Assem_Form : Form
    {
        private readonly IOManager _ioManager;
        private readonly ArmController _armController;
        private readonly SensorManager _sensorManager;
        private readonly CancellationTokenSource _cts = new();
        private Label _lblGripperStatus;
        private Label _lblPositionASensor;
        private Label _lblPositionCSensor;
        private Label _lblCameraStatus;
        private Label _lblBuzzerStatus;
        private TextBox _txtLog;
        private Button _btnStart;
        private Button _btnStop;

        public Assem_Form(IOManager ioManager, ArmController armController, SensorManager sensorManager)
        {
            _ioManager = ioManager ?? throw new ArgumentNullException(nameof(ioManager));
            _armController = armController ?? throw new ArgumentNullException(nameof(armController));
            _sensorManager = sensorManager ?? throw new ArgumentNullException(nameof(sensorManager));
            InitializeComponent();
        }

        private void InitializeComponent()
        {
            this.Text = "Automation Control UI";
            this.Size = new System.Drawing.Size(800, 600);

            // 左側：I/O 狀態面板
            var ioPanel = new FlowLayoutPanel
            {
                Dock = DockStyle.Left,
                Width = 200,
                AutoScroll = true
            };
            this.Controls.Add(ioPanel);

            // 中間：控制按鈕
            _btnStart = new Button
            {
                Text = "Start Process",
                Size = new System.Drawing.Size(100, 30),
                Location = new System.Drawing.Point(220, 20)
            };
            _btnStart.Click += BtnStart_Click;
            this.Controls.Add(_btnStart);

            _btnStop = new Button
            {
                Text = "Stop Process",
                Size = new System.Drawing.Size(100, 30),
                Location = new System.Drawing.Point(220, 60),
                Enabled = false
            };
            _btnStop.Click += BtnStop_Click;
            this.Controls.Add(_btnStop);

            // 狀態標籤
            _lblGripperStatus = new Label
            {
                Text = "Gripper: Unknown",
                Size = new System.Drawing.Size(200, 20),
                Location = new System.Drawing.Point(220, 100)
            };
            this.Controls.Add(_lblGripperStatus);

            _lblPositionASensor = new Label
            {
                Text = "Position A Sensor: Unknown",
                Size = new System.Drawing.Size(200, 20),
                Location = new System.Drawing.Point(220, 130)
            };
            this.Controls.Add(_lblPositionASensor);

            _lblPositionCSensor = new Label
            {
                Text = "Position C Sensor: Unknown",
                Size = new System.Drawing.Size(200, 20),
                Location = new System.Drawing.Point(220, 160)
            };
            this.Controls.Add(_lblPositionCSensor);

            _lblCameraStatus = new Label
            {
                Text = "Camera: Idle",
                Size = new System.Drawing.Size(200, 20),
                Location = new System.Drawing.Point(220, 190)
            };
            this.Controls.Add(_lblCameraStatus);

            _lblBuzzerStatus = new Label
            {
                Text = "Buzzer: Off",
                Size = new System.Drawing.Size(200, 20),
                Location = new System.Drawing.Point(220, 220)
            };
            this.Controls.Add(_lblBuzzerStatus);

            // 底部：日誌區域
            _txtLog = new TextBox
            {
                Multiline = true,
                ScrollBars = ScrollBars.Vertical,
                Size = new System.Drawing.Size(560, 300),
                Location = new System.Drawing.Point(220, 260),
                ReadOnly = true
            };
            this.Controls.Add(_txtLog);

            // 載入事件
            this.Load += Assem_Form_Load;
        }

        private async void Assem_Form_Load(object sender, EventArgs e)
        {
            // 初始化 I/O 面板
            foreach (var input in _ioManager.DigitalInputCollection)
            {
                var label = new Label
                {
                    Text = $"{input.Key}: Unknown",
                    Size = new System.Drawing.Size(180, 20),
                    Tag = input.Key
                };
                this.Controls.OfType<FlowLayoutPanel>().First().Controls.Add(label);
            }

            foreach (var output in _ioManager.DigitalOutputCollection)
            {
                var button = new Button
                {
                    Text = output.Key,
                    Size = new System.Drawing.Size(180, 30),
                    Tag = output.Key
                };
                button.Click += async (s, e) => await ToggleOutputAsync(output.Key);
                this.Controls.OfType<FlowLayoutPanel>().First().Controls.Add(button);
            }

            // 啟動狀態更新計時器
            var timer = new Timer { Interval = 500 };
            timer.Tick += async (s, e) => await UpdateAllStatusesAsync();
            timer.Start();
        }

        private async Task UpdateAllStatusesAsync()
        {
            _lblGripperStatus.Text = $"Gripper: {(_armController.IsGripperClosed ? "Closed" : "Open")}";
            _lblPositionASensor.Text = $"Position A Sensor: {(await _sensorManager.CheckSensorAsync("PositionA_Sensor") ? "On" : "Off")}";
            _lblPositionCSensor.Text = $"Position C Sensor: {(await _sensorManager.CheckSensorAsync("PositionC_Sensor") ? "On" : "Off")}";
            _lblCameraStatus.Text = "Camera: Idle"; // 假設相機狀態，實際需從 Vision 模組獲取
            _lblBuzzerStatus.Text = $"Buzzer: {(await _ioManager.DigitalOutputCollection["Safety_Buzzer"].ReadStateAsync() ? "On" : "Off")}";

            foreach (Control control in this.Controls.OfType<FlowLayoutPanel>().First().Controls)
            {
                if (control is Label label && label.Tag is string sensorName)
                {
                    label.Text = $"{sensorName}: {(await _sensorManager.CheckSensorAsync(sensorName) ? "On" : "Off")}";
                }
            }
        }

        private async Task ToggleOutputAsync(string outputName)
        {
            if (_ioManager.DigitalOutputCollection.TryGetValue(outputName, out var output))
            {
                var result = await output.SetStateAsync(true); // 模擬手動觸發
                if (result != ErrorCode.Success)
                    Log($"Failed to toggle {outputName}: {ErrorMessage.GetErrorMessage(result)}");
                else
                    Log($"{outputName} toggled");
            }
        }

        private async void BtnStart_Click(object sender, EventArgs e)
        {
            _btnStart.Enabled = false;
            _btnStop.Enabled = true;
            await RunAutomationProcessAsync(_cts.Token);
        }

        private void BtnStop_Click(object sender, EventArgs e)
        {
            _cts.Cancel();
            _btnStart.Enabled = true;
            _btnStop.Enabled = false;
            Log("Process stopped");
        }

        private async Task RunAutomationProcessAsync(CancellationToken token)
        {
            try
            {
                while (!token.IsCancellationRequested)
                {
                    // 步驟 1：檢查位置 A
                    if (await _sensorManager.CheckSensorAsync("PositionA_Sensor"))
                    {
                        Log("Item detected at Position A");
                        // 步驟 2：移動到位置 A，閉合夾爪
                        await _armController.MoveToPositionAsync("PositionA");
                        var gripperResult = await _armController.CloseGripperAsync();
                        if (gripperResult != ErrorCode.Success)
                        {
                            Log($"Failed to close gripper: {ErrorMessage.GetErrorMessage(gripperResult)}");
                            continue;
                        }

                        // 步驟 3：移動到位置 B，拍照
                        await _armController.MoveToPositionAsync("PositionB");
                        var cameraResult = await _sensorManager.TriggerCameraAsync();
                        if (cameraResult != ErrorCode.Success)
                        {
                            Log($"Failed to trigger camera: {ErrorMessage.GetErrorMessage(cameraResult)}");
                            continue;
                        }

                        // 步驟 4：移動到位置 C，開啟夾爪
                        await _armController.MoveToPositionAsync("PositionC");
                        var openResult = await _armController.OpenGripperAsync();
                        if (openResult != ErrorCode.Success)
                        {
                            Log($"Failed to open gripper: {ErrorMessage.GetErrorMessage(openResult)}");
                            continue;
                        }

                        // 步驟 5：觸發報警
                        var buzzerResult = await _ioManager.TriggerAlarmAsync("Safety_Buzzer");
                        if (buzzerResult != ErrorCode.Success)
                        {
                            Log($"Failed to trigger buzzer: {ErrorMessage.GetErrorMessage(buzzerResult)}");
                            continue;
                        }

                        Log("Cycle completed, waiting for next item...");
                    }
                    else
                    {
                        Log("No item at Position A, waiting...");
                    }

                    await Task.Delay(1000, token); // 模擬循環間隔
                }
            }
            catch (OperationCanceledException)
            {
                // 正常取消
            }
            catch (Exception ex)
            {
                Log($"Error in automation process: {ex.Message}");
                _btnStart.Enabled = true;
                _btnStop.Enabled = false;
            }
        }

        private void Log(string message)
        {
            _txtLog.AppendText($"{DateTime.Now:yyyy-MM-dd HH:mm:ss}: {message}{Environment.NewLine}");
        }
    }
}
```