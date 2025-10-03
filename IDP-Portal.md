我跟你說，我現在終於懂了為甚麼之前我們需要在`IOTable.csv`裡面定義這六個欄位(Key、CardIndex、DI/DO、Port、Bit、DeviceType)了!

Key | CardIndex | DI/DO | Port | Bit | DeviceType
-- | -- | -- | -- | -- | --
Safety_EmergencyStop | 0 | I | 0 | 0 | inputLB_


原理是這樣的:它會把`DeviceType`和`Key`合在一起，變成一個keyword如`inputLB_Safety_EmergencyStop`。然後在一個`SharedLibrary\mtd-share-lib-mtdcomponents\IOComponent.cs`內，它會建立一個叫`MtdComponent`的namespace把這些所有的元件映射到一個一個的物件去!

最後，在我們的GUI，也就是`xxxForm.Designer.cs`這隻腳本內，他會引用`MtdComponent`這個namespace把這些物件生成出來，所以我們之前在`xxxForm.Designer.cs`定義的都是錯的!必須重新生成才行!

主管給了我一個可以跑起來的範例專案，名稱為`TY_AXM25`，雖然功能和我們的終極目標(機械手臂夾取物品從 A 移動到 B，相機拍照，再到 C 放下並報警，重複執行)不一樣，但我可以透過改`xxxForm.Designer.cs`的方式去創建我們需要的元件!

請評估以下`xxxForm.Designer.cs`的內容，告訴我那些要保留，那些要移除，來達到我們的終極目標:

