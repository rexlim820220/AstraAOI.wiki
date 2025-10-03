```
using System;
using System.Windows.Forms;
using MtdFramework;
using ConfigParameter;
using MtdLibrary;
using AMS.Profile;

namespace TestCsharpMotion
{
    public partial class Assem_Form : MtdFormBase
    {
        private readonly SimpleIOManager _ioManager;
        private readonly SimpleArmMachine _armMachine;
        private readonly SimpleCamera _camera;
        private readonly Ini _config;

        public Assem_Form()
        {
            _config = new Ini("config.ini"); // 假設配置文件存在
            _ioManager = new SimpleIOManager();
            _camera = new SimpleCamera();
            _armMachine = new SimpleArmMachine(_ioManager, _camera);
            InitializeComponent();
        }

        private void Assem_Form_Load(object sender, EventArgs e)
        {
            // 動態生成 I/O 元件
            foreach (var input in _ioManager.DigitalInputCollection)
            {
                var label = new IoControl.InputLabel
                {
                    Name = $"inputLB_{input.Key}",
                    InputLabelText = input.Key switch
                    {
                        "Safety_EmergencyStop" => "急停",
                        "Safety_DoorSensor" => "安全門",
                        "Upper_In_Sensor" => "位置 A 感測器",
                        "Upper_Out_Sensor" => "位置 C 感測器",
                        _ => input.Key
                    },
                    Location = new System.Drawing.Point(20, 20 + 40 * dioPage.Controls.Count),
                    Size = new System.Drawing.Size(150, 30),
                    OffColor = input.Key.StartsWith("Safety_") ? System.Drawing.Color.Red : System.Drawing.Color.Gray,
                    OnColor = input.Key.StartsWith("Safety_") ? System.Drawing.Color.Gray : System.Drawing.Color.ForestGreen,
                    InputLabelTextAlign = System.Drawing.ContentAlignment.MiddleCenter,
                    Font = new System.Drawing.Font("微軟正黑體", 12F, System.Drawing.FontStyle.Bold)
                };
                dioPage.Controls.Add(label);
            }

            foreach (var output in _ioManager.DigitalOutputCollection)
            {
                if (output.DeviceType == "cylinderCTRL_")
                {
                    var cylinder = new MtdComponent.CylinderControl
                    {
                        Name = $"cylinderCTRL_{output.Key}",
                        CylinderDisplayText = output.Key switch
                        {
                            "Gripper" => "夾爪",
                            _ => output.Key
                        },
                        CheckBoxInText = "開",
                        CheckBoxOutText = "夾",
                        CheckBoxReleaseText = "Release",
                        Location = new System.Drawing.Point(20, 20 + 40 * dioPage.Controls.Count),
                        Size = new System.Drawing.Size(150, 96),
                    };
                    dioPage.Controls.Add(cylinder);
                }
                else if (output.DeviceType == "outputLB_")
                {
                    var checkbox = new IoControl.OutputCheckBox
                    {
                        Name = $"outputCB_{output.Key}",
                        OutputCheckBoxText = output.Key switch
                        {
                            "Safety_Buzzer" => "報警器",
                            _ => output.Key
                        },
                        OutputCheckBoxOffText = "OFF",
                        OutputCheckBoxOnText = "ON",
                        OutputCheckBoxTextAlign = System.Drawing.ContentAlignment.MiddleCenter,
                        Location = new System.Drawing.Point(20, 20 + 40 * dioPage.Controls.Count),
                        Size = new System.Drawing.Size(150, 30),
                    };
                    dioPage.Controls.Add(checkbox);
                }
            }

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

            // 初始化狀態
            UpdateUI("Initialized");
        }

        private void UpdateUI(string message)
        {
            lblGripperStatus.Text = $"Gripper: {_armMachine.GripperStatus}";
            lblPositionASensor.Text = $"Position A Sensor: {_ioManager.GetInputStatus("Upper_In_Sensor")}";
            lblPositionCSensor.Text = $"Position C Sensor: {_ioManager.GetInputStatus("Upper_Out_Sensor")}";
            lblCameraStatus.Text = $"Camera: {_camera.Status}";
            lblBuzzerStatus.Text = $"Buzzer: {_ioManager.GetOutputStatus("Safety_Buzzer")}";
            txtLog.AppendText($"{DateTime.Now:yyyy-MM-dd HH:mm:ss}: {message}{Environment.NewLine}");
        }

        private void BtnStart_Click(object sender, EventArgs e)
        {
            if (_ioManager.GetInputStatus("Safety_EmergencyStop") || _ioManager.GetInputStatus("Safety_DoorSensor"))
            {
                MessageBox.Show("安全門或急停觸發，無法啟動！", "安全警告", MessageBoxButtons.OK, MessageBoxIcon.Warning);
                return;
            }

            _armMachine.Start();
            txtLog.AppendText($"{DateTime.Now:yyyy-MM-dd HH:mm:ss}: Process started{Environment.NewLine}");
        }

        private void BtnStop_Click(object sender, EventArgs e)
        {
            _armMachine.Stop();
            txtLog.AppendText($"{DateTime.Now:yyyy-MM-dd HH:mm:ss}: Process stopped{Environment.NewLine}");
        }

        private void BtnSimulateItemA_Click(object sender, EventArgs e)
        {
            bool currentStatus = _ioManager.GetInputStatus("Upper_In_Sensor");
            _ioManager.SetInputStatus("Upper_In_Sensor", !currentStatus);
            txtLog.AppendText($"{DateTime.Now:yyyy-MM-dd HH:mm:ss}: Position A Sensor set to {!currentStatus}{Environment.NewLine}");
        }

        private void BtnSimulateItemC_Click(object sender, EventArgs e)
        {
            bool currentStatus = _ioManager.GetInputStatus("Upper_Out_Sensor");
            _ioManager.SetInputStatus("Upper_Out_Sensor", !currentStatus);
            txtLog.AppendText($"{DateTime.Now:yyyy-MM-dd HH:mm:ss}: Position C Sensor set to {!currentStatus}{Environment.NewLine}");
        }
    }
}
```