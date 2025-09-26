```
namespace AXM_AssemMachine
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
        /// <param name="disposing">如果應該處置 Managed 資源則為 true，否則為 false。</param>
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
            this.mainTabControl = new System.Windows.Forms.TabControl();
            this.robotAPage = new System.Windows.Forms.TabPage();
            this.robotPositionTunerPanel = new System.Windows.Forms.Panel();
            this.robotControlPanel = new System.Windows.Forms.Panel();
            this.imgprocPage = new System.Windows.Forms.TabPage();
            this.tcCCDDisplaySelect = new System.Windows.Forms.TabControl();
            this.label1 = new System.Windows.Forms.Label();
            this.cbImgProcReceipe = new System.Windows.Forms.ComboBox();
            this.tabControl_Vision = new System.Windows.Forms.TabControl();
            this.CameraInRobotAPage = new System.Windows.Forms.TabPage();
            this.imgprocPanel_CameraInRobotA = new System.Windows.Forms.Panel();
            this.CameraInRobotBPage = new System.Windows.Forms.TabPage();
            this.imgprocPanel_CameraInRobotB = new System.Windows.Forms.Panel();
            this.CameraToHandPage = new System.Windows.Forms.TabPage();
            this.imgprocPanel_CameraToHand = new System.Windows.Forms.Panel();
            this.alignPage = new System.Windows.Forms.TabPage();
            this.groupBox1 = new System.Windows.Forms.GroupBox();
            this.alignPanel_CameraInRobotB = new System.Windows.Forms.Panel();
            this.groupBox7 = new System.Windows.Forms.GroupBox();
            this.tabControl1 = new System.Windows.Forms.TabControl();
            this.tabPage1 = new System.Windows.Forms.TabPage();
            this.alignPanel_CameraToRobotA = new System.Windows.Forms.Panel();
            this.tabPage2 = new System.Windows.Forms.TabPage();
            this.alignPanel_CameraToRobotB = new System.Windows.Forms.Panel();
            this.groupBox6 = new System.Windows.Forms.GroupBox();
            this.alignPanel_CameraInRobotA = new System.Windows.Forms.Panel();
            this.label2 = new System.Windows.Forms.Label();
            this.cbAlignmentReceipe = new System.Windows.Forms.ComboBox();
            this.pauseButton = new System.Windows.Forms.CheckBox();
            this.safetyBuzzerButton = new System.Windows.Forms.Button();
            this.safetyRedLight = new System.Windows.Forms.CheckBox();
            this.safetyYellowLight = new System.Windows.Forms.CheckBox();
            this.safetyGreenLight = new System.Windows.Forms.CheckBox();
            this.pressureSensorLabel = new System.Windows.Forms.Label();

            this.mainTabControl.SuspendLayout();
            this.robotAPage.SuspendLayout();
            this.imgprocPage.SuspendLayout();
            this.tabControl_Vision.SuspendLayout();
            this.CameraInRobotAPage.SuspendLayout();
            this.CameraInRobotBPage.SuspendLayout();
            this.CameraToHandPage.SuspendLayout();
            this.alignPage.SuspendLayout();
            this.groupBox1.SuspendLayout();
            this.groupBox7.SuspendLayout();
            this.tabControl1.SuspendLayout();
            this.tabPage1.SuspendLayout();
            this.tabPage2.SuspendLayout();
            this.groupBox6.SuspendLayout();

            // 
            // mainTabControl
            // 
            this.mainTabControl.Controls.Add(this.robotAPage);
            this.mainTabControl.Controls.Add(this.imgprocPage);
            this.mainTabControl.Controls.Add(this.alignPage);
            this.mainTabControl.Location = new System.Drawing.Point(0, 0);
            this.mainTabControl.Name = "mainTabControl";
            this.mainTabControl.SelectedIndex = 0;
            this.mainTabControl.Size = new System.Drawing.Size(784, 667);
            this.mainTabControl.TabIndex = 0;

            // 
            // robotAPage
            // 
            this.robotAPage.Controls.Add(this.robotPositionTunerPanel);
            this.robotAPage.Controls.Add(this.robotControlPanel);
            this.robotAPage.Location = new System.Drawing.Point(4, 25);
            this.robotAPage.Name = "robotAPage";
            this.robotAPage.Size = new System.Drawing.Size(776, 638);
            this.robotAPage.TabIndex = 0;
            this.robotAPage.Text = "RobotA";
            this.robotAPage.UseVisualStyleBackColor = true;

            // 
            // robotPositionTunerPanel
            // 
            this.robotPositionTunerPanel.Location = new System.Drawing.Point(8, 484);
            this.robotPositionTunerPanel.Name = "robotPositionTunerPanel";
            this.robotPositionTunerPanel.Size = new System.Drawing.Size(510, 175);
            this.robotPositionTunerPanel.TabIndex = 1;

            // 
            // robotControlPanel
            // 
            this.robotControlPanel.Location = new System.Drawing.Point(3, 3);
            this.robotControlPanel.Name = "robotControlPanel";
            this.robotControlPanel.Size = new System.Drawing.Size(700, 493);
            this.robotControlPanel.TabIndex = 0;

            // 
            // imgprocPage
            // 
            this.imgprocPage.Controls.Add(this.tcCCDDisplaySelect);
            this.imgprocPage.Controls.Add(this.label1);
            this.imgprocPage.Controls.Add(this.cbImgProcReceipe);
            this.imgprocPage.Controls.Add(this.tabControl_Vision);
            this.imgprocPage.Location = new System.Drawing.Point(4, 25);
            this.imgprocPage.Name = "imgprocPage";
            this.imgprocPage.Size = new System.Drawing.Size(776, 638);
            this.imgprocPage.TabIndex = 1;
            this.imgprocPage.Text = "Image Process";
            this.imgprocPage.UseVisualStyleBackColor = true;

            // 
            // tcCCDDisplaySelect
            // 
            this.tcCCDDisplaySelect.Location = new System.Drawing.Point(8, 5);
            this.tcCCDDisplaySelect.Name = "tcCCDDisplaySelect";
            this.tcCCDDisplaySelect.SelectedIndex = 0;
            this.tcCCDDisplaySelect.Size = new System.Drawing.Size(490, 364);
            this.tcCCDDisplaySelect.TabIndex = 4;

            // 
            // label1
            // 
            this.label1.AutoSize = true;
            this.label1.Font = new System.Drawing.Font("Microsoft Sans Serif", 12F, System.Drawing.FontStyle.Regular, System.Drawing.GraphicsUnit.Point, ((byte)(0)));
            this.label1.Location = new System.Drawing.Point(504, 4);
            this.label1.Name = "label1";
            this.label1.Size = new System.Drawing.Size(72, 20);
            this.label1.TabIndex = 3;
            this.label1.Text = "Receipe:";

            // 
            // cbImgProcReceipe
            // 
            this.cbImgProcReceipe.FormattingEnabled = true;
            this.cbImgProcReceipe.Location = new System.Drawing.Point(582, 5);
            this.cbImgProcReceipe.Name = "cbImgProcReceipe";
            this.cbImgProcReceipe.Size = new System.Drawing.Size(337, 24);
            this.cbImgProcReceipe.TabIndex = 2;
            this.cbImgProcReceipe.SelectedIndexChanged += new System.EventHandler(this.cbImgProcReceipe_SelectedIndexChanged);

            // 
            // tabControl_Vision
            // 
            this.tabControl_Vision.Alignment = System.Windows.Forms.TabAlignment.Left;
            this.tabControl_Vision.Controls.Add(this.CameraInRobotAPage);
            this.tabControl_Vision.Controls.Add(this.CameraInRobotBPage);
            this.tabControl_Vision.Controls.Add(this.CameraToHandPage);
            this.tabControl_Vision.Font = new System.Drawing.Font("Microsoft Sans Serif", 9F, System.Drawing.FontStyle.Regular, System.Drawing.GraphicsUnit.Point, ((byte)(0)));
            this.tabControl_Vision.Location = new System.Drawing.Point(508, 30);
            this.tabControl_Vision.Multiline = true;
            this.tabControl_Vision.Name = "tabControl_Vision";
            this.tabControl_Vision.SelectedIndex = 0;
            this.tabControl_Vision.Size = new System.Drawing.Size(438, 630);
            this.tabControl_Vision.TabIndex = 0;

            // 
            // CameraInRobotAPage
            // 
            this.CameraInRobotAPage.Controls.Add(this.imgprocPanel_CameraInRobotA);
            this.CameraInRobotAPage.Location = new System.Drawing.Point(22, 4);
            this.CameraInRobotAPage.Name = "CameraInRobotAPage";
            this.CameraInRobotAPage.Padding = new System.Windows.Forms.Padding(3);
            this.CameraInRobotAPage.Size = new System.Drawing.Size(412, 622);
            this.CameraInRobotAPage.TabIndex = 0;
            this.CameraInRobotAPage.Text = "CameraInRobotA";
            this.CameraInRobotAPage.UseVisualStyleBackColor = true;

            // 
            // imgprocPanel_CameraInRobotA
            // 
            this.imgprocPanel_CameraInRobotA.Location = new System.Drawing.Point(6, 1);
            this.imgprocPanel_CameraInRobotA.Name = "imgprocPanel_CameraInRobotA";
            this.imgprocPanel_CameraInRobotA.Size = new System.Drawing.Size(400, 620);
            this.imgprocPanel_CameraInRobotA.TabIndex = 0;

            // 
            // CameraInRobotBPage
            // 
            this.CameraInRobotBPage.Controls.Add(this.imgprocPanel_CameraInRobotB);
            this.CameraInRobotBPage.Location = new System.Drawing.Point(22, 4);
            this.CameraInRobotBPage.Name = "CameraInRobotBPage";
            this.CameraInRobotBPage.Padding = new System.Windows.Forms.Padding(3);
            this.CameraInRobotBPage.Size = new System.Drawing.Size(412, 622);
            this.CameraInRobotBPage.TabIndex = 1;
            this.CameraInRobotBPage.Text = "CameraInRobotB";
            this.CameraInRobotBPage.UseVisualStyleBackColor = true;

            // 
            // imgprocPanel_CameraInRobotB
            // 
            this.imgprocPanel_CameraInRobotB.Location = new System.Drawing.Point(6, 1);
            this.imgprocPanel_CameraInRobotB.Name = "imgprocPanel_CameraInRobotB";
            this.imgprocPanel_CameraInRobotB.Size = new System.Drawing.Size(400, 620);
            this.imgprocPanel_CameraInRobotB.TabIndex = 1;

            // 
            // CameraToHandPage
            // 
            this.CameraToHandPage.Controls.Add(this.imgprocPanel_CameraToHand);
            this.CameraToHandPage.Location = new System.Drawing.Point(22, 4);
            this.CameraToHandPage.Name = "CameraToHandPage";
            this.CameraToHandPage.Size = new System.Drawing.Size(412, 622);
            this.CameraToHandPage.TabIndex = 2;
            this.CameraToHandPage.Text = "CameraToHand";
            this.CameraToHandPage.UseVisualStyleBackColor = true;

            // 
            // imgprocPanel_CameraToHand
            // 
            this.imgprocPanel_CameraToHand.Location = new System.Drawing.Point(6, 1);
            this.imgprocPanel_CameraToHand.Name = "imgprocPanel_CameraToHand";
            this.imgprocPanel_CameraToHand.Size = new System.Drawing.Size(400, 620);
            this.imgprocPanel_CameraToHand.TabIndex = 2;

            // 
            // alignPage
            // 
            this.alignPage.Controls.Add(this.groupBox1);
            this.alignPage.Controls.Add(this.groupBox7);
            this.alignPage.Controls.Add(this.groupBox6);
            this.alignPage.Controls.Add(this.label2);
            this.alignPage.Controls.Add(this.cbAlignmentReceipe);
            this.alignPage.Controls.Add(this.pauseButton);
            this.alignPage.Controls.Add(this.safetyBuzzerButton);
            this.alignPage.Controls.Add(this.safetyRedLight);
            this.alignPage.Controls.Add(this.safetyYellowLight);
            this.alignPage.Controls.Add(this.safetyGreenLight);
            this.alignPage.Controls.Add(this.pressureSensorLabel);
            this.alignPage.Location = new System.Drawing.Point(4, 25);
            this.alignPage.Name = "alignPage";
            this.alignPage.Size = new System.Drawing.Size(776, 638);
            this.alignPage.TabIndex = 2;
            this.alignPage.Text = "Alignment";
            this.alignPage.UseVisualStyleBackColor = true;

            // 
            // groupBox1
            // 
            this.groupBox1.Controls.Add(this.alignPanel_CameraInRobotB);
            this.groupBox1.Font = new System.Drawing.Font("Microsoft Sans Serif", 12F, System.Drawing.FontStyle.Bold, System.Drawing.GraphicsUnit.Point, ((byte)(0)));
            this.groupBox1.ForeColor = System.Drawing.SystemColors.Highlight;
            this.groupBox1.Location = new System.Drawing.Point(312, 61);
            this.groupBox1.Name = "groupBox1";
            this.groupBox1.Size = new System.Drawing.Size(298, 587);
            this.groupBox1.TabIndex = 14;
            this.groupBox1.TabStop = false;
            this.groupBox1.Text = "Camera In RobotB";

            // 
            // alignPanel_CameraInRobotB
            // 
            this.alignPanel_CameraInRobotB.Location = new System.Drawing.Point(0, 19);
            this.alignPanel_CameraInRobotB.Name = "alignPanel_CameraInRobotB";
            this.alignPanel_CameraInRobotB.Size = new System.Drawing.Size(297, 497);
            this.alignPanel_CameraInRobotB.TabIndex = 0;

            // 
            // groupBox7
            // 
            this.groupBox7.Controls.Add(this.tabControl1);
            this.groupBox7.Font = new System.Drawing.Font("Microsoft Sans Serif", 12F, System.Drawing.FontStyle.Bold, System.Drawing.GraphicsUnit.Point, ((byte)(0)));
            this.groupBox7.ForeColor = System.Drawing.SystemColors.Highlight;
            this.groupBox7.Location = new System.Drawing.Point(617, 61);
            this.groupBox7.Name = "groupBox7";
            this.groupBox7.Size = new System.Drawing.Size(298, 587);
            this.groupBox7.TabIndex = 11;
            this.groupBox7.TabStop = false;
            this.groupBox7.Text = "Camera To Hand";

            // 
            // tabControl1
            // 
            this.tabControl1.Controls.Add(this.tabPage1);
            this.tabControl1.Controls.Add(this.tabPage2);
            this.tabControl1.Location = new System.Drawing.Point(0, 19);
            this.tabControl1.Name = "tabControl1";
            this.tabControl1.SelectedIndex = 0;
            this.tabControl1.Size = new System.Drawing.Size(298, 562);
            this.tabControl1.TabIndex = 2;

            // 
            // tabPage1
            // 
            this.tabPage1.Controls.Add(this.alignPanel_CameraToRobotA);
            this.tabPage1.Location = new System.Drawing.Point(4, 30);
            this.tabPage1.Name = "tabPage1";
            this.tabPage1.Padding = new System.Windows.Forms.Padding(3);
            this.tabPage1.Size = new System.Drawing.Size(290, 528);
            this.tabPage1.TabIndex = 0;
            this.tabPage1.Text = "ToRobotA";
            this.tabPage1.UseVisualStyleBackColor = true;

            // 
            // alignPanel_CameraToRobotA
            // 
            this.alignPanel_CameraToRobotA.Location = new System.Drawing.Point(0, 0);
            this.alignPanel_CameraToRobotA.Name = "alignPanel_CameraToRobotA";
            this.alignPanel_CameraToRobotA.Size = new System.Drawing.Size(290, 435);
            this.alignPanel_CameraToRobotA.TabIndex = 1;

            // 
            // tabPage2
            // 
            this.tabPage2.Controls.Add(this.alignPanel_CameraToRobotB);
            this.tabPage2.Location = new System.Drawing.Point(4, 30);
            this.tabPage2.Name = "tabPage2";
            this.tabPage2.Padding = new System.Windows.Forms.Padding(3);
            this.tabPage2.Size = new System.Drawing.Size(290, 528);
            this.tabPage2.TabIndex = 1;
            this.tabPage2.Text = "ToRobotB";
            this.tabPage2.UseVisualStyleBackColor = true;

            // 
            // alignPanel_CameraToRobotB
            // 
            this.alignPanel_CameraToRobotB.Location = new System.Drawing.Point(0, 0);
            this.alignPanel_CameraToRobotB.Name = "alignPanel_CameraToRobotB";
            this.alignPanel_CameraToRobotB.Size = new System.Drawing.Size(290, 435);
            this.alignPanel_CameraToRobotB.TabIndex = 2;

            // 
            // groupBox6
            // 
            this.groupBox6.Controls.Add(this.alignPanel_CameraInRobotA);
            this.groupBox6.Font = new System.Drawing.Font("Microsoft Sans Serif", 12F, System.Drawing.FontStyle.Bold, System.Drawing.GraphicsUnit.Point, ((byte)(0)));
            this.groupBox6.ForeColor = System.Drawing.SystemColors.Highlight;
            this.groupBox6.Location = new System.Drawing.Point(8, 61);
            this.groupBox6.Name = "groupBox6";
            this.groupBox6.Size = new System.Drawing.Size(298, 587);
            this.groupBox6.TabIndex = 13;
            this.groupBox6.TabStop = false;
            this.groupBox6.Text = "Camera In RobotA";

            // 
            // alignPanel_CameraInRobotA
            // 
            this.alignPanel_CameraInRobotA.Location = new System.Drawing.Point(0, 19);
            this.alignPanel_CameraInRobotA.Name = "alignPanel_CameraInRobotA";
            this.alignPanel_CameraInRobotA.Size = new System.Drawing.Size(297, 497);
            this.alignPanel_CameraInRobotA.TabIndex = 0;

            // 
            // label2
            // 
            this.label2.AutoSize = true;
            this.label2.Font = new System.Drawing.Font("Microsoft Sans Serif", 12F, System.Drawing.FontStyle.Regular, System.Drawing.GraphicsUnit.Point, ((byte)(0)));
            this.label2.Location = new System.Drawing.Point(8, 30);
            this.label2.Name = "label2";
            this.label2.Size = new System.Drawing.Size(72, 20);
            this.label2.TabIndex = 12;
            this.label2.Text = "Alignment:";

            // 
            // cbAlignmentReceipe
            // 
            this.cbAlignmentReceipe.FormattingEnabled = true;
            this.cbAlignmentReceipe.Location = new System.Drawing.Point(86, 31);
            this.cbAlignmentReceipe.Name = "cbAlignmentReceipe";
            this.cbAlignmentReceipe.Size = new System.Drawing.Size(200, 24);
            this.cbAlignmentReceipe.TabIndex = 11;

            // 
            // pauseButton
            // 
            this.pauseButton.Location = new System.Drawing.Point(8, 60);
            this.pauseButton.Name = "pauseButton";
            this.pauseButton.Size = new System.Drawing.Size(100, 23);
            this.pauseButton.TabIndex = 15;
            this.pauseButton.Text = "Pause";
            this.pauseButton.UseVisualStyleBackColor = true;

            // 
            // safetyBuzzerButton
            // 
            this.safetyBuzzerButton.Location = new System.Drawing.Point(8, 90);
            this.safetyBuzzerButton.Name = "safetyBuzzerButton";
            this.safetyBuzzerButton.Size = new System.Drawing.Size(100, 23);
            this.safetyBuzzerButton.TabIndex = 16;
            this.safetyBuzzerButton.Text = "Buzzer";
            this.safetyBuzzerButton.UseVisualStyleBackColor = true;

            // 
            // safetyRedLight
            // 
            this.safetyRedLight.Location = new System.Drawing.Point(8, 120);
            this.safetyRedLight.Name = "safetyRedLight";
            this.safetyRedLight.Size = new System.Drawing.Size(100, 23);
            this.safetyRedLight.TabIndex = 17;
            this.safetyRedLight.Text = "Red Light";
            this.safetyRedLight.UseVisualStyleBackColor = true;

            // 
            // safetyYellowLight
            // 
            this.safetyYellowLight.Location = new System.Drawing.Point(8, 150);
            this.safetyYellowLight.Name = "safetyYellowLight";
            this.safetyYellowLight.Size = new System.Drawing.Size(100, 23);
            this.safetyYellowLight.TabIndex = 18;
            this.safetyYellowLight.Text = "Yellow Light";
            this.safetyYellowLight.UseVisualStyleBackColor = true;

            // 
            // safetyGreenLight
            // 
            this.safetyGreenLight.Location = new System.Drawing.Point(8, 180);
            this.safetyGreenLight.Name = "safetyGreenLight";
            this.safetyGreenLight.Size = new System.Drawing.Size(100, 23);
            this.safetyGreenLight.TabIndex = 19;
            this.safetyGreenLight.Text = "Green Light";
            this.safetyGreenLight.UseVisualStyleBackColor = true;

            // 
            // pressureSensorLabel
            // 
            this.pressureSensorLabel.AutoSize = true;
            this.pressureSensorLabel.Location = new System.Drawing.Point(8, 210);
            this.pressureSensorLabel.Name = "pressureSensorLabel";
            this.pressureSensorLabel.Size = new System.Drawing.Size(100, 13);
            this.pressureSensorLabel.TabIndex = 20;
            this.pressureSensorLabel.Text = "Pressure: N/A";

            // 
            // Assem_Form
            // 
            this.AutoScaleDimensions = new System.Drawing.SizeF(6F, 13F);
            this.AutoScaleMode = System.Windows.Forms.AutoScaleMode.Font;
            this.ClientSize = new System.Drawing.Size(784, 667);
            this.Controls.Add(this.mainTabControl);
            this.Name = "Assem_Form";
            this.Text = "Assembly Machine Control";
            this.mainTabControl.ResumeLayout(false);
            this.robotAPage.ResumeLayout(false);
            this.imgprocPage.ResumeLayout(false);
            this.imgprocPage.PerformLayout();
            this.tabControl_Vision.ResumeLayout(false);
            this.CameraInRobotAPage.ResumeLayout(false);
            this.CameraInRobotBPage.ResumeLayout(false);
            this.CameraToHandPage.ResumeLayout(false);
            this.alignPage.ResumeLayout(false);
            this.alignPage.PerformLayout();
            this.groupBox1.ResumeLayout(false);
            this.groupBox7.ResumeLayout(false);
            this.tabControl1.ResumeLayout(false);
            this.tabPage1.ResumeLayout(false);
            this.tabPage2.ResumeLayout(false);
            this.groupBox6.ResumeLayout(false);
        }

        private System.Windows.Forms.TabControl mainTabControl;
        private System.Windows.Forms.TabPage robotAPage;
        private System.Windows.Forms.Panel robotPositionTunerPanel;
        private System.Windows.Forms.Panel robotControlPanel;
        private System.Windows.Forms.TabPage imgprocPage;
        private System.Windows.Forms.TabControl tcCCDDisplaySelect;
        private System.Windows.Forms.Label label1;
        private System.Windows.Forms.ComboBox cbImgProcReceipe;
        private System.Windows.Forms.TabControl tabControl_Vision;
        private System.Windows.Forms.TabPage CameraInRobotAPage;
        private System.Windows.Forms.Panel imgprocPanel_CameraInRobotA;
        private System.Windows.Forms.TabPage CameraInRobotBPage;
        private System.Windows.Forms.Panel imgprocPanel_CameraInRobotB;
        private System.Windows.Forms.TabPage CameraToHandPage;
        private System.Windows.Forms.Panel imgprocPanel_CameraToHand;
        private System.Windows.Forms.TabPage alignPage;
        private System.Windows.Forms.GroupBox groupBox1;
        private System.Windows.Forms.Panel alignPanel_CameraInRobotB;
        private System.Windows.Forms.GroupBox groupBox7;
        private System.Windows.Forms.TabControl tabControl1;
        private System.Windows.Forms.TabPage tabPage1;
        private System.Windows.Forms.Panel alignPanel_CameraToRobotA;
        private System.Windows.Forms.TabPage tabPage2;
        private System.Windows.Forms.Panel alignPanel_CameraToRobotB;
        private System.Windows.Forms.GroupBox groupBox6;
        private System.Windows.Forms.Panel alignPanel_CameraInRobotA;
        private System.Windows.Forms.Label label2;
        private System.Windows.Forms.ComboBox cbAlignmentReceipe;
        private System.Windows.Forms.CheckBox pauseButton;
        private System.Windows.Forms.Button safetyBuzzerButton;
        private System.Windows.Forms.CheckBox safetyRedLight;
        private System.Windows.Forms.CheckBox safetyYellowLight;
        private System.Windows.Forms.CheckBox safetyGreenLight;
        private System.Windows.Forms.Label pressureSensorLabel;

        private void cbImgProcReceipe_SelectedIndexChanged(object sender, System.EventArgs e)
        {
            // Placeholder for event handler
        }
    }
}
```