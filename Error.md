手臂需要將放在位置A的物品夾起來, 移動到位置B,  相機拍照後, 再移動到位置C, 把物品放下，接著報警請人員拿走位置C上的物品, 重複上述動作直到完成。

```
namespace TestCsharpMotion
{
    partial class Assem_Form
    {
        private System.ComponentModel.IContainer components = null;

        protected override void Dispose(bool disposing)
        {
            if (disposing && (components != null))
            {
                components.Dispose();
            }
            base.Dispose(disposing);
        }

        private void InitializeComponent()
        {
            this.components = new System.ComponentModel.Container();
            this.AutoScaleMode = System.Windows.Forms.AutoScaleMode.Font;
            this.Text = "Automation Control UI";
            this.Size = new System.Drawing.Size(800, 600);

            var ioPanel = new System.Windows.Forms.FlowLayoutPanel();
            ioPanel.Dock = System.Windows.Forms.DockStyle.Left;
            ioPanel.Width = 200;
            ioPanel.AutoScroll = true;
            this.Controls.Add(ioPanel);

            this._btnStart = new System.Windows.Forms.Button();
            this._btnStart.Text = "Start Process";
            this._btnStart.Size = new System.Drawing.Size(100, 30);
            this._btnStart.Location = new System.Drawing.Point(220, 20);
            this._btnStart.Click += new System.EventHandler(this.BtnStart_Click);
            this.Controls.Add(this._btnStart);

            this._btnStop = new System.Windows.Forms.Button();
            this._btnStop.Text = "Stop Process";
            this._btnStop.Size = new System.Drawing.Size(100, 30);
            this._btnStop.Location = new System.Drawing.Point(220, 60);
            this._btnStop.Enabled = false;
            this._btnStop.Click += new System.EventHandler(this.BtnStop_Click);
            this.Controls.Add(this._btnStop);

            this._lblGripperStatus = new System.Windows.Forms.Label();
            this._lblGripperStatus.Text = "Gripper: Unknown";
            this._lblGripperStatus.Size = new System.Drawing.Size(200, 20);
            this._lblGripperStatus.Location = new System.Drawing.Point(220, 100);
            this.Controls.Add(this._lblGripperStatus);

            this._lblPositionASensor = new System.Windows.Forms.Label();
            this._lblPositionASensor.Text = "Position A Sensor: Unknown";
            this._lblPositionASensor.Size = new System.Drawing.Size(200, 20);
            this._lblPositionASensor.Location = new System.Drawing.Point(220, 130);
            this.Controls.Add(this._lblPositionASensor);

            this._lblPositionCSensor = new System.Windows.Forms.Label();
            this._lblPositionCSensor.Text = "Position C Sensor: Unknown";
            this._lblPositionCSensor.Size = new System.Drawing.Size(200, 20);
            this._lblPositionCSensor.Location = new System.Drawing.Point(220, 160);
            this.Controls.Add(this._lblPositionCSensor);

            this._lblCameraStatus = new System.Windows.Forms.Label();
            this._lblCameraStatus.Text = "Camera: Idle";
            this._lblCameraStatus.Size = new System.Drawing.Size(200, 20);
            this._lblCameraStatus.Location = new System.Drawing.Point(220, 190);
            this.Controls.Add(this._lblCameraStatus);

            this._lblBuzzerStatus = new System.Windows.Forms.Label();
            this._lblBuzzerStatus.Text = "Buzzer: Off";
            this._lblBuzzerStatus.Size = new System.Drawing.Size(200, 20);
            this._lblBuzzerStatus.Location = new System.Drawing.Point(220, 220);
            this.Controls.Add(this._lblBuzzerStatus);

            this._txtLog = new System.Windows.Forms.TextBox();
            this._txtLog.Multiline = true;
            this._txtLog.ScrollBars = System.Windows.Forms.ScrollBars.Vertical;
            this._txtLog.Size = new System.Drawing.Size(560, 300);
            this._txtLog.Location = new System.Drawing.Point(220, 260);
            this._txtLog.ReadOnly = true;
            this.Controls.Add(this._txtLog);

            this.Load += new System.EventHandler(this.Assem_Form_Load);
        }

        private System.Windows.Forms.Button _btnStart;
        private System.Windows.Forms.Button _btnStop;
        private System.Windows.Forms.Label _lblGripperStatus;
        private System.Windows.Forms.Label _lblPositionASensor;
        private System.Windows.Forms.Label _lblPositionCSensor;
        private System.Windows.Forms.Label _lblCameraStatus;
        private System.Windows.Forms.Label _lblBuzzerStatus;
        private System.Windows.Forms.TextBox _txtLog;
    }
}
```