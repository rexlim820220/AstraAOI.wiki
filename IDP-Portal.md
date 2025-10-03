

[IOTable.csv](https://github.com/user-attachments/files/22676362/IOTable.csv)

```
namespace TestCsharpMotion
{
    partial class Assem_Form
    {
        /// <summary>
        /// 設計工具所需的變數。
        /// </summary>
        private System.ComponentModel.IContainer components = null;

        /// <summary>
        /// 清除任何使用中的資源。
        /// </summary>
        /// <param name="disposing">如果應該處置受控資源則為 true，否則為 false。</param>
        protected override void Dispose(bool disposing)
        {
            if (disposing && (components != null))
            {
                components.Dispose();
            }
            base.Dispose(disposing);
        }

        #region Windows Form 設計工具產生的程式碼
        /// <summary>
        /// 此為設計工具支援所需的方法 - 請勿使用程式碼編輯器修改
        /// 這個方法的內容。
        /// </summary>
        private void InitializeComponent()
        {
            this.tabControl = new System.Windows.Forms.TabControl();
            this.mainPage = new System.Windows.Forms.TabPage();
            this.dioPage = new System.Windows.Forms.TabPage();
            this.inputLB_Safety_EmergencyStop = new IoControl.InputLabel();
            this.inputLB_Safety_DoorSensor = new IoControl.InputLabel();
            this.inputLB_Upper_In_Sensor = new IoControl.InputLabel();
            this.inputLB_Upper_Out_Sensor = new IoControl.InputLabel();
            this.cylinderCTRL_Gripper = new MtdComponent.CylinderControl();
            this.outputCB_Safety_Buzzer = new IoControl.OutputCheckBox();
            this.btnStart = new System.Windows.Forms.Button();
            this.btnStop = new System.Windows.Forms.Button();
            this.btnSimulateItemA = new System.Windows.Forms.Button();
            this.btnSimulateItemC = new System.Windows.Forms.Button();
            this.lblGripperStatus = new System.Windows.Forms.Label();
            this.lblPositionASensor = new System.Windows.Forms.Label();
            this.lblPositionCSensor = new System.Windows.Forms.Label();
            this.lblCameraStatus = new System.Windows.Forms.Label();
            this.lblBuzzerStatus = new System.Windows.Forms.Label();
            this.txtLog = new System.Windows.Forms.TextBox();
            this.tabControl.SuspendLayout();
            this.mainPage.SuspendLayout();
            this.dioPage.SuspendLayout();
            this.SuspendLayout();

            // 
            // tabControl
            // 
            this.tabControl.Controls.Add(this.dioPage);
            this.tabControl.Controls.Add(this.mainPage);
            this.tabControl.Location = new System.Drawing.Point(408, 1);
            this.tabControl.Name = "tabControl";
            this.tabControl.Size = new System.Drawing.Size(1075, 762);
            this.tabControl.TabIndex = 0;

            // 
            // mainPage
            // 
            this.mainPage.Controls.Add(this.btnStart);
            this.mainPage.Controls.Add(this.btnStop);
            this.mainPage.Controls.Add(this.btnSimulateItemA);
            this.mainPage.Controls.Add(this.btnSimulateItemC);
            this.mainPage.Controls.Add(this.lblGripperStatus);
            this.mainPage.Controls.Add(this.lblPositionASensor);
            this.mainPage.Controls.Add(this.lblPositionCSensor);
            this.mainPage.Controls.Add(this.lblCameraStatus);
            this.mainPage.Controls.Add(this.lblBuzzerStatus);
            this.mainPage.Controls.Add(this.txtLog);
            this.mainPage.Location = new System.Drawing.Point(4, 29);
            this.mainPage.Name = "mainPage";
            this.mainPage.Size = new System.Drawing.Size(1067, 729);
            this.mainPage.TabIndex = 0;
            this.mainPage.Text = "Main";

            // 
            // dioPage
            // 
            this.dioPage.Controls.Add(this.inputLB_Safety_EmergencyStop);
            this.dioPage.Controls.Add(this.inputLB_Safety_DoorSensor);
            this.dioPage.Controls.Add(this.inputLB_Upper_In_Sensor);
            this.dioPage.Controls.Add(this.inputLB_Upper_Out_Sensor);
            this.dioPage.Controls.Add(this.cylinderCTRL_Gripper);
            this.dioPage.Controls.Add(this.outputCB_Safety_Buzzer);
            this.dioPage.Location = new System.Drawing.Point(4, 29);
            this.dioPage.Name = "dioPage";
            this.dioPage.Size = new System.Drawing.Size(1067, 729);
            this.dioPage.TabIndex = 1;
            this.dioPage.Text = "DIO";

            // 
            // inputLB_Safety_EmergencyStop
            // 
            this.inputLB_Safety_EmergencyStop.Font = new System.Drawing.Font("微軟正黑體", 12F, System.Drawing.FontStyle.Bold, System.Drawing.GraphicsUnit.Point, ((byte)(136)));
            this.inputLB_Safety_EmergencyStop.ForeColor = System.Drawing.SystemColors.Highlight;
            this.inputLB_Safety_EmergencyStop.InputLabelText = "急停";
            this.inputLB_Safety_EmergencyStop.InputLabelTextAlign = System.Drawing.ContentAlignment.MiddleCenter;
            this.inputLB_Safety_EmergencyStop.Location = new System.Drawing.Point(20, 20);
            this.inputLB_Safety_EmergencyStop.Name = "inputLB_Safety_EmergencyStop";
            this.inputLB_Safety_EmergencyStop.OffColor = System.Drawing.Color.Red;
            this.inputLB_Safety_EmergencyStop.OnColor = System.Drawing.Color.Gray;
            this.inputLB_Safety_EmergencyStop.Size = new System.Drawing.Size(150, 30);
            this.inputLB_Safety_EmergencyStop.TabIndex = 0;

            // 
            // inputLB_Safety_DoorSensor
            // 
            this.inputLB_Safety_DoorSensor.Font = new System.Drawing.Font("微軟正黑體", 12F, System.Drawing.FontStyle.Bold, System.Drawing.GraphicsUnit.Point, ((byte)(136)));
            this.inputLB_Safety_DoorSensor.ForeColor = System.Drawing.SystemColors.Highlight;
            this.inputLB_Safety_DoorSensor.InputLabelText = "安全門";
            this.inputLB_Safety_DoorSensor.InputLabelTextAlign = System.Drawing.ContentAlignment.MiddleCenter;
            this.inputLB_Safety_DoorSensor.Location = new System.Drawing.Point(20, 60);
            this.inputLB_Safety_DoorSensor.Name = "inputLB_Safety_DoorSensor";
            this.inputLB_Safety_DoorSensor.OffColor = System.Drawing.Color.Red;
            this.inputLB_Safety_DoorSensor.OnColor = System.Drawing.Color.Gray;
            this.inputLB_Safety_DoorSensor.Size = new System.Drawing.Size(150, 30);
            this.inputLB_Safety_DoorSensor.TabIndex = 1;

            // 
            // inputLB_Upper_In_Sensor
            // 
            this.inputLB_Upper_In_Sensor.Font = new System.Drawing.Font("微軟正黑體", 12F, System.Drawing.FontStyle.Bold, System.Drawing.GraphicsUnit.Point, ((byte)(136)));
            this.inputLB_Upper_In_Sensor.ForeColor = System.Drawing.SystemColors.Highlight;
            this.inputLB_Upper_In_Sensor.InputLabelText = "位置 A 感測器";
            this.inputLB_Upper_In_Sensor.InputLabelTextAlign = System.Drawing.ContentAlignment.MiddleCenter;
            this.inputLB_Upper_In_Sensor.Location = new System.Drawing.Point(20, 100);
            this.inputLB_Upper_In_Sensor.Name = "inputLB_Upper_In_Sensor";
            this.inputLB_Upper_In_Sensor.OffColor = System.Drawing.Color.Gray;
            this.inputLB_Upper_In_Sensor.OnColor = System.Drawing.Color.ForestGreen;
            this.inputLB_Upper_In_Sensor.Size = new System.Drawing.Size(150, 30);
            this.inputLB_Upper_In_Sensor.TabIndex = 2;

            // 
            // inputLB_Upper_Out_Sensor
            // 
            this.inputLB_Upper_Out_Sensor.Font = new System.Drawing.Font("微軟正黑體", 12F, System.Drawing.FontStyle.Bold, System.Drawing.GraphicsUnit.Point, ((byte)(136)));
            this.inputLB_Upper_Out_Sensor.ForeColor = System.Drawing.SystemColors.Highlight;
            this.inputLB_Upper_Out_Sensor.InputLabelText = "位置 C 感測器";
            this.inputLB_Upper_Out_Sensor.InputLabelTextAlign = System.Drawing.ContentAlignment.MiddleCenter;
            this.inputLB_Upper_Out_Sensor.Location = new System.Drawing.Point(20, 140);
            this.inputLB_Upper_Out_Sensor.Name = "inputLB_Upper_Out_Sensor";
            this.inputLB_Upper_Out_Sensor.OffColor = System.Drawing.Color.Gray;
            this.inputLB_Upper_Out_Sensor.OnColor = System.Drawing.Color.ForestGreen;
            this.inputLB_Upper_Out_Sensor.Size = new System.Drawing.Size(150, 30);
            this.inputLB_Upper_Out_Sensor.TabIndex = 3;

            // 
            // cylinderCTRL_Gripper
            // 
            this.cylinderCTRL_Gripper.CheckBoxInText = "開";
            this.cylinderCTRL_Gripper.CheckBoxOutText = "夾";
            this.cylinderCTRL_Gripper.CheckBoxReleaseText = "Release";
            this.cylinderCTRL_Gripper.CylinderDisplayText = "夾爪";
            this.cylinderCTRL_Gripper.Location = new System.Drawing.Point(20, 180);
            this.cylinderCTRL_Gripper.Name = "cylinderCTRL_Gripper";
            this.cylinderCTRL_Gripper.Size = new System.Drawing.Size(150, 96);
            this.cylinderCTRL_Gripper.TabIndex = 4;

            // 
            // outputCB_Safety_Buzzer
            // 
            this.outputCB_Safety_Buzzer.Location = new System.Drawing.Point(20, 280);
            this.outputCB_Safety_Buzzer.Name = "outputCB_Safety_Buzzer";
            this.outputCB_Safety_Buzzer.OutputCheckBoxOffText = "OFF";
            this.outputCB_Safety_Buzzer.OutputCheckBoxOnText = "ON";
            this.outputCB_Safety_Buzzer.OutputCheckBoxText = "報警器";
            this.outputCB_Safety_Buzzer.OutputCheckBoxTextAlign = System.Drawing.ContentAlignment.MiddleCenter;
            this.outputCB_Safety_Buzzer.Size = new System.Drawing.Size(150, 30);
            this.outputCB_Safety_Buzzer.TabIndex = 5;

            // 
            // btnStart
            // 
            this.btnStart.Location = new System.Drawing.Point(220, 20);
            this.btnStart.Name = "btnStart";
            this.btnStart.Size = new System.Drawing.Size(100, 30);
            this.btnStart.TabIndex = 0;
            this.btnStart.Text = "Start Process";
            this.btnStart.UseVisualStyleBackColor = true;
            this.btnStart.Click += new System.EventHandler(this.BtnStart_Click);

            // 
            // btnStop
            // 
            this.btnStop.Location = new System.Drawing.Point(220, 60);
            this.btnStop.Name = "btnStop";
            this.btnStop.Size = new System.Drawing.Size(100, 30);
            this.btnStop.TabIndex = 1;
            this.btnStop.Text = "Stop Process";
            this.btnStop.UseVisualStyleBackColor = true;
            this.btnStop.Click += new System.EventHandler(this.BtnStop_Click);

            // 
            // btnSimulateItemA
            // 
            this.btnSimulateItemA.Location = new System.Drawing.Point(220, 100);
            this.btnSimulateItemA.Name = "btnSimulateItemA";
            this.btnSimulateItemA.Size = new System.Drawing.Size(150, 30);
            this.btnSimulateItemA.TabIndex = 2;
            this.btnSimulateItemA.Text = "Simulate Item A On/Off";
            this.btnSimulateItemA.UseVisualStyleBackColor = true;
            this.btnSimulateItemA.Click += new System.EventHandler(this.BtnSimulateItemA_Click);

            // 
            // btnSimulateItemC
            // 
            this.btnSimulateItemC.Location = new System.Drawing.Point(220, 140);
            this.btnSimulateItemC.Name = "btnSimulateItemC";
            this.btnSimulateItemC.Size = new System.Drawing.Size(150, 30);
            this.btnSimulateItemC.TabIndex = 3;
            this.btnSimulateItemC.Text = "Simulate Item C On/Off";
            this.btnSimulateItemC.UseVisualStyleBackColor = true;
            this.btnSimulateItemC.Click += new System.EventHandler(this.BtnSimulateItemC_Click);

            // 
            // lblGripperStatus
            // 
            this.lblGripperStatus.Location = new System.Drawing.Point(220, 180);
            this.lblGripperStatus.Name = "lblGripperStatus";
            this.lblGripperStatus.Size = new System.Drawing.Size(200, 20);
            this.lblGripperStatus.TabIndex = 4;
            this.lblGripperStatus.Text = "Gripper: Unknown";

            // 
            // lblPositionASensor
            // 
            this.lblPositionASensor.Location = new System.Drawing.Point(220, 210);
            this.lblPositionASensor.Name = "lblPositionASensor";
            this.lblPositionASensor.Size = new System.Drawing.Size(200, 20);
            this.lblPositionASensor.TabIndex = 5;
            this.lblPositionASensor.Text = "Position A Sensor: Unknown";

            // 
            // lblPositionCSensor
            // 
            this.lblPositionCSensor.Location = new System.Drawing.Point(220, 240);
            this.lblPositionCSensor.Name = "lblPositionCSensor";
            this.lblPositionCSensor.Size = new System.Drawing.Size(200, 20);
            this.lblPositionCSensor.TabIndex = 6;
            this.lblPositionCSensor.Text = "Position C Sensor: Unknown";

            // 
            // lblCameraStatus
            // 
            this.lblCameraStatus.Location = new System.Drawing.Point(220, 270);
            this.lblCameraStatus.Name = "lblCameraStatus";
            this.lblCameraStatus.Size = new System.Drawing.Size(200, 20);
            this.lblCameraStatus.TabIndex = 7;
            this.lblCameraStatus.Text = "Camera: Idle";

            // 
            // lblBuzzerStatus
            // 
            this.lblBuzzerStatus.Location = new System.Drawing.Point(220, 300);
            this.lblBuzzerStatus.Name = "lblBuzzerStatus";
            this.lblBuzzerStatus.Size = new System.Drawing.Size(200, 20);
            this.lblBuzzerStatus.TabIndex = 8;
            this.lblBuzzerStatus.Text = "Buzzer: Off";

            // 
            // txtLog
            // 
            this.txtLog.Location = new System.Drawing.Point(220, 330);
            this.txtLog.Multiline = true;
            this.txtLog.Name = "txtLog";
            this.txtLog.ReadOnly = true;
            this.txtLog.ScrollBars = System.Windows.Forms.ScrollBars.Vertical;
            this.txtLog.Size = new System.Drawing.Size(560, 260);
            this.txtLog.TabIndex = 9;

            // 
            // Assem_Form
            // 
            this.AutoScaleDimensions = new System.Drawing.SizeF(6F, 12F);
            this.AutoScaleMode = System.Windows.Forms.AutoScaleMode.Font;
            this.ClientSize = new System.Drawing.Size(1488, 767);
            this.Controls.Add(this.tabControl);
            this.Name = "Assem_Form";
            this.Text = "Automation Control UI";
            this.Load += new System.EventHandler(this.Assem_Form_Load);
            this.tabControl.ResumeLayout(false);
            this.mainPage.ResumeLayout(false);
            this.mainPage.PerformLayout();
            this.dioPage.ResumeLayout(false);
            this.dioPage.PerformLayout();
            this.ResumeLayout(false);
        }

        #endregion
        private System.Windows.Forms.TabControl tabControl;
        private System.Windows.Forms.TabPage mainPage;
        private System.Windows.Forms.TabPage dioPage;
        private IoControl.InputLabel inputLB_Safety_EmergencyStop;
        private IoControl.InputLabel inputLB_Safety_DoorSensor;
        private IoControl.InputLabel inputLB_Upper_In_Sensor;
        private IoControl.InputLabel inputLB_Upper_Out_Sensor;
        private MtdComponent.CylinderControl cylinderCTRL_Gripper;
        private IoControl.OutputCheckBox outputCB_Safety_Buzzer;
        private System.Windows.Forms.Button btnStart;
        private System.Windows.Forms.Button btnStop;
        private System.Windows.Forms.Button btnSimulateItemA;
        private System.Windows.Forms.Button btnSimulateItemC;
        private System.Windows.Forms.Label lblGripperStatus;
        private System.Windows.Forms.Label lblPositionASensor;
        private System.Windows.Forms.Label lblPositionCSensor;
        private System.Windows.Forms.Label lblCameraStatus;
        private System.Windows.Forms.Label lblBuzzerStatus;
        private System.Windows.Forms.TextBox txtLog;
    }
}
```