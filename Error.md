手臂需要將放在位置A的物品夾起來, 移動到位置B,  相機拍照後, 再移動到位置C, 把物品放下，接著報警請人員拿走位置C上的物品, 重複上述動作直到完成。

```
using System;
using System.IO;
using System.Windows.Forms;
using System.Collections.Generic;

namespace TestCsharpMotion
{
    public partial class Assem_Form : Form
    {
        private readonly ArmController _armController;
        private readonly SensorManager _sensorManager;
        private FlowLayoutPanel _ioPanel;
        private IOManager _ioManager;

        public Assem_Form()
        {
            _armController = new ArmController();
            _sensorManager = new SensorManager("A");
            InitializeComponent();
        }

        private void InitializeComponent()
        {
            this.Text = "Gripper Control UI";
            this.Size = new System.Drawing.Size(800, 600);

            _ioPanel = new FlowLayoutPanel
            {
                Dock = DockStyle.Left,
                Width = 200,
                AutoScroll = true
            };
            this.Controls.Add(_ioPanel);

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
            // read IOTable.csv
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
                                Tag = item.Address
                            };
                            _ioPanel.Controls.Add(label);
                            UpdateInputStatus(label, item.Address);
                        }
                        else
                        {
                            var button = new Button
                            {
                                Text = item.Name,
                                Size = new System.Drawing.Size(180, 30),
                                Tag = item.Address
                            };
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

            var timer = new Timer { Interval = 500 };
            timer.Tick += (s, e) => UpdateAllInputs();
            timer.Start();
        }

        private List<IOItem> LoadIOTable(string path)
        {
            var ioItems = new List<IOItem>();
            var lines = File.ReadAllLines(path);
            for (int i = 1; i < lines.Length; i++)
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
            bool state = true;
            label.Text = $"{label.Text.Split(':')[0]}: {(state ? "On" : "Off")}";
        }

        private void BtnGripperOpen_Click(object sender, EventArgs e)
        {
            MessageBox.Show("Gripper opened", "Info", MessageBoxButtons.OK, MessageBoxIcon.Information);
        }

        private void BtnGripperClose_Click(object sender, EventArgs e)
        {
            MessageBox.Show("Gripper closed", "Info", MessageBoxButtons.OK, MessageBoxIcon.Information);
        }

        private void test()
        {
            if (_ioManager.HasItemAtPosition("PositionA_Sensor"))
            {
                _armController.CloseGripper();
                // ... 其他動作
            }
            _ioManager.TriggerAlarm("Safety_Buzzer");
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