```

namespace TY_AXM25_DOE
{
    partial class TY_AXM25Form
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
            this.robotPage = new System.Windows.Forms.TabPage();
            this.robotUiControl_EpsonRobot = new RobotUiLibrary.RobotUiControl();
            this.singleRunPage = new System.Windows.Forms.TabPage();
            this.groupBox4 = new System.Windows.Forms.GroupBox();
            this.clampThreadStepRunUI = new AutoProcess.ThreadStepRunUI();
            this.robotThreadCommunicationControl = new AutoProcess.ThreadCommunicationControl();
            this.gbSingleRunRobot = new System.Windows.Forms.GroupBox();
            this.robotThreadStepRunUI = new AutoProcess.ThreadStepRunUI();
            this.cbRobotStart = new System.Windows.Forms.CheckBox();
            this.gbChoice = new System.Windows.Forms.GroupBox();
            this.label1 = new System.Windows.Forms.Label();
            this.tbTimes = new System.Windows.Forms.TextBox();
            this.numUD_LoopTimes = new System.Windows.Forms.NumericUpDown();
            this.lbLoopTimes = new System.Windows.Forms.Label();
            this.groupBox1 = new System.Windows.Forms.GroupBox();
            this.inputLB_Safety_DoorSensor = new IoControl.InputLabel();
            this.inputLB_Safety_EmergencyStop = new IoControl.InputLabel();
            this.pressureSensorLB_Safety_Total_2In_PressureSensor = new MtdComponent.PressureSensorLabel();
            this.dioPage2 = new System.Windows.Forms.TabPage();
            this.cylinderCTRL_Clamp_PickCable_2In2Out_Cylinder = new MtdComponent.CylinderControl();
            this.cylinderCTRL_Clamp_ClampX_2In2Out_Cylinder = new MtdComponent.CylinderControl();
            this.cylinderCTRL_Clamp_ClampZ_2In2Out_Cylinder = new MtdComponent.CylinderControl();
            this.groupBox5 = new System.Windows.Forms.GroupBox();
            this.inputLB_Clamp_Out_Sensor = new IoControl.InputLabel();
            this.inputLB_Clamp_In_Sensor = new IoControl.InputLabel();
            this.inputLB_Clamp_CheckCable_Sensor = new IoControl.InputLabel();
            this.inputLB_Clamp_OPReady = new IoControl.InputLabel();
            this.groupBox2 = new System.Windows.Forms.GroupBox();
            this.outputCB_Clamp_HandShake_ReadyToPlace = new IoControl.OutputCheckBox();
            this.outputCB_Clamp_HandShake_OnPickPos = new IoControl.OutputCheckBox();
            this.outputCB_Clamp_HandShake_WaitCable = new IoControl.OutputCheckBox();
            this.inputLB_Clamp_HandShake_RbReadyToPick = new IoControl.InputLabel();
            this.inputLB_Robot_CheckCable_Sensor = new IoControl.InputLabel();
            this.inputLB_Robot_Shell_Sensor = new IoControl.InputLabel();
            this.groupBox3 = new System.Windows.Forms.GroupBox();
            this.inputLB_Robot_PCB_Sensor = new IoControl.InputLabel();
            this.HandShake = new System.Windows.Forms.GroupBox();
            this.outputCB_Robot_HandShake_ReadyToInsert = new IoControl.OutputCheckBox();
            this.outputCB_Robot_HandShake_ReadyToPlace = new IoControl.OutputCheckBox();
            this.outputCB_Robot_HandShake_ReadyToPick = new IoControl.OutputCheckBox();
            this.inputLB_Robot_HandShake_ShellIsReady = new IoControl.InputLabel();
            this.inputLB_Robot_HandShake_PCBIsReady = new IoControl.InputLabel();
            this.inputLB_Robot_HandShake_ClampOnPiskPos = new IoControl.InputLabel();
            this.cylinderCTRL_Robot_PickCable_2In2Out_Cylinder = new MtdComponent.CylinderControl();
            this.tabPage1 = new System.Windows.Forms.TabPage();
            this.inputLB_Robot_ISA_Automator = new IoControl.InputLabel();
            this.gbResult.SuspendLayout();
            this.mainPage.SuspendLayout();
            this.dioPage.SuspendLayout();
            this.tabControl.SuspendLayout();
            this.robotPage.SuspendLayout();
            this.singleRunPage.SuspendLayout();
            this.groupBox4.SuspendLayout();
            this.gbSingleRunRobot.SuspendLayout();
            this.gbChoice.SuspendLayout();
            ((System.ComponentModel.ISupportInitialize)(this.numUD_LoopTimes)).BeginInit();
            this.dioPage2.SuspendLayout();
            this.groupBox5.SuspendLayout();
            this.groupBox2.SuspendLayout();
            this.groupBox3.SuspendLayout();
            this.HandShake.SuspendLayout();
            this.tabPage1.SuspendLayout();
            this.SuspendLayout();
            // 
            // mainPage
            // 
            this.mainPage.Size = new System.Drawing.Size(1067, 729);
            this.mainPage.Click += new System.EventHandler(this.mainPage_Click);
            // 
            // dioPage
            // 
            this.dioPage.Controls.Add(this.cylinderCTRL_Robot_PickCable_2In2Out_Cylinder);
            this.dioPage.Controls.Add(this.HandShake);
            this.dioPage.Controls.Add(this.groupBox3);
            this.dioPage.Controls.Add(this.inputLB_Safety_DoorSensor);
            this.dioPage.Controls.Add(this.inputLB_Safety_EmergencyStop);
            this.dioPage.Controls.Add(this.gbChoice);
            this.dioPage.Controls.Add(this.pressureSensorLB_Safety_Total_2In_PressureSensor);
            this.dioPage.Controls.Add(this.cbRobotStart);
            this.dioPage.Size = new System.Drawing.Size(1067, 729);
            this.dioPage.Text = "RobotDIO";
            // 
            // tabControl
            // 
            this.tabControl.Controls.Add(this.dioPage2);
            this.tabControl.Controls.Add(this.robotPage);
            this.tabControl.Controls.Add(this.singleRunPage);
            this.tabControl.Controls.Add(this.tabPage1);
            this.tabControl.Location = new System.Drawing.Point(408, 1);
            this.tabControl.Size = new System.Drawing.Size(1075, 762);
            this.tabControl.Controls.SetChildIndex(this.tabPage1, 0);
            this.tabControl.Controls.SetChildIndex(this.singleRunPage, 0);
            this.tabControl.Controls.SetChildIndex(this.robotPage, 0);
            this.tabControl.Controls.SetChildIndex(this.dioPage2, 0);
            this.tabControl.Controls.SetChildIndex(this.dioPage, 0);
            this.tabControl.Controls.SetChildIndex(this.mainPage, 0);
            // 
            // lbMsg
            // 
            this.lbMsg.Size = new System.Drawing.Size(630, 865);
            // 
            // robotPage
            // 
            this.robotPage.Controls.Add(this.robotUiControl_EpsonRobot);
            this.robotPage.Location = new System.Drawing.Point(4, 29);
            this.robotPage.Name = "robotPage";
            this.robotPage.Size = new System.Drawing.Size(1067, 729);
            this.robotPage.TabIndex = 2;
            this.robotPage.Text = "Robot";
            this.robotPage.UseVisualStyleBackColor = true;
            // 
            // robotUiControl_EpsonRobot
            // 
            this.robotUiControl_EpsonRobot.AutoSizeMode = System.Windows.Forms.AutoSizeMode.GrowAndShrink;
            this.robotUiControl_EpsonRobot.ForeColor = System.Drawing.Color.Transparent;
            this.robotUiControl_EpsonRobot.Location = new System.Drawing.Point(8, 13);
            this.robotUiControl_EpsonRobot.Margin = new System.Windows.Forms.Padding(4);
            this.robotUiControl_EpsonRobot.Name = "robotUiControl_EpsonRobot";
            this.robotUiControl_EpsonRobot.Size = new System.Drawing.Size(700, 493);
            this.robotUiControl_EpsonRobot.TabIndex = 0;
            // 
            // singleRunPage
            // 
            this.singleRunPage.Controls.Add(this.groupBox4);
            this.singleRunPage.Controls.Add(this.robotThreadCommunicationControl);
            this.singleRunPage.Controls.Add(this.gbSingleRunRobot);
            this.singleRunPage.Location = new System.Drawing.Point(4, 29);
            this.singleRunPage.Name = "singleRunPage";
            this.singleRunPage.Size = new System.Drawing.Size(1043, 729);
            this.singleRunPage.TabIndex = 3;
            this.singleRunPage.Text = "單動測試";
            this.singleRunPage.UseVisualStyleBackColor = true;
            // 
            // groupBox4
            // 
            this.groupBox4.Controls.Add(this.clampThreadStepRunUI);
            this.groupBox4.Font = new System.Drawing.Font("微軟正黑體", 15.75F, System.Drawing.FontStyle.Bold, System.Drawing.GraphicsUnit.Point, ((byte)(136)));
            this.groupBox4.ForeColor = System.Drawing.SystemColors.HotTrack;
            this.groupBox4.Location = new System.Drawing.Point(20, 189);
            this.groupBox4.Name = "groupBox4";
            this.groupBox4.Size = new System.Drawing.Size(429, 139);
            this.groupBox4.TabIndex = 10;
            this.groupBox4.TabStop = false;
            this.groupBox4.Text = "Clamp單動測試";
            // 
            // clampThreadStepRunUI
            // 
            this.clampThreadStepRunUI.Font = new System.Drawing.Font("微軟正黑體", 12F, System.Drawing.FontStyle.Regular, System.Drawing.GraphicsUnit.Point, ((byte)(136)));
            this.clampThreadStepRunUI.Location = new System.Drawing.Point(5, 24);
            this.clampThreadStepRunUI.Name = "clampThreadStepRunUI";
            this.clampThreadStepRunUI.Size = new System.Drawing.Size(418, 109);
            this.clampThreadStepRunUI.TabIndex = 12;
            // 
            // robotThreadCommunicationControl
            // 
            this.robotThreadCommunicationControl.Location = new System.Drawing.Point(453, 33);
            this.robotThreadCommunicationControl.Margin = new System.Windows.Forms.Padding(2);
            this.robotThreadCommunicationControl.Name = "robotThreadCommunicationControl";
            this.robotThreadCommunicationControl.Size = new System.Drawing.Size(330, 132);
            this.robotThreadCommunicationControl.TabIndex = 11;
            this.robotThreadCommunicationControl.ThreadName = "ThreadVarName";
            // 
            // gbSingleRunRobot
            // 
            this.gbSingleRunRobot.Controls.Add(this.robotThreadStepRunUI);
            this.gbSingleRunRobot.Font = new System.Drawing.Font("微軟正黑體", 15.75F, System.Drawing.FontStyle.Bold, System.Drawing.GraphicsUnit.Point, ((byte)(136)));
            this.gbSingleRunRobot.ForeColor = System.Drawing.SystemColors.HotTrack;
            this.gbSingleRunRobot.Location = new System.Drawing.Point(20, 25);
            this.gbSingleRunRobot.Name = "gbSingleRunRobot";
            this.gbSingleRunRobot.Size = new System.Drawing.Size(429, 139);
            this.gbSingleRunRobot.TabIndex = 9;
            this.gbSingleRunRobot.TabStop = false;
            this.gbSingleRunRobot.Text = "Robot單動測試";
            // 
            // robotThreadStepRunUI
            // 
            this.robotThreadStepRunUI.Font = new System.Drawing.Font("微軟正黑體", 12F, System.Drawing.FontStyle.Regular, System.Drawing.GraphicsUnit.Point, ((byte)(136)));
            this.robotThreadStepRunUI.Location = new System.Drawing.Point(5, 22);
            this.robotThreadStepRunUI.Name = "robotThreadStepRunUI";
            this.robotThreadStepRunUI.Size = new System.Drawing.Size(418, 109);
            this.robotThreadStepRunUI.TabIndex = 0;
            // 
            // cbRobotStart
            // 
            this.cbRobotStart.AutoSize = true;
            this.cbRobotStart.Font = new System.Drawing.Font("微軟正黑體", 14.25F, System.Drawing.FontStyle.Bold, System.Drawing.GraphicsUnit.Point, ((byte)(136)));
            this.cbRobotStart.ForeColor = System.Drawing.SystemColors.Desktop;
            this.cbRobotStart.Location = new System.Drawing.Point(477, 160);
            this.cbRobotStart.Name = "cbRobotStart";
            this.cbRobotStart.Size = new System.Drawing.Size(143, 28);
            this.cbRobotStart.TabIndex = 0;
            this.cbRobotStart.Text = "手臂開始訊號";
            this.cbRobotStart.UseVisualStyleBackColor = true;
            this.cbRobotStart.CheckedChanged += new System.EventHandler(this.cbRobotStart_CheckedChanged);
            // 
            // gbChoice
            // 
            this.gbChoice.Controls.Add(this.label1);
            this.gbChoice.Controls.Add(this.tbTimes);
            this.gbChoice.Controls.Add(this.numUD_LoopTimes);
            this.gbChoice.Controls.Add(this.lbLoopTimes);
            this.gbChoice.Font = new System.Drawing.Font("微軟正黑體", 15.75F, System.Drawing.FontStyle.Bold, System.Drawing.GraphicsUnit.Point, ((byte)(136)));
            this.gbChoice.ForeColor = System.Drawing.SystemColors.HotTrack;
            this.gbChoice.Location = new System.Drawing.Point(453, 15);
            this.gbChoice.Name = "gbChoice";
            this.gbChoice.Size = new System.Drawing.Size(241, 134);
            this.gbChoice.TabIndex = 1;
            this.gbChoice.TabStop = false;
            this.gbChoice.Text = "其他";
            // 
            // label1
            // 
            this.label1.AutoSize = true;
            this.label1.Font = new System.Drawing.Font("微軟正黑體", 14.25F, System.Drawing.FontStyle.Bold, System.Drawing.GraphicsUnit.Point, ((byte)(136)));
            this.label1.ForeColor = System.Drawing.SystemColors.Desktop;
            this.label1.Location = new System.Drawing.Point(6, 100);
            this.label1.Name = "label1";
            this.label1.Size = new System.Drawing.Size(91, 24);
            this.label1.TabIndex = 4;
            this.label1.Text = "完成次數:";
            // 
            // tbTimes
            // 
            this.tbTimes.Location = new System.Drawing.Point(103, 89);
            this.tbTimes.Name = "tbTimes";
            this.tbTimes.Size = new System.Drawing.Size(128, 35);
            this.tbTimes.TabIndex = 3;
            // 
            // numUD_LoopTimes
            // 
            this.numUD_LoopTimes.Font = new System.Drawing.Font("微軟正黑體", 14.25F, System.Drawing.FontStyle.Bold, System.Drawing.GraphicsUnit.Point, ((byte)(136)));
            this.numUD_LoopTimes.Location = new System.Drawing.Point(132, 38);
            this.numUD_LoopTimes.Minimum = new decimal(new int[] {
            1,
            0,
            0,
            0});
            this.numUD_LoopTimes.Name = "numUD_LoopTimes";
            this.numUD_LoopTimes.Size = new System.Drawing.Size(99, 33);
            this.numUD_LoopTimes.TabIndex = 2;
            this.numUD_LoopTimes.Value = new decimal(new int[] {
            1,
            0,
            0,
            0});
            this.numUD_LoopTimes.ValueChanged += new System.EventHandler(this.numUD_LoopTimes_ValueChanged);
            // 
            // lbLoopTimes
            // 
            this.lbLoopTimes.AutoSize = true;
            this.lbLoopTimes.Font = new System.Drawing.Font("微軟正黑體", 14.25F, System.Drawing.FontStyle.Bold, System.Drawing.GraphicsUnit.Point, ((byte)(136)));
            this.lbLoopTimes.ForeColor = System.Drawing.SystemColors.Desktop;
            this.lbLoopTimes.Location = new System.Drawing.Point(6, 45);
            this.lbLoopTimes.Name = "lbLoopTimes";
            this.lbLoopTimes.Size = new System.Drawing.Size(129, 24);
            this.lbLoopTimes.TabIndex = 1;
            this.lbLoopTimes.Text = "測試次數設定:";
            // 
            // groupBox1
            // 
            this.groupBox1.Font = new System.Drawing.Font("微軟正黑體", 14.25F, System.Drawing.FontStyle.Bold, System.Drawing.GraphicsUnit.Point, ((byte)(136)));
            this.groupBox1.Location = new System.Drawing.Point(28, 30);
            this.groupBox1.Name = "groupBox1";
            this.groupBox1.Size = new System.Drawing.Size(222, 110);
            this.groupBox1.TabIndex = 2;
            this.groupBox1.TabStop = false;
            this.groupBox1.Text = "InputSensor";
            // 
            // inputLB_Safety_DoorSensor
            // 
            this.inputLB_Safety_DoorSensor.Font = new System.Drawing.Font("微軟正黑體", 12F, System.Drawing.FontStyle.Bold, System.Drawing.GraphicsUnit.Point, ((byte)(136)));
            this.inputLB_Safety_DoorSensor.ForeColor = System.Drawing.SystemColors.Highlight;
            this.inputLB_Safety_DoorSensor.InputLabelText = "門檢";
            this.inputLB_Safety_DoorSensor.InputLabelTextAlign = System.Drawing.ContentAlignment.MiddleCenter;
            this.inputLB_Safety_DoorSensor.Location = new System.Drawing.Point(477, 212);
            this.inputLB_Safety_DoorSensor.Margin = new System.Windows.Forms.Padding(2, 2, 2, 2);
            this.inputLB_Safety_DoorSensor.Name = "inputLB_Safety_DoorSensor";
            this.inputLB_Safety_DoorSensor.OffColor = System.Drawing.Color.Red;
            this.inputLB_Safety_DoorSensor.OnColor = System.Drawing.Color.Gray;
            this.inputLB_Safety_DoorSensor.Size = new System.Drawing.Size(150, 33);
            this.inputLB_Safety_DoorSensor.TabIndex = 8;
            // 
            // inputLB_Safety_EmergencyStop
            // 
            this.inputLB_Safety_EmergencyStop.Font = new System.Drawing.Font("微軟正黑體", 12F, System.Drawing.FontStyle.Bold, System.Drawing.GraphicsUnit.Point, ((byte)(136)));
            this.inputLB_Safety_EmergencyStop.ForeColor = System.Drawing.SystemColors.Highlight;
            this.inputLB_Safety_EmergencyStop.InputLabelText = "急停";
            this.inputLB_Safety_EmergencyStop.InputLabelTextAlign = System.Drawing.ContentAlignment.MiddleCenter;
            this.inputLB_Safety_EmergencyStop.Location = new System.Drawing.Point(477, 246);
            this.inputLB_Safety_EmergencyStop.Margin = new System.Windows.Forms.Padding(2, 2, 2, 2);
            this.inputLB_Safety_EmergencyStop.Name = "inputLB_Safety_EmergencyStop";
            this.inputLB_Safety_EmergencyStop.OffColor = System.Drawing.Color.Red;
            this.inputLB_Safety_EmergencyStop.OnColor = System.Drawing.Color.Gray;
            this.inputLB_Safety_EmergencyStop.Size = new System.Drawing.Size(150, 30);
            this.inputLB_Safety_EmergencyStop.TabIndex = 9;
            // 
            // pressureSensorLB_Safety_Total_2In_PressureSensor
            // 
            this.pressureSensorLB_Safety_Total_2In_PressureSensor.Font = new System.Drawing.Font("微軟正黑體", 12F, System.Drawing.FontStyle.Bold, System.Drawing.GraphicsUnit.Point, ((byte)(136)));
            this.pressureSensorLB_Safety_Total_2In_PressureSensor.ForeColor = System.Drawing.SystemColors.Highlight;
            this.pressureSensorLB_Safety_Total_2In_PressureSensor.LabelText = "總氣壓檢知";
            this.pressureSensorLB_Safety_Total_2In_PressureSensor.Location = new System.Drawing.Point(477, 280);
            this.pressureSensorLB_Safety_Total_2In_PressureSensor.Margin = new System.Windows.Forms.Padding(2, 2, 2, 2);
            this.pressureSensorLB_Safety_Total_2In_PressureSensor.Name = "pressureSensorLB_Safety_Total_2In_PressureSensor";
            this.pressureSensorLB_Safety_Total_2In_PressureSensor.NothingColor = System.Drawing.Color.Gray;
            this.pressureSensorLB_Safety_Total_2In_PressureSensor.Size = new System.Drawing.Size(150, 30);
            this.pressureSensorLB_Safety_Total_2In_PressureSensor.TabIndex = 10;
            // 
            // dioPage2
            // 
            this.dioPage2.Controls.Add(this.cylinderCTRL_Clamp_PickCable_2In2Out_Cylinder);
            this.dioPage2.Controls.Add(this.cylinderCTRL_Clamp_ClampX_2In2Out_Cylinder);
            this.dioPage2.Controls.Add(this.cylinderCTRL_Clamp_ClampZ_2In2Out_Cylinder);
            this.dioPage2.Controls.Add(this.groupBox5);
            this.dioPage2.Controls.Add(this.groupBox2);
            this.dioPage2.Location = new System.Drawing.Point(4, 29);
            this.dioPage2.Name = "dioPage2";
            this.dioPage2.Padding = new System.Windows.Forms.Padding(3);
            this.dioPage2.Size = new System.Drawing.Size(1043, 729);
            this.dioPage2.TabIndex = 4;
            this.dioPage2.Text = "ClampDIO";
            this.dioPage2.UseVisualStyleBackColor = true;
            // 
            // cylinderCTRL_Clamp_PickCable_2In2Out_Cylinder
            // 
            this.cylinderCTRL_Clamp_PickCable_2In2Out_Cylinder.CheckBoxInText = "開";
            this.cylinderCTRL_Clamp_PickCable_2In2Out_Cylinder.CheckBoxOutText = "夾";
            this.cylinderCTRL_Clamp_PickCable_2In2Out_Cylinder.CheckBoxReleaseText = "Release";
            this.cylinderCTRL_Clamp_PickCable_2In2Out_Cylinder.CylinderDisplayText = "夾爪";
            this.cylinderCTRL_Clamp_PickCable_2In2Out_Cylinder.Location = new System.Drawing.Point(464, 237);
            this.cylinderCTRL_Clamp_PickCable_2In2Out_Cylinder.Margin = new System.Windows.Forms.Padding(2);
            this.cylinderCTRL_Clamp_PickCable_2In2Out_Cylinder.Name = "cylinderCTRL_Clamp_PickCable_2In2Out_Cylinder";
            this.cylinderCTRL_Clamp_PickCable_2In2Out_Cylinder.Size = new System.Drawing.Size(225, 96);
            this.cylinderCTRL_Clamp_PickCable_2In2Out_Cylinder.TabIndex = 41;
            // 
            // cylinderCTRL_Clamp_ClampX_2In2Out_Cylinder
            // 
            this.cylinderCTRL_Clamp_ClampX_2In2Out_Cylinder.CheckBoxInText = "回";
            this.cylinderCTRL_Clamp_ClampX_2In2Out_Cylinder.CheckBoxOutText = "出";
            this.cylinderCTRL_Clamp_ClampX_2In2Out_Cylinder.CheckBoxReleaseText = "Release";
            this.cylinderCTRL_Clamp_ClampX_2In2Out_Cylinder.CylinderDisplayText = "X方向";
            this.cylinderCTRL_Clamp_ClampX_2In2Out_Cylinder.Location = new System.Drawing.Point(464, 128);
            this.cylinderCTRL_Clamp_ClampX_2In2Out_Cylinder.Margin = new System.Windows.Forms.Padding(2);
            this.cylinderCTRL_Clamp_ClampX_2In2Out_Cylinder.Name = "cylinderCTRL_Clamp_ClampX_2In2Out_Cylinder";
            this.cylinderCTRL_Clamp_ClampX_2In2Out_Cylinder.Size = new System.Drawing.Size(225, 96);
            this.cylinderCTRL_Clamp_ClampX_2In2Out_Cylinder.TabIndex = 40;
            // 
            // cylinderCTRL_Clamp_ClampZ_2In2Out_Cylinder
            // 
            this.cylinderCTRL_Clamp_ClampZ_2In2Out_Cylinder.CheckBoxInText = "上";
            this.cylinderCTRL_Clamp_ClampZ_2In2Out_Cylinder.CheckBoxOutText = "下";
            this.cylinderCTRL_Clamp_ClampZ_2In2Out_Cylinder.CheckBoxReleaseText = "Release";
            this.cylinderCTRL_Clamp_ClampZ_2In2Out_Cylinder.CylinderDisplayText = "Z方向";
            this.cylinderCTRL_Clamp_ClampZ_2In2Out_Cylinder.Location = new System.Drawing.Point(464, 18);
            this.cylinderCTRL_Clamp_ClampZ_2In2Out_Cylinder.Margin = new System.Windows.Forms.Padding(2);
            this.cylinderCTRL_Clamp_ClampZ_2In2Out_Cylinder.Name = "cylinderCTRL_Clamp_ClampZ_2In2Out_Cylinder";
            this.cylinderCTRL_Clamp_ClampZ_2In2Out_Cylinder.Size = new System.Drawing.Size(225, 96);
            this.cylinderCTRL_Clamp_ClampZ_2In2Out_Cylinder.TabIndex = 39;
            // 
            // groupBox5
            // 
            this.groupBox5.Controls.Add(this.inputLB_Clamp_Out_Sensor);
            this.groupBox5.Controls.Add(this.inputLB_Clamp_In_Sensor);
            this.groupBox5.Controls.Add(this.inputLB_Clamp_CheckCable_Sensor);
            this.groupBox5.Controls.Add(this.inputLB_Clamp_OPReady);
            this.groupBox5.Font = new System.Drawing.Font("微軟正黑體", 14.25F, System.Drawing.FontStyle.Bold, System.Drawing.GraphicsUnit.Point, ((byte)(136)));
            this.groupBox5.Location = new System.Drawing.Point(15, 15);
            this.groupBox5.Name = "groupBox5";
            this.groupBox5.Size = new System.Drawing.Size(230, 197);
            this.groupBox5.TabIndex = 13;
            this.groupBox5.TabStop = false;
            this.groupBox5.Text = "inputSensor";
            // 
            // inputLB_Clamp_Out_Sensor
            // 
            this.inputLB_Clamp_Out_Sensor.InputLabelText = "Out";
            this.inputLB_Clamp_Out_Sensor.InputLabelTextAlign = System.Drawing.ContentAlignment.MiddleCenter;
            this.inputLB_Clamp_Out_Sensor.Location = new System.Drawing.Point(24, 144);
            this.inputLB_Clamp_Out_Sensor.Margin = new System.Windows.Forms.Padding(4);
            this.inputLB_Clamp_Out_Sensor.Name = "inputLB_Clamp_Out_Sensor";
            this.inputLB_Clamp_Out_Sensor.OffColor = System.Drawing.Color.Gray;
            this.inputLB_Clamp_Out_Sensor.OnColor = System.Drawing.Color.ForestGreen;
            this.inputLB_Clamp_Out_Sensor.Size = new System.Drawing.Size(192, 46);
            this.inputLB_Clamp_Out_Sensor.TabIndex = 14;
            // 
            // inputLB_Clamp_In_Sensor
            // 
            this.inputLB_Clamp_In_Sensor.InputLabelText = "In";
            this.inputLB_Clamp_In_Sensor.InputLabelTextAlign = System.Drawing.ContentAlignment.MiddleCenter;
            this.inputLB_Clamp_In_Sensor.Location = new System.Drawing.Point(24, 109);
            this.inputLB_Clamp_In_Sensor.Margin = new System.Windows.Forms.Padding(4);
            this.inputLB_Clamp_In_Sensor.Name = "inputLB_Clamp_In_Sensor";
            this.inputLB_Clamp_In_Sensor.OffColor = System.Drawing.Color.Gray;
            this.inputLB_Clamp_In_Sensor.OnColor = System.Drawing.Color.ForestGreen;
            this.inputLB_Clamp_In_Sensor.Size = new System.Drawing.Size(192, 36);
            this.inputLB_Clamp_In_Sensor.TabIndex = 13;
            // 
            // inputLB_Clamp_CheckCable_Sensor
            // 
            this.inputLB_Clamp_CheckCable_Sensor.InputLabelText = "CheckCable";
            this.inputLB_Clamp_CheckCable_Sensor.InputLabelTextAlign = System.Drawing.ContentAlignment.MiddleCenter;
            this.inputLB_Clamp_CheckCable_Sensor.Location = new System.Drawing.Point(24, 78);
            this.inputLB_Clamp_CheckCable_Sensor.Margin = new System.Windows.Forms.Padding(4);
            this.inputLB_Clamp_CheckCable_Sensor.Name = "inputLB_Clamp_CheckCable_Sensor";
            this.inputLB_Clamp_CheckCable_Sensor.OffColor = System.Drawing.Color.Gray;
            this.inputLB_Clamp_CheckCable_Sensor.OnColor = System.Drawing.Color.ForestGreen;
            this.inputLB_Clamp_CheckCable_Sensor.Size = new System.Drawing.Size(192, 36);
            this.inputLB_Clamp_CheckCable_Sensor.TabIndex = 12;
            // 
            // inputLB_Clamp_OPReady
            // 
            this.inputLB_Clamp_OPReady.InputLabelText = "OPReady";
            this.inputLB_Clamp_OPReady.InputLabelTextAlign = System.Drawing.ContentAlignment.MiddleCenter;
            this.inputLB_Clamp_OPReady.Location = new System.Drawing.Point(24, 34);
            this.inputLB_Clamp_OPReady.Margin = new System.Windows.Forms.Padding(4);
            this.inputLB_Clamp_OPReady.Name = "inputLB_Clamp_OPReady";
            this.inputLB_Clamp_OPReady.OffColor = System.Drawing.Color.Gray;
            this.inputLB_Clamp_OPReady.OnColor = System.Drawing.Color.ForestGreen;
            this.inputLB_Clamp_OPReady.Size = new System.Drawing.Size(192, 46);
            this.inputLB_Clamp_OPReady.TabIndex = 11;
            // 
            // groupBox2
            // 
            this.groupBox2.Controls.Add(this.outputCB_Clamp_HandShake_ReadyToPlace);
            this.groupBox2.Controls.Add(this.outputCB_Clamp_HandShake_OnPickPos);
            this.groupBox2.Controls.Add(this.outputCB_Clamp_HandShake_WaitCable);
            this.groupBox2.Controls.Add(this.inputLB_Clamp_HandShake_RbReadyToPick);
            this.groupBox2.Font = new System.Drawing.Font("微軟正黑體", 14F, System.Drawing.FontStyle.Regular, System.Drawing.GraphicsUnit.Point, ((byte)(136)));
            this.groupBox2.Location = new System.Drawing.Point(24, 234);
            this.groupBox2.Name = "groupBox2";
            this.groupBox2.Size = new System.Drawing.Size(418, 184);
            this.groupBox2.TabIndex = 12;
            this.groupBox2.TabStop = false;
            this.groupBox2.Text = "HandShake";
            // 
            // outputCB_Clamp_HandShake_ReadyToPlace
            // 
            this.outputCB_Clamp_HandShake_ReadyToPlace.Location = new System.Drawing.Point(241, 117);
            this.outputCB_Clamp_HandShake_ReadyToPlace.Margin = new System.Windows.Forms.Padding(2);
            this.outputCB_Clamp_HandShake_ReadyToPlace.Name = "outputCB_Clamp_HandShake_ReadyToPlace";
            this.outputCB_Clamp_HandShake_ReadyToPlace.OutputCheckBoxOffText = "OFF";
            this.outputCB_Clamp_HandShake_ReadyToPlace.OutputCheckBoxOnText = "ON";
            this.outputCB_Clamp_HandShake_ReadyToPlace.OutputCheckBoxText = "ReadyToPlace";
            this.outputCB_Clamp_HandShake_ReadyToPlace.OutputCheckBoxTextAlign = System.Drawing.ContentAlignment.MiddleCenter;
            this.outputCB_Clamp_HandShake_ReadyToPlace.Size = new System.Drawing.Size(225, 45);
            this.outputCB_Clamp_HandShake_ReadyToPlace.TabIndex = 5;
            // 
            // outputCB_Clamp_HandShake_OnPickPos
            // 
            this.outputCB_Clamp_HandShake_OnPickPos.Location = new System.Drawing.Point(241, 75);
            this.outputCB_Clamp_HandShake_OnPickPos.Margin = new System.Windows.Forms.Padding(2);
            this.outputCB_Clamp_HandShake_OnPickPos.Name = "outputCB_Clamp_HandShake_OnPickPos";
            this.outputCB_Clamp_HandShake_OnPickPos.OutputCheckBoxOffText = "OFF";
            this.outputCB_Clamp_HandShake_OnPickPos.OutputCheckBoxOnText = "ON";
            this.outputCB_Clamp_HandShake_OnPickPos.OutputCheckBoxText = "OnPickPos";
            this.outputCB_Clamp_HandShake_OnPickPos.OutputCheckBoxTextAlign = System.Drawing.ContentAlignment.MiddleCenter;
            this.outputCB_Clamp_HandShake_OnPickPos.Size = new System.Drawing.Size(225, 45);
            this.outputCB_Clamp_HandShake_OnPickPos.TabIndex = 4;
            // 
            // outputCB_Clamp_HandShake_WaitCable
            // 
            this.outputCB_Clamp_HandShake_WaitCable.Location = new System.Drawing.Point(241, 32);
            this.outputCB_Clamp_HandShake_WaitCable.Margin = new System.Windows.Forms.Padding(2);
            this.outputCB_Clamp_HandShake_WaitCable.Name = "outputCB_Clamp_HandShake_WaitCable";
            this.outputCB_Clamp_HandShake_WaitCable.OutputCheckBoxOffText = "OFF";
            this.outputCB_Clamp_HandShake_WaitCable.OutputCheckBoxOnText = "ON";
            this.outputCB_Clamp_HandShake_WaitCable.OutputCheckBoxText = "WaitCable";
            this.outputCB_Clamp_HandShake_WaitCable.OutputCheckBoxTextAlign = System.Drawing.ContentAlignment.MiddleCenter;
            this.outputCB_Clamp_HandShake_WaitCable.Size = new System.Drawing.Size(225, 45);
            this.outputCB_Clamp_HandShake_WaitCable.TabIndex = 3;
            // 
            // inputLB_Clamp_HandShake_RbReadyToPick
            // 
            this.inputLB_Clamp_HandShake_RbReadyToPick.InputLabelText = "RbReadyToPick";
            this.inputLB_Clamp_HandShake_RbReadyToPick.InputLabelTextAlign = System.Drawing.ContentAlignment.MiddleCenter;
            this.inputLB_Clamp_HandShake_RbReadyToPick.Location = new System.Drawing.Point(7, 32);
            this.inputLB_Clamp_HandShake_RbReadyToPick.Margin = new System.Windows.Forms.Padding(4);
            this.inputLB_Clamp_HandShake_RbReadyToPick.Name = "inputLB_Clamp_HandShake_RbReadyToPick";
            this.inputLB_Clamp_HandShake_RbReadyToPick.OffColor = System.Drawing.Color.Gray;
            this.inputLB_Clamp_HandShake_RbReadyToPick.OnColor = System.Drawing.Color.ForestGreen;
            this.inputLB_Clamp_HandShake_RbReadyToPick.Size = new System.Drawing.Size(226, 46);
            this.inputLB_Clamp_HandShake_RbReadyToPick.TabIndex = 0;
            // 
            // inputLB_Robot_CheckCable_Sensor
            // 
            this.inputLB_Robot_CheckCable_Sensor.InputLabelText = "CheckCable";
            this.inputLB_Robot_CheckCable_Sensor.InputLabelTextAlign = System.Drawing.ContentAlignment.MiddleCenter;
            this.inputLB_Robot_CheckCable_Sensor.Location = new System.Drawing.Point(24, 34);
            this.inputLB_Robot_CheckCable_Sensor.Margin = new System.Windows.Forms.Padding(4);
            this.inputLB_Robot_CheckCable_Sensor.Name = "inputLB_Robot_CheckCable_Sensor";
            this.inputLB_Robot_CheckCable_Sensor.OffColor = System.Drawing.Color.Gray;
            this.inputLB_Robot_CheckCable_Sensor.OnColor = System.Drawing.Color.ForestGreen;
            this.inputLB_Robot_CheckCable_Sensor.Size = new System.Drawing.Size(192, 46);
            this.inputLB_Robot_CheckCable_Sensor.TabIndex = 11;
            // 
            // inputLB_Robot_Shell_Sensor
            // 
            this.inputLB_Robot_Shell_Sensor.InputLabelText = "Shell";
            this.inputLB_Robot_Shell_Sensor.InputLabelTextAlign = System.Drawing.ContentAlignment.MiddleCenter;
            this.inputLB_Robot_Shell_Sensor.Location = new System.Drawing.Point(24, 78);
            this.inputLB_Robot_Shell_Sensor.Margin = new System.Windows.Forms.Padding(4);
            this.inputLB_Robot_Shell_Sensor.Name = "inputLB_Robot_Shell_Sensor";
            this.inputLB_Robot_Shell_Sensor.OffColor = System.Drawing.Color.Gray;
            this.inputLB_Robot_Shell_Sensor.OnColor = System.Drawing.Color.ForestGreen;
            this.inputLB_Robot_Shell_Sensor.Size = new System.Drawing.Size(192, 36);
            this.inputLB_Robot_Shell_Sensor.TabIndex = 12;
            // 
            // groupBox3
            // 
            this.groupBox3.Controls.Add(this.inputLB_Robot_PCB_Sensor);
            this.groupBox3.Controls.Add(this.inputLB_Robot_Shell_Sensor);
            this.groupBox3.Controls.Add(this.inputLB_Robot_CheckCable_Sensor);
            this.groupBox3.Font = new System.Drawing.Font("微軟正黑體", 14.25F, System.Drawing.FontStyle.Bold, System.Drawing.GraphicsUnit.Point, ((byte)(136)));
            this.groupBox3.Location = new System.Drawing.Point(15, 15);
            this.groupBox3.Name = "groupBox3";
            this.groupBox3.Size = new System.Drawing.Size(230, 155);
            this.groupBox3.TabIndex = 8;
            this.groupBox3.TabStop = false;
            this.groupBox3.Text = "inputSensor";
            // 
            // inputLB_Robot_PCB_Sensor
            // 
            this.inputLB_Robot_PCB_Sensor.InputLabelText = "PCB";
            this.inputLB_Robot_PCB_Sensor.InputLabelTextAlign = System.Drawing.ContentAlignment.MiddleCenter;
            this.inputLB_Robot_PCB_Sensor.Location = new System.Drawing.Point(24, 109);
            this.inputLB_Robot_PCB_Sensor.Margin = new System.Windows.Forms.Padding(4);
            this.inputLB_Robot_PCB_Sensor.Name = "inputLB_Robot_PCB_Sensor";
            this.inputLB_Robot_PCB_Sensor.OffColor = System.Drawing.Color.Gray;
            this.inputLB_Robot_PCB_Sensor.OnColor = System.Drawing.Color.ForestGreen;
            this.inputLB_Robot_PCB_Sensor.Size = new System.Drawing.Size(192, 36);
            this.inputLB_Robot_PCB_Sensor.TabIndex = 13;
            // 
            // HandShake
            // 
            this.HandShake.Controls.Add(this.outputCB_Robot_HandShake_ReadyToInsert);
            this.HandShake.Controls.Add(this.outputCB_Robot_HandShake_ReadyToPlace);
            this.HandShake.Controls.Add(this.outputCB_Robot_HandShake_ReadyToPick);
            this.HandShake.Controls.Add(this.inputLB_Robot_HandShake_ShellIsReady);
            this.HandShake.Controls.Add(this.inputLB_Robot_HandShake_PCBIsReady);
            this.HandShake.Controls.Add(this.inputLB_Robot_HandShake_ClampOnPiskPos);
            this.HandShake.Font = new System.Drawing.Font("微軟正黑體", 14F, System.Drawing.FontStyle.Regular, System.Drawing.GraphicsUnit.Point, ((byte)(136)));
            this.HandShake.Location = new System.Drawing.Point(15, 180);
            this.HandShake.Name = "HandShake";
            this.HandShake.Size = new System.Drawing.Size(433, 184);
            this.HandShake.TabIndex = 11;
            this.HandShake.TabStop = false;
            this.HandShake.Text = "HandShake";
            // 
            // outputCB_Robot_HandShake_ReadyToInsert
            // 
            this.outputCB_Robot_HandShake_ReadyToInsert.Location = new System.Drawing.Point(241, 117);
            this.outputCB_Robot_HandShake_ReadyToInsert.Margin = new System.Windows.Forms.Padding(2);
            this.outputCB_Robot_HandShake_ReadyToInsert.Name = "outputCB_Robot_HandShake_ReadyToInsert";
            this.outputCB_Robot_HandShake_ReadyToInsert.OutputCheckBoxOffText = "OFF";
            this.outputCB_Robot_HandShake_ReadyToInsert.OutputCheckBoxOnText = "ON";
            this.outputCB_Robot_HandShake_ReadyToInsert.OutputCheckBoxText = "ReadyToInsert";
            this.outputCB_Robot_HandShake_ReadyToInsert.OutputCheckBoxTextAlign = System.Drawing.ContentAlignment.MiddleCenter;
            this.outputCB_Robot_HandShake_ReadyToInsert.Size = new System.Drawing.Size(225, 45);
            this.outputCB_Robot_HandShake_ReadyToInsert.TabIndex = 5;
            // 
            // outputCB_Robot_HandShake_ReadyToPlace
            // 
            this.outputCB_Robot_HandShake_ReadyToPlace.Location = new System.Drawing.Point(241, 75);
            this.outputCB_Robot_HandShake_ReadyToPlace.Margin = new System.Windows.Forms.Padding(2);
            this.outputCB_Robot_HandShake_ReadyToPlace.Name = "outputCB_Robot_HandShake_ReadyToPlace";
            this.outputCB_Robot_HandShake_ReadyToPlace.OutputCheckBoxOffText = "OFF";
            this.outputCB_Robot_HandShake_ReadyToPlace.OutputCheckBoxOnText = "ON";
            this.outputCB_Robot_HandShake_ReadyToPlace.OutputCheckBoxText = "ReadyToPlace";
            this.outputCB_Robot_HandShake_ReadyToPlace.OutputCheckBoxTextAlign = System.Drawing.ContentAlignment.MiddleCenter;
            this.outputCB_Robot_HandShake_ReadyToPlace.Size = new System.Drawing.Size(225, 45);
            this.outputCB_Robot_HandShake_ReadyToPlace.TabIndex = 4;
            // 
            // outputCB_Robot_HandShake_ReadyToPick
            // 
            this.outputCB_Robot_HandShake_ReadyToPick.Location = new System.Drawing.Point(241, 32);
            this.outputCB_Robot_HandShake_ReadyToPick.Margin = new System.Windows.Forms.Padding(2);
            this.outputCB_Robot_HandShake_ReadyToPick.Name = "outputCB_Robot_HandShake_ReadyToPick";
            this.outputCB_Robot_HandShake_ReadyToPick.OutputCheckBoxOffText = "OFF";
            this.outputCB_Robot_HandShake_ReadyToPick.OutputCheckBoxOnText = "ON";
            this.outputCB_Robot_HandShake_ReadyToPick.OutputCheckBoxText = "ReadyToPick";
            this.outputCB_Robot_HandShake_ReadyToPick.OutputCheckBoxTextAlign = System.Drawing.ContentAlignment.MiddleCenter;
            this.outputCB_Robot_HandShake_ReadyToPick.Size = new System.Drawing.Size(225, 45);
            this.outputCB_Robot_HandShake_ReadyToPick.TabIndex = 3;
            // 
            // inputLB_Robot_HandShake_ShellIsReady
            // 
            this.inputLB_Robot_HandShake_ShellIsReady.InputLabelText = "ShellIsReady";
            this.inputLB_Robot_HandShake_ShellIsReady.InputLabelTextAlign = System.Drawing.ContentAlignment.MiddleCenter;
            this.inputLB_Robot_HandShake_ShellIsReady.Location = new System.Drawing.Point(7, 75);
            this.inputLB_Robot_HandShake_ShellIsReady.Margin = new System.Windows.Forms.Padding(4);
            this.inputLB_Robot_HandShake_ShellIsReady.Name = "inputLB_Robot_HandShake_ShellIsReady";
            this.inputLB_Robot_HandShake_ShellIsReady.OffColor = System.Drawing.Color.Gray;
            this.inputLB_Robot_HandShake_ShellIsReady.OnColor = System.Drawing.Color.ForestGreen;
            this.inputLB_Robot_HandShake_ShellIsReady.Size = new System.Drawing.Size(226, 46);
            this.inputLB_Robot_HandShake_ShellIsReady.TabIndex = 2;
            // 
            // inputLB_Robot_HandShake_PCBIsReady
            // 
            this.inputLB_Robot_HandShake_PCBIsReady.InputLabelText = "PCBIsReady";
            this.inputLB_Robot_HandShake_PCBIsReady.InputLabelTextAlign = System.Drawing.ContentAlignment.MiddleCenter;
            this.inputLB_Robot_HandShake_PCBIsReady.Location = new System.Drawing.Point(7, 117);
            this.inputLB_Robot_HandShake_PCBIsReady.Margin = new System.Windows.Forms.Padding(4);
            this.inputLB_Robot_HandShake_PCBIsReady.Name = "inputLB_Robot_HandShake_PCBIsReady";
            this.inputLB_Robot_HandShake_PCBIsReady.OffColor = System.Drawing.Color.Gray;
            this.inputLB_Robot_HandShake_PCBIsReady.OnColor = System.Drawing.Color.ForestGreen;
            this.inputLB_Robot_HandShake_PCBIsReady.Size = new System.Drawing.Size(226, 46);
            this.inputLB_Robot_HandShake_PCBIsReady.TabIndex = 1;
            // 
            // inputLB_Robot_HandShake_ClampOnPiskPos
            // 
            this.inputLB_Robot_HandShake_ClampOnPiskPos.InputLabelText = "ClampOnPickPos";
            this.inputLB_Robot_HandShake_ClampOnPiskPos.InputLabelTextAlign = System.Drawing.ContentAlignment.MiddleCenter;
            this.inputLB_Robot_HandShake_ClampOnPiskPos.Location = new System.Drawing.Point(7, 32);
            this.inputLB_Robot_HandShake_ClampOnPiskPos.Margin = new System.Windows.Forms.Padding(4);
            this.inputLB_Robot_HandShake_ClampOnPiskPos.Name = "inputLB_Robot_HandShake_ClampOnPiskPos";
            this.inputLB_Robot_HandShake_ClampOnPiskPos.OffColor = System.Drawing.Color.Gray;
            this.inputLB_Robot_HandShake_ClampOnPiskPos.OnColor = System.Drawing.Color.ForestGreen;
            this.inputLB_Robot_HandShake_ClampOnPiskPos.Size = new System.Drawing.Size(226, 46);
            this.inputLB_Robot_HandShake_ClampOnPiskPos.TabIndex = 0;
            // 
            // cylinderCTRL_Robot_PickCable_2In2Out_Cylinder
            // 
            this.cylinderCTRL_Robot_PickCable_2In2Out_Cylinder.CheckBoxInText = "開";
            this.cylinderCTRL_Robot_PickCable_2In2Out_Cylinder.CheckBoxOutText = "夾";
            this.cylinderCTRL_Robot_PickCable_2In2Out_Cylinder.CheckBoxReleaseText = "Release";
            this.cylinderCTRL_Robot_PickCable_2In2Out_Cylinder.CylinderDisplayText = "夾爪";
            this.cylinderCTRL_Robot_PickCable_2In2Out_Cylinder.Location = new System.Drawing.Point(275, 43);
            this.cylinderCTRL_Robot_PickCable_2In2Out_Cylinder.Margin = new System.Windows.Forms.Padding(2);
            this.cylinderCTRL_Robot_PickCable_2In2Out_Cylinder.Name = "cylinderCTRL_Robot_PickCable_2In2Out_Cylinder";
            this.cylinderCTRL_Robot_PickCable_2In2Out_Cylinder.Size = new System.Drawing.Size(173, 96);
            this.cylinderCTRL_Robot_PickCable_2In2Out_Cylinder.TabIndex = 38;
            // 
            // tabPage1
            // 
            this.tabPage1.Controls.Add(this.inputLB_Robot_ISA_Automator);
            this.tabPage1.Location = new System.Drawing.Point(4, 29);
            this.tabPage1.Name = "tabPage1";
            this.tabPage1.Padding = new System.Windows.Forms.Padding(3);
            this.tabPage1.Size = new System.Drawing.Size(1043, 729);
            this.tabPage1.TabIndex = 5;
            this.tabPage1.Text = "tabPage1";
            this.tabPage1.UseVisualStyleBackColor = true;
            // 
            // inputLB_Robot_ISA_Automator
            // 
            this.inputLB_Robot_ISA_Automator.InputLabelTextAlign = System.Drawing.ContentAlignment.MiddleCenter;
            this.inputLB_Robot_ISA_Automator.Location = new System.Drawing.Point(117, 157);
            this.inputLB_Robot_ISA_Automator.Margin = new System.Windows.Forms.Padding(2, 2, 2, 2);
            this.inputLB_Robot_ISA_Automator.Name = "inputLB_Robot_ISA_Automator";
            this.inputLB_Robot_ISA_Automator.OffColor = System.Drawing.Color.Gray;
            this.inputLB_Robot_ISA_Automator.OnColor = System.Drawing.Color.ForestGreen;
            this.inputLB_Robot_ISA_Automator.Size = new System.Drawing.Size(150, 30);
            this.inputLB_Robot_ISA_Automator.TabIndex = 0;
            // 
            // TY_AXM25Form
            // 
            this.AutoScaleDimensions = new System.Drawing.SizeF(6F, 12F);
            this.AutoScaleMode = System.Windows.Forms.AutoScaleMode.Font;
            this.ClientSize = new System.Drawing.Size(1711, 957);
            this.Name = "TY_AXM25Form";
            this.Text = "AXM25_DOE";
            this.Load += new System.EventHandler(this.TY_AXM25Form_Load);
            this.gbResult.ResumeLayout(false);
            this.gbResult.PerformLayout();
            this.mainPage.ResumeLayout(false);
            this.dioPage.ResumeLayout(false);
            this.dioPage.PerformLayout();
            this.tabControl.ResumeLayout(false);
            this.robotPage.ResumeLayout(false);
            this.singleRunPage.ResumeLayout(false);
            this.groupBox4.ResumeLayout(false);
            this.gbSingleRunRobot.ResumeLayout(false);
            this.gbChoice.ResumeLayout(false);
            this.gbChoice.PerformLayout();
            ((System.ComponentModel.ISupportInitialize)(this.numUD_LoopTimes)).EndInit();
            this.dioPage2.ResumeLayout(false);
            this.groupBox5.ResumeLayout(false);
            this.groupBox2.ResumeLayout(false);
            this.groupBox3.ResumeLayout(false);
            this.HandShake.ResumeLayout(false);
            this.tabPage1.ResumeLayout(false);
            this.ResumeLayout(false);
            this.PerformLayout();

        }

        #endregion

        public System.Windows.Forms.TabPage robotPage;
        public System.Windows.Forms.TabPage singleRunPage;
        private System.Windows.Forms.GroupBox gbSingleRunRobot;
        public AutoProcess.ThreadStepRunUI robotThreadStepRunUI;
        private System.Windows.Forms.GroupBox gbChoice;
        private RobotUiLibrary.RobotUiControl robotUiControl_EpsonRobot;
        private System.Windows.Forms.NumericUpDown numUD_LoopTimes;
        private System.Windows.Forms.Label lbLoopTimes;
        public System.Windows.Forms.CheckBox cbRobotStart;
        private System.Windows.Forms.GroupBox groupBox1;
        private AutoProcess.ThreadCommunicationControl robotThreadCommunicationControl;
        private IoControl.InputLabel inputLB_Safety_DoorSensor;
        private IoControl.InputLabel inputLB_Safety_EmergencyStop;
        private MtdComponent.PressureSensorLabel pressureSensorLB_Safety_Total_2In_PressureSensor;
        public System.Windows.Forms.TextBox tbTimes;
        private System.Windows.Forms.Label label1;
        private System.Windows.Forms.TabPage dioPage2;
        private System.Windows.Forms.GroupBox groupBox3;
        private IoControl.InputLabel inputLB_Robot_Shell_Sensor;
        private IoControl.InputLabel inputLB_Robot_CheckCable_Sensor;
        private System.Windows.Forms.GroupBox groupBox4;
        public AutoProcess.ThreadStepRunUI clampThreadStepRunUI;
        private IoControl.InputLabel inputLB_Robot_PCB_Sensor;
        private System.Windows.Forms.GroupBox HandShake;
        private MtdComponent.CylinderControl cylinderCTRL_Robot_PickCable_2In2Out_Cylinder;
        private IoControl.OutputCheckBox outputCB_Robot_HandShake_ReadyToInsert;
        private IoControl.OutputCheckBox outputCB_Robot_HandShake_ReadyToPlace;
        private IoControl.OutputCheckBox outputCB_Robot_HandShake_ReadyToPick;
        private IoControl.InputLabel inputLB_Robot_HandShake_ShellIsReady;
        private IoControl.InputLabel inputLB_Robot_HandShake_PCBIsReady;
        private IoControl.InputLabel inputLB_Robot_HandShake_ClampOnPiskPos;
        private MtdComponent.CylinderControl cylinderCTRL_Clamp_PickCable_2In2Out_Cylinder;
        private MtdComponent.CylinderControl cylinderCTRL_Clamp_ClampX_2In2Out_Cylinder;
        private MtdComponent.CylinderControl cylinderCTRL_Clamp_ClampZ_2In2Out_Cylinder;
        private System.Windows.Forms.GroupBox groupBox5;
        private IoControl.InputLabel inputLB_Clamp_Out_Sensor;
        private IoControl.InputLabel inputLB_Clamp_In_Sensor;
        private IoControl.InputLabel inputLB_Clamp_CheckCable_Sensor;
        private IoControl.InputLabel inputLB_Clamp_OPReady;
        private System.Windows.Forms.GroupBox groupBox2;
        private IoControl.OutputCheckBox outputCB_Clamp_HandShake_ReadyToPlace;
        private IoControl.OutputCheckBox outputCB_Clamp_HandShake_OnPickPos;
        private IoControl.OutputCheckBox outputCB_Clamp_HandShake_WaitCable;
        private IoControl.InputLabel inputLB_Clamp_HandShake_RbReadyToPick;
        private System.Windows.Forms.TabPage tabPage1;
        private IoControl.InputLabel inputLB_Robot_ISA_Automator;
    }
}


```