```
using System;
using System.Collections.Generic;
using System.Windows.Forms;
using System.IO;

namespace TestCsharpMotion
{
    public partial class Assem_Form : Form
    {
        private readonly ArmController _armController; // 假設您已有此類
        private readonly SensorManager _sensorManager;  // 假設您已有此類
        private FlowLayoutPanel _ioPanel;              // 動態顯示 IO 控制項

        public Assem_Form()
        {
            _armController = new ArmController(); // 初始化您的夾爪控制器
            _sensorManager = new SensorManager(); // 初始化您的感測器管理器
            InitializeComponent();
        }

        private void InitializeComponent()
        {
            // 基本表單設置
            this.Text = "Gripper Control UI";
            this.Size = new System.Drawing.Size(800, 600);

            // 添加 FlowLayoutPanel 用於動態 IO 控制項
            _ioPanel = new FlowLayoutPanel
            {
                Dock = DockStyle.Left,
                Width = 200,
                AutoScroll = true
            };
            this.Controls.Add(_ioPanel);

            // 添加夾爪控制按鈕
            var btnGripperOpen = new Button
            {
                Text = "Open Gripper",
                Size = new System.Drawing.Size(100, 30),
                Location = new System.Drawing.Point(220, 20)
            };
            btnGripperOpen.Click += BtnGripperOpen_Click;
            this.Controls.Add(btnGripperOpen);

            var btnGripperClose = new Button
            {
                Text = "Close Gripper",
                Size = new System.Drawing.Size(100, 30),
                Location = new System.Drawing.Point(220, 60)
            };
            btnGripperClose.Click += BtnGripperClose_Click;
            this.Controls.Add(btnGripperClose);

            // 添加狀態顯示標籤
            var lblStatus = new Label
            {
                Text = "Status: Ready",
                Size = new System.Drawing.Size(200, 20),
                Location = new System.Drawing.Point(220, 100)
            };
            this.Controls.Add(lblStatus);
        }

        private void Assem_Form_Load(object sender, EventArgs e)
        {
            // 讀取 IOTable.csv
            string csvPath = "IOTable.csv";
            if (File.Exists(csvPath))
            {
                try
                {
                    var ioItems = LoadIOTable(csvPath);
                    foreach (var item in ioItems)
                    {
                        if (item.IsInput)
                        {
                            var label = new Label
                            {
                                Text = $"{item.Name}: Unknown",
                                Size = new System.Drawing.Size(180, 20),
                                Tag = item.Address // 儲存地址以便更新
                            };
                            _ioPanel.Controls.Add(label);
                            UpdateInputStatus(label, item.Address); // 初始化狀態
                        }
                        else
                        {
                            var button = new Button
                            {
                                Text = item.Name,
                                Size = new System.Drawing.Size(180, 30),
                                Tag = item.Address
                            };
                            button.Click += (s, ev) => _armController.MoveGripper(item.Name); // 連結到夾爪控制
                            _ioPanel.Controls.Add(button);
                        }
                    }
                }
                catch (Exception ex)
                {
                    MessageBox.Show($"Error loading IOTable.csv: {ex.Message}", "Error", MessageBoxButtons.OK, MessageBoxIcon.Error);
                }
            }
            else
            {
                MessageBox.Show("IOTable.csv not found!", "Error", MessageBoxButtons.OK, MessageBoxIcon.Error);
            }

            // 啟動定時器以更新輸入狀態
            var timer = new Timer { Interval = 500 }; // 每 500ms 更新
            timer.Tick += (s, e) => UpdateAllInputs();
            timer.Start();
        }

        private List<IOItem> LoadIOTable(string path)
        {
            var ioItems = new List<IOItem>();
            var lines = File.ReadAllLines(path);
            for (int i = 1; i < lines.Length; i++) // 跳過標頭
            {
                var parts = lines[i].Split(',');
                if (parts.Length >= 4)
                {
                    ioItems.Add(new IOItem
                    {
                        Name = parts[0],
                        Address = int.Parse(parts[1].Replace("0x", ""), System.Globalization.NumberStyles.HexNumber),
                        Type = parts[2],
                        IsInput = bool.Parse(parts[3])
                    });
                }
            }
            return ioItems;
        }

        private void UpdateAllInputs()
        {
            foreach (Control control in _ioPanel.Controls)
            {
                if (control is Label label && label.Tag is int address)
                {
                    UpdateInputStatus(label, address);
                }
            }
        }

        private void UpdateInputStatus(Label label, int address)
        {
            bool state = _sensorManager.ReadInput(address); // 假設您有此方法
            label.Text = $"{label.Text.Split(':')[0]}: {(state ? "On" : "Off")}";
        }

        private void BtnGripperOpen_Click(object sender, EventArgs e)
        {
            _armController.MoveGripper("GripperOpen"); // 假設您的 ArmController 有此方法
            MessageBox.Show("Gripper opened", "Info", MessageBoxButtons.OK, MessageBoxIcon.Information);
        }

        private void BtnGripperClose_Click(object sender, EventArgs e)
        {
            _armController.MoveGripper("GripperClose"); // 假設您的 ArmController 有此方法
            MessageBox.Show("Gripper closed", "Info", MessageBoxButtons.OK, MessageBoxIcon.Information);
        }
    }

    public class IOItem
    {
        public string Name { get; set; }
        public int Address { get; set; }
        public string Type { get; set; }
        public bool IsInput { get; set; }
    }
}
```