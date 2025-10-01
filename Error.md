```
using SharedLibraries.Core.Data;
using SharedLibraries.Hardware.IO;
using System;
using System.Drawing;
using System.Linq;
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
        private readonly StateMachine _stateMachine;
        private readonly CancellationTokenSource _cts = new();
        private Label _lblGripperStatus;
        private Label _lblPositionASensor;
        private Label _lblPositionCSensor;
        private Label _lblCameraStatus;
        private Label _lblBuzzerStatus;
        private TextBox _txtLog;
        private Button _btnStart;
        private Button _btnStop;
        private Button _btnSimulateItemA;
        private Button _btnSimulateItemC;

        public Assem_Form(IOManager ioManager, ArmController armController, SensorManager sensorManager)
        {
            _ioManager = ioManager ?? throw new ArgumentNullException(nameof(ioManager));
            _armController = armController ?? throw new ArgumentNullException(nameof(armController));
            _sensorManager = sensorManager ?? throw new ArgumentNullException(nameof(sensorManager));
            _stateMachine = new StateMachine(_ioManager, _armController, _sensorManager, Log);
            InitializeComponent();
        }

        private void InitializeComponent()
        {
            this.Text = "Automation Control UI";
            this.Size = new System.Drawing.Size(800, 600);

            var ioPanel = new FlowLayoutPanel
            {
                Dock = DockStyle.Left,
                Width = 200,
                AutoScroll = true
            };
            this.Controls.Add(ioPanel);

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

            _btnSimulateItemA = new Button
            {
                Text = "Simulate Item A On/Off",
                Size = new System.Drawing.Size(150, 30),
                Location = new System.Drawing.Point(220, 100)
            };
            _btnSimulateItemA.Click += BtnSimulateItemA_Click;
            this.Controls.Add(_btnSimulateItemA);

            _btnSimulateItemC = new Button
            {
                Text = "Simulate Item C On/Off",
                Size = new System.Drawing.Size(150, 30),
                Location = new System.Drawing.Point(220, 140)
            };
            _btnSimulateItemC.Click += BtnSimulateItemC_Click;
            this.Controls.Add(_btnSimulateItemC);

            _lblGripperStatus = new Label
            {
                Text = "Gripper: Unknown",
                Size = new System.Drawing.Size(200, 20),
                Location = new System.Drawing.Point(220, 180)
            };
            this.Controls.Add(_lblGripperStatus);

            _lblPositionASensor = new Label
            {
                Text = "Position A Sensor: Unknown",
                Size = new System.Drawing.Size(200, 20),
                Location = new System.Drawing.Point(220, 210)
            };
            this.Controls.Add(_lblPositionASensor);

            _lblPositionCSensor = new Label
            {
                Text = "Position C Sensor: Unknown",
                Size = new System.Drawing.Size(200, 20),
                Location = new System.Drawing.Point(220, 240)
            };
            this.Controls.Add(_lblPositionCSensor);

            _lblCameraStatus = new Label
            {
                Text = "Camera: Idle",
                Size = new System.Drawing.Size(200, 20),
                Location = new System.Drawing.Point(220, 270)
            };
            this.Controls.Add(_lblCameraStatus);

            _lblBuzzerStatus = new Label
            {
                Text = "Buzzer: Off",
                Size = new System.Drawing.Size(200, 20),
                Location = new System.Drawing.Point(220, 300)
            };
            this.Controls.Add(_lblBuzzerStatus);

            _txtLog = new TextBox
            {
                Multiline = true,
                ScrollBars = ScrollBars.Vertical,
                Size = new System.Drawing.Size(560, 260),
                Location = new System.Drawing.Point(220, 330),
                ReadOnly = true
            };
            this.Controls.Add(_txtLog);

            this.Load += Assem_Form_Load;
        }

        private async void Assem_Form_Load(object sender, EventArgs e)
        {
            foreach (var input in _ioManager.DigitalInputCollection)
            {
                var label = new Label
                {
                    Text = $"{input.Key}: Unknown",
                    Size = new System.Drawing.Size(180, 20),
                    Tag = input.Key,
                    ForeColor = input.DeviceType switch
                    {
                        "pressureSensorLB_" => Color.Red,
                        "cylinderCTRL_" => Color.Blue,
                        _ => Color.Black
                    }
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
                button.Click += async (s, ev) => await ToggleOutputAsync(output.Key);
                this.Controls.OfType<FlowLayoutPanel>().First().Controls.Add(button);
            }

            var timer = new System.Windows.Forms.Timer { Interval = 500 };
            timer.Tick += async (s, ev) => await UpdateAllStatusesAsync();
            timer.Start();
        }

        private async Task UpdateAllStatusesAsync()
        {
            _lblGripperStatus.Text = $"Gripper: {(_armController.IsGripperClosed ? "Closed" : "Open")}, State: {_stateMachine.CurrentState}";
            _lblPositionASensor.Text = $"Position A Sensor: {(await _ioManager.HasItemAtPositionAsync("Upper_In_Sensor") ? "On" : "Off")}";
            _lblPositionCSensor.Text = $"Position C Sensor: {(await _ioManager.HasItemAtPositionAsync("Upper_Out_Sensor") ? "On" : "Off")}";
            _lblCameraStatus.Text = "Camera: Idle";
            _lblBuzzerStatus.Text = $"Buzzer: {(await _ioManager.DigitalOutputCollection["Safety_Buzzer"].ReadStateAsync() ? "On" : "Off")}";

            // 檢查安全狀態
            if (await _ioManager.HasItemAtPositionAsync("Safety_EmergencyStop"))
                Log("Emergency Stop triggered!");
            if (await _ioManager.HasItemAtPositionAsync("Safety_DoorSensor"))
                Log("Safety Door opened!");

            foreach (Control control in this.Controls.OfType<FlowLayoutPanel>().First().Controls)
            {
                if (control is Label label && label.Tag is string sensorName)
                {
                    label.Text = $"{sensorName}: {(await _ioManager.HasItemAtPositionAsync(sensorName) ? "On" : "Off")}";
                }
            }
        }

        private async Task ToggleOutputAsync(string outputName)
        {
            if (_ioManager.DigitalOutputCollection.TryGetValue(outputName, out var output))
            {
                var result = await output.SetStateAsync(true);
                if (result != ErrorCode.Success)
                    Log($"Failed to toggle {outputName}: {ErrorMessage.GetErrorMessage(result)}");
                else
                    Log($"{outputName} toggled");
            }
        }

        private async void BtnStart_Click(object sender, EventArgs e)
        {
            if (await _ioManager.HasItemAtPositionAsync("Safety_EmergencyStop"))
            {
                Log("Cannot start: Emergency Stop is active");
                return;
            }
            if (await _ioManager.HasItemAtPositionAsync("Safety_DoorSensor"))
            {
                Log("Cannot start: Safety Door is open");
                return;
            }

            _btnStart.Enabled = false;
            _btnStop.Enabled = true;
            await _stateMachine.RunAsync(_cts.Token);
            _btnStart.Enabled = true;
            _btnStop.Enabled = false;
        }

        private void BtnStop_Click(object sender, EventArgs e)
        {
            _cts.Cancel();
            _cts.Dispose();
            _cts = new CancellationTokenSource();
            Log("Process stopped");
        }

        private void BtnSimulateItemA_Click(object sender, EventArgs e)
        {
            if (_ioManager.DigitalInputCollection.TryGetValue("Upper_In_Sensor", out var input))
            {
                var ioCard = _ioManager.GetIOCard();
                if (ioCard is VirtualIOCard virtualCard)
                {
                    bool currentState = virtualCard.GetInputState(input.CardIndex, input.Port, input.Bit);
                    virtualCard.SetInputState(input.CardIndex, input.Port, input.Bit, !currentState);
                    Log($"Position A Sensor set to {(!currentState ? "On" : "Off")}");
                }
            }
        }

        private void BtnSimulateItemC_Click(object sender, EventArgs e)
        {
            if (_ioManager.DigitalInputCollection.TryGetValue("Upper_Out_Sensor", out var input))
            {
                var ioCard = _ioManager.GetIOCard();
                if (ioCard is VirtualIOCard virtualCard)
                {
                    bool currentState = virtualCard.GetInputState(input.CardIndex, input.Port, input.Bit);
                    virtualCard.SetInputState(input.CardIndex, input.Port, input.Bit, !currentState);
                    Log($"Position C Sensor set to {(!currentState ? "On" : "Off")}");
                }
            }
        }

        private void Log(string message)
        {
            _txtLog.AppendText($"{DateTime.Now:yyyy-MM-dd HH:mm:ss}: {message}{Environment.NewLine}");
        }
    }
}
```