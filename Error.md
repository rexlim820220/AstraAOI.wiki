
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
            this.robotAPage = new System.Windows.Forms.TabPage();
            this.robotPositionTunerUI1 = new RobotUiLibrary.RobotPositionTunerUI();
            this.robotUiControl_EpsonRobotA = new RobotUiLibrary.RobotUiControl();
            this.imgprocPage = new System.Windows.Forms.TabPage();
            this.tcCCDDisplaySelect = new System.Windows.Forms.TabControl();
            this.label1 = new System.Windows.Forms.Label();
            this.cbImgProcReceipe = new System.Windows.Forms.ComboBox();
            this.tabControl_Vision = new System.Windows.Forms.TabControl();
            this.CameraInRobotAPage = new System.Windows.Forms.TabPage();
            this.imgprocManagerUC_CameraInRobotA = new AXM_AssemMachine.ImgprocUserControl.ImgprocManagerUserControl();
            this.CameraInRobotBPage = new System.Windows.Forms.TabPage();
            this.imgprocManagerUC_CameraInRobotB = new AXM_AssemMachine.ImgprocUserControl.ImgprocManagerUserControl();
            this.CameraToHandPage = new System.Windows.Forms.TabPage();
            this.imgprocManagerUC_CameraToHand = new AXM_AssemMachine.ImgprocUserControl.ImgprocManagerUserControl();
            this.alignPage = new System.Windows.Forms.TabPage();
            this.groupBox1 = new System.Windows.Forms.GroupBox();
            this.cameraInRobotBManager = new AXM_AssemMachine.AlignManagerUserControl();
            this.groupBox7 = new System.Windows.Forms.GroupBox();
            this.tabControl1 = new System.Windows.Forms.TabControl();
            this.tabPage1 = new System.Windows.Forms.TabPage();
            this.cameraToRobotAManager = new AXM_AssemMachine.AlignManagerUserControl();
            this.tabPage2 = new System.Windows.Forms.TabPage();
            this.cameraToRobotBManager = new AXM_AssemMachine.AlignManagerUserControl();
            this.groupBox6 = new System.Windows.Forms.GroupBox();
            this.cameraInRobotAManager = new AXM_AssemMachine.AlignManagerUserControl();
            this.label2 = new System.Windows.Forms.Label();
            this.cbAlignmentReceipe = new System.Windows.Forms.ComboBox();
            this.outputCB_Pause_Button_Output = new IoControl.OutputCheckBox();
            this.outputBTN_Safety_Buzzer = new IoControl.OutputButton();
            this.outputCB_Safety_RedLight = new IoControl.OutputCheckBox();
            this.outputCB_Safety_YellowLight = new IoControl.OutputCheckBox();
            this.outputCB_Safety_GreenLight = new IoControl.OutputCheckBox();
            this.pressureSensorLB_Safety_Total_2In_PressureSensor = new MtdComponent.PressureSensorLabel();
            this.inputLB_Safety_EmergencyStop = new IoControl.InputLabel();
            this.inputLB_Safety_DoorSensor = new IoControl.InputLabel();
            this.testPage = new System.Windows.Forms.TabPage();
            this.groupBox12 = new System.Windows.Forms.GroupBox();
            this.threadSRUI_LowerConveyor = new AutoProcess.ThreadStepRunUI();
            this.gBox_RobotB_XMMThread = new System.Windows.Forms.GroupBox();
            this.robotB_XMMThreadCommunicationControl = new MtdComponent.ThreadCommunicationControl();
            this.threadSRUI_RobotB_XMM = new AutoProcess.ThreadStepRunUI();
            this.gBox_RobotA_XMMThread = new System.Windows.Forms.GroupBox();
            this.robotA_XMMThreadCommunicationControl = new MtdComponent.ThreadCommunicationControl();
            this.threadSRUI_RobotA_XMM = new AutoProcess.ThreadStepRunUI();
            this.gBox_PCBFeederThread = new System.Windows.Forms.GroupBox();
            this.PCBFeederThreadCommunicationControl = new MtdComponent.ThreadCommunicationControl();
            this.threadSRUI_PCBFeeder = new AutoProcess.ThreadStepRunUI();
            this.gBox_Conveyor_StopperThread = new System.Windows.Forms.GroupBox();
            this.conveyor_StopperThreadCommunicationControl = new MtdComponent.ThreadCommunicationControl();
            this.threadSRUI_Conveyor_Stopper = new AutoProcess.ThreadStepRunUI();
            this.gBox_ConveyorThread = new System.Windows.Forms.GroupBox();
            this.threadSRUI_Conveyor = new AutoProcess.ThreadStepRunUI();
            this.messagePage = new System.Windows.Forms.TabPage();
            this.groupBox9 = new System.Windows.Forms.GroupBox();
            this.Keyence_SR_SDK_BarcodeReader_Coldplate = new Keyence_SR_SDK.Keyence_SR_SDK_Control();
            this.groupBox8 = new System.Windows.Forms.GroupBox();
            this.Keyence_SR_SDK_BarcodeReader_PCB = new Keyence_SR_SDK.Keyence_SR_SDK_Control();
            this.groupBox4 = new System.Windows.Forms.GroupBox();
            this.Keyence_SR_SDK_BarcodeReader_Cable = new Keyence_SR_SDK.Keyence_SR_SDK_Control();
            this.groupBox3 = new System.Windows.Forms.GroupBox();
            this.chbIsAgvTransMode = new System.Windows.Forms.CheckBox();
            this.chbIsUploadSFIS = new System.Windows.Forms.CheckBox();
            this.chbIsOmniverseEnabled = new System.Windows.Forms.CheckBox();
            this.SFISMsg_groupBox = new System.Windows.Forms.GroupBox();
            this.tbSFISmsg = new System.Windows.Forms.TextBox();
            this.ProductType_groupBox = new System.Windows.Forms.GroupBox();
            this.panelCurrent = new MtdLibrary.DisplayControl.Base.MtdViewPanel();
            this.txtCurrentWorkType = new MtdLibrary.DisplayControl.Base.MtdViewTextBox();
            this.lbCurrentWorkType = new MtdLibrary.DisplayControl.Base.MtdViewLabel();
            this.panelColorBlock3 = new MtdLibrary.DisplayControl.Base.MtdViewPanel();
            this.txtSfisChoose = new MtdLibrary.DisplayControl.Base.MtdViewTextBox();
            this.lbSfisChoose = new MtdLibrary.DisplayControl.Base.MtdViewLabel();
            this.panelColorBlock2 = new MtdLibrary.DisplayControl.Base.MtdViewPanel();
            this.txtOmniverseChoose = new MtdLibrary.DisplayControl.Base.MtdViewTextBox();
            this.lbOmniverseChoose = new MtdLibrary.DisplayControl.Base.MtdViewLabel();
            this.panelColorBlock1 = new MtdLibrary.DisplayControl.Base.MtdViewPanel();
            this.txtManualChoose = new MtdLibrary.DisplayControl.Base.MtdViewTextBox();
            this.lbManualChoose = new MtdLibrary.DisplayControl.Base.MtdViewLabel();
            this.test2Page = new System.Windows.Forms.TabPage();
            this.gBox_CableFeederThread = new System.Windows.Forms.GroupBox();
            this.cableFeederThreadCommunicationControl = new MtdComponent.ThreadCommunicationControl();
            this.threadSRUI_CableFeeder = new AutoProcess.ThreadStepRunUI();
            this.gBox_CableFeederReplenishThread = new System.Windows.Forms.GroupBox();
            this.cableFeeder_ReplenishThreadCommunicationControl = new MtdComponent.ThreadCommunicationControl();
            this.threadSRUI_CableFeeder_Replenish = new AutoProcess.ThreadStepRunUI();
            this.gBox_RobotB_ACMThread = new System.Windows.Forms.GroupBox();
            this.robotB_ACMThreadCommunicationControl = new MtdComponent.ThreadCommunicationControl();
            this.threadSRUI_RobotB_ACM = new AutoProcess.ThreadStepRunUI();
            this.gBox_RobotA_ACMThread = new System.Windows.Forms.GroupBox();
            this.robotA_ACMThreadCommunicationControl = new MtdComponent.ThreadCommunicationControl();
            this.threadSRUI_RobotA_ACM = new AutoProcess.ThreadStepRunUI();
            this.button4 = new System.Windows.Forms.Button();
            this.gripperPage = new System.Windows.Forms.TabPage();
            this.elecCylinderUI_ElecCylinder = new MtdElectricCylinder.ElecCylinderUI();
            this.gripperUI_GripperB = new MtdElectricGripper.GripperUI();
            this.gripperUI_GripperA = new MtdElectricGripper.GripperUI();
            this.button10 = new System.Windows.Forms.Button();
            this.button5 = new System.Windows.Forms.Button();
            this.outputCB_Reset_Button_Output = new IoControl.OutputCheckBox();
            this.outputCB_Stop_Button_Output = new IoControl.OutputCheckBox();
            this.outputCB_Start_Button_Output = new IoControl.OutputCheckBox();
            this.inputLB_Start_Button_Input = new IoControl.InputLabel();
            this.inputLB_Stop_Button_Input = new IoControl.InputLabel();
            this.inputLB_Reset_Button_Input = new IoControl.InputLabel();
            this.inputLB_Pause_Button_Input = new IoControl.InputLabel();
            this.UpperCV_groupBox = new System.Windows.Forms.GroupBox();
            this.inputLB_Upper_ColdplateCheck2_Sensor = new IoControl.InputLabel();
            this.inputLB_Upper_Vehicle_L_Sensor = new IoControl.InputLabel();
            this.inputLB_Upper_BufferStoper_Sensor = new IoControl.InputLabel();
            this.inputLB_Upper_ColdplateCheck1_Sensor = new IoControl.InputLabel();
            this.cylinderCTRL_UpperWorkspace_Up_2In2Out_Cylinder = new MtdComponent.CylinderControl();
            this.cylinderCTRL_UpperWorkspace_Stop_2In2Out_Cylinder = new MtdComponent.CylinderControl();
            this.cylinderCTRL_UpperBuffer_Stop_2In2Out_Cylinder = new MtdComponent.CylinderControl();
            this.outputCB_Upper_Conveyor_FWD = new IoControl.OutputCheckBox();
            this.inputLB_Upper_Out_Sensor = new IoControl.InputLabel();
            this.inputLB_Upper_Work_Sensor = new IoControl.InputLabel();
            this.inputLB_Upper_Buffer_Sensor = new IoControl.InputLabel();
            this.inputLB_Upper_Vehicle_R_Sensor = new IoControl.InputLabel();
            this.inputLB_Upper_In_Sensor = new IoControl.InputLabel();
            this.LowerCV_groupBox = new System.Windows.Forms.GroupBox();
            this.outputCB_Lower_Conveyor_FWD = new IoControl.OutputCheckBox();
            this.inputLB_Lower_Out_Sensor = new IoControl.InputLabel();
            this.inputLB_Lower_In_Sensor = new IoControl.InputLabel();
            this.PCBFeeder_groupBox = new System.Windows.Forms.GroupBox();
            this.outputCB_PCBFeeder_HandShake_Ready_Out = new IoControl.OutputCheckBox();
            this.outputCB_PCBFeeder_HandShake_Chang_Out = new IoControl.OutputCheckBox();
            this.outputCB_PCBFeeder_HandShake_Space_Out = new IoControl.OutputCheckBox();
            this.inputLB_PCBFeeder_HandShake_Ready_In = new IoControl.InputLabel();
            this.inputLB_PCBFeeder_HandShake_Space_In = new IoControl.InputLabel();
            this.inputLB_PCBFeeder_HandShake_WaitChang_In = new IoControl.InputLabel();
            this.CableFeeder_groupBox = new System.Windows.Forms.GroupBox();
            this.label4 = new System.Windows.Forms.Label();
            this.btn_ZAxisMove = new System.Windows.Forms.Button();
            this.cb_MagazineLevel = new System.Windows.Forms.ComboBox();
            this.cylinderCTRL_CableFeeder_Lock_2In2Out_Cylinder = new MtdComponent.CylinderControl();
            this.cylinderCTRL_CableFeeder_Clamp_2In2Out_Cylinder = new MtdComponent.CylinderControl();
            this.cylinderCTRL_CableFeeder_Push_2In2Out_Cylinder = new MtdComponent.CylinderControl();
            this.cylinderCTRL_CableFeeder_Move_2In2Out_Cylinder = new MtdComponent.CylinderControl();
            this.inputLB_CableFeeder_Magazine_Right = new IoControl.InputLabel();
            this.inputLB_CableFeeder_Magazine_Left = new IoControl.InputLabel();
            this.inputLB_CableFeeder_TrayIn_Sensor = new IoControl.InputLabel();
            this.inputLB_CableFeeder_Tray_Sensor = new IoControl.InputLabel();
            this.RobotA_groupBox = new System.Windows.Forms.GroupBox();
            this.cylinderCTRL_RobotA_Gripper_2In2Out_Cylinder = new MtdComponent.CylinderControl();
            this.inputLB_RobotA_Hight_Sensor = new IoControl.InputLabel();
            this.RobotB_groupBox = new System.Windows.Forms.GroupBox();
            this.nozzleCTRL_RobotB_2In2Out_Nozzle = new MtdComponent.NozzleControl();
            this.cylinderCTRL_RobotB_PushCable_2In2Out_Cylinder = new MtdComponent.CylinderControl();
            this.motorPage = new System.Windows.Forms.TabPage();
            this.motorUI_CableFeederZMotor = new MtdMotorControl.MotorUI();
            this.robotBPage = new System.Windows.Forms.TabPage();
            this.robotPositionTunerUI2 = new RobotUiLibrary.RobotPositionTunerUI();
            this.robotUiControl_EpsonRobotB = new RobotUiLibrary.RobotUiControl();
            this.outputCB_Light_Output = new IoControl.OutputCheckBox();
            this.btn_gripperOpen = new System.Windows.Forms.Button();
            this.btn_gripperPick = new System.Windows.Forms.Button();
            this.tabControl.SuspendLayout();
            this.dioPage.SuspendLayout();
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
            this.testPage.SuspendLayout();
            this.groupBox12.SuspendLayout();
            this.gBox_RobotB_XMMThread.SuspendLayout();
            this.gBox_RobotA_XMMThread.SuspendLayout();
            this.gBox_PCBFeederThread.SuspendLayout();
            this.gBox_Conveyor_StopperThread.SuspendLayout();
            this.gBox_ConveyorThread.SuspendLayout();
            this.messagePage.SuspendLayout();
            this.groupBox9.SuspendLayout();
            this.groupBox8.SuspendLayout();
            this.groupBox4.SuspendLayout();
            this.groupBox3.SuspendLayout();
            this.SFISMsg_groupBox.SuspendLayout();
            this.ProductType_groupBox.SuspendLayout();
            this.panelCurrent.SuspendLayout();
            this.panelColorBlock3.SuspendLayout();
            this.panelColorBlock2.SuspendLayout();
            this.panelColorBlock1.SuspendLayout();
            this.test2Page.SuspendLayout();
            this.gBox_CableFeederThread.SuspendLayout();
            this.gBox_CableFeederReplenishThread.SuspendLayout();
            this.gBox_RobotB_ACMThread.SuspendLayout();
            this.gBox_RobotA_ACMThread.SuspendLayout();
            this.gripperPage.SuspendLayout();
            this.UpperCV_groupBox.SuspendLayout();
            this.LowerCV_groupBox.SuspendLayout();
            this.PCBFeeder_groupBox.SuspendLayout();
            this.CableFeeder_groupBox.SuspendLayout();
            this.RobotA_groupBox.SuspendLayout();
            this.RobotB_groupBox.SuspendLayout();
            this.motorPage.SuspendLayout();
            this.robotBPage.SuspendLayout();
            this.SuspendLayout();
            // 
            // tabControl
            // 
            this.tabControl.Controls.Add(this.robotAPage);
            this.tabControl.Controls.Add(this.robotBPage);
            this.tabControl.Controls.Add(this.imgprocPage);
            this.tabControl.Controls.Add(this.alignPage);
            this.tabControl.Controls.Add(this.messagePage);
            this.tabControl.Controls.Add(this.testPage);
            this.tabControl.Controls.Add(this.test2Page);
            this.tabControl.Controls.Add(this.gripperPage);
            this.tabControl.Controls.Add(this.motorPage);
            this.tabControl.Size = new System.Drawing.Size(1028, 717);
            this.tabControl.Controls.SetChildIndex(this.motorPage, 0);
            this.tabControl.Controls.SetChildIndex(this.gripperPage, 0);
            this.tabControl.Controls.SetChildIndex(this.test2Page, 0);
            this.tabControl.Controls.SetChildIndex(this.testPage, 0);
            this.tabControl.Controls.SetChildIndex(this.messagePage, 0);
            this.tabControl.Controls.SetChildIndex(this.alignPage, 0);
            this.tabControl.Controls.SetChildIndex(this.imgprocPage, 0);
            this.tabControl.Controls.SetChildIndex(this.robotBPage, 0);
            this.tabControl.Controls.SetChildIndex(this.robotAPage, 0);
            this.tabControl.Controls.SetChildIndex(this.dioPage, 0);
            // 
            // dioPage
            // 
            this.dioPage.Controls.Add(this.btn_gripperPick);
            this.dioPage.Controls.Add(this.btn_gripperOpen);
            this.dioPage.Controls.Add(this.outputCB_Light_Output);
            this.dioPage.Controls.Add(this.RobotB_groupBox);
            this.dioPage.Controls.Add(this.RobotA_groupBox);
            this.dioPage.Controls.Add(this.CableFeeder_groupBox);
            this.dioPage.Controls.Add(this.PCBFeeder_groupBox);
            this.dioPage.Controls.Add(this.LowerCV_groupBox);
            this.dioPage.Controls.Add(this.UpperCV_groupBox);
            this.dioPage.Controls.Add(this.button5);
            this.dioPage.Controls.Add(this.button10);
            this.dioPage.Controls.Add(this.inputLB_Reset_Button_Input);
            this.dioPage.Controls.Add(this.outputCB_Pause_Button_Output);
            this.dioPage.Controls.Add(this.outputCB_Reset_Button_Output);
            this.dioPage.Controls.Add(this.outputCB_Stop_Button_Output);
            this.dioPage.Controls.Add(this.outputCB_Start_Button_Output);
            this.dioPage.Controls.Add(this.inputLB_Pause_Button_Input);
            this.dioPage.Controls.Add(this.inputLB_Stop_Button_Input);
            this.dioPage.Controls.Add(this.inputLB_Start_Button_Input);
            this.dioPage.Controls.Add(this.outputBTN_Safety_Buzzer);
            this.dioPage.Controls.Add(this.outputCB_Safety_RedLight);
            this.dioPage.Controls.Add(this.outputCB_Safety_YellowLight);
            this.dioPage.Controls.Add(this.outputCB_Safety_GreenLight);
            this.dioPage.Controls.Add(this.pressureSensorLB_Safety_Total_2In_PressureSensor);
            this.dioPage.Controls.Add(this.inputLB_Safety_EmergencyStop);
            this.dioPage.Controls.Add(this.inputLB_Safety_DoorSensor);
            this.dioPage.Size = new System.Drawing.Size(1020, 688);
            this.dioPage.Text = "DIO Component";
            // 
            // robotAPage
            // 
            this.robotAPage.Controls.Add(this.robotPositionTunerUI1);
            this.robotAPage.Controls.Add(this.robotUiControl_EpsonRobotA);
            this.robotAPage.Location = new System.Drawing.Point(4, 25);
            this.robotAPage.Name = "robotAPage";
            this.robotAPage.Size = new System.Drawing.Size(776, 638);
            this.robotAPage.TabIndex = 2;
            this.robotAPage.Text = "RobotA";
            this.robotAPage.UseVisualStyleBackColor = true;
            // 
            // robotPositionTunerUI1
            // 
            this.robotPositionTunerUI1.Font = new System.Drawing.Font("微軟正黑體", 12F, System.Drawing.FontStyle.Regular, System.Drawing.GraphicsUnit.Point, ((byte)(136)));
            this.robotPositionTunerUI1.Location = new System.Drawing.Point(8, 484);
            this.robotPositionTunerUI1.Margin = new System.Windows.Forms.Padding(4);
            this.robotPositionTunerUI1.Name = "robotPositionTunerUI1";
            this.robotPositionTunerUI1.Size = new System.Drawing.Size(510, 175);
            this.robotPositionTunerUI1.TabIndex = 1;
            // 
            // robotUiControl_EpsonRobotA
            // 
            this.robotUiControl_EpsonRobotA.AutoSizeMode = System.Windows.Forms.AutoSizeMode.GrowAndShrink;
            this.robotUiControl_EpsonRobotA.ForeColor = System.Drawing.Color.Transparent;
            this.robotUiControl_EpsonRobotA.Location = new System.Drawing.Point(3, 3);
            this.robotUiControl_EpsonRobotA.Name = "robotUiControl_EpsonRobotA";
            this.robotUiControl_EpsonRobotA.Size = new System.Drawing.Size(700, 493);
            this.robotUiControl_EpsonRobotA.TabIndex = 0;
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
            this.imgprocPage.TabIndex = 3;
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
            this.label1.Font = new System.Drawing.Font("微軟正黑體", 12F, System.Drawing.FontStyle.Regular, System.Drawing.GraphicsUnit.Point, ((byte)(136)));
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
            this.tabControl_Vision.Font = new System.Drawing.Font("新細明體", 9F, System.Drawing.FontStyle.Regular, System.Drawing.GraphicsUnit.Point, ((byte)(136)));
            this.tabControl_Vision.Location = new System.Drawing.Point(508, 30);
            this.tabControl_Vision.Multiline = true;
            this.tabControl_Vision.Name = "tabControl_Vision";
            this.tabControl_Vision.SelectedIndex = 0;
            this.tabControl_Vision.Size = new System.Drawing.Size(438, 630);
            this.tabControl_Vision.TabIndex = 0;
            // 
            // CameraInRobotAPage
            // 
            this.CameraInRobotAPage.Controls.Add(this.imgprocManagerUC_CameraInRobotA);
            this.CameraInRobotAPage.Location = new System.Drawing.Point(22, 4);
            this.CameraInRobotAPage.Name = "CameraInRobotAPage";
            this.CameraInRobotAPage.Padding = new System.Windows.Forms.Padding(3);
            this.CameraInRobotAPage.Size = new System.Drawing.Size(412, 622);
            this.CameraInRobotAPage.TabIndex = 0;
            this.CameraInRobotAPage.Text = "CameraInRobotA";
            this.CameraInRobotAPage.UseVisualStyleBackColor = true;
            // 
            // imgprocManagerUC_CameraInRobotA
            // 
            this.imgprocManagerUC_CameraInRobotA.Location = new System.Drawing.Point(6, 1);
            this.imgprocManagerUC_CameraInRobotA.Name = "imgprocManagerUC_CameraInRobotA";
            this.imgprocManagerUC_CameraInRobotA.Size = new System.Drawing.Size(400, 620);
            this.imgprocManagerUC_CameraInRobotA.TabIndex = 0;
            // 
            // CameraInRobotBPage
            // 
            this.CameraInRobotBPage.Controls.Add(this.imgprocManagerUC_CameraInRobotB);
            this.CameraInRobotBPage.Location = new System.Drawing.Point(22, 4);
            this.CameraInRobotBPage.Name = "CameraInRobotBPage";
            this.CameraInRobotBPage.Padding = new System.Windows.Forms.Padding(3);
            this.CameraInRobotBPage.Size = new System.Drawing.Size(412, 622);
            this.CameraInRobotBPage.TabIndex = 1;
            this.CameraInRobotBPage.Text = "CameraInRobotB";
            this.CameraInRobotBPage.UseVisualStyleBackColor = true;
            // 
            // imgprocManagerUC_CameraInRobotB
            // 
            this.imgprocManagerUC_CameraInRobotB.Location = new System.Drawing.Point(6, 1);
            this.imgprocManagerUC_CameraInRobotB.Name = "imgprocManagerUC_CameraInRobotB";
            this.imgprocManagerUC_CameraInRobotB.Size = new System.Drawing.Size(400, 620);
            this.imgprocManagerUC_CameraInRobotB.TabIndex = 1;
            // 
            // CameraToHandPage
            // 
            this.CameraToHandPage.Controls.Add(this.imgprocManagerUC_CameraToHand);
            this.CameraToHandPage.Location = new System.Drawing.Point(22, 4);
            this.CameraToHandPage.Name = "CameraToHandPage";
            this.CameraToHandPage.Size = new System.Drawing.Size(412, 622);
            this.CameraToHandPage.TabIndex = 2;
            this.CameraToHandPage.Text = "CameraToHand";
            this.CameraToHandPage.UseVisualStyleBackColor = true;
            // 
            // imgprocManagerUC_CameraToHand
            // 
            this.imgprocManagerUC_CameraToHand.Location = new System.Drawing.Point(6, 1);
            this.imgprocManagerUC_CameraToHand.Name = "imgprocManagerUC_CameraToHand";
            this.imgprocManagerUC_CameraToHand.Size = new System.Drawing.Size(400, 620);
            this.imgprocManagerUC_CameraToHand.TabIndex = 2;
            // 
            // alignPage
            // 
            this.alignPage.Controls.Add(this.groupBox1);
            this.alignPage.Controls.Add(this.groupBox7);
            this.alignPage.Controls.Add(this.groupBox6);
            this.alignPage.Controls.Add(this.label2);
            this.alignPage.Controls.Add(this.cbAlignmentReceipe);
            this.alignPage.Location = new System.Drawing.Point(4, 25);
            this.alignPage.Name = "alignPage";
            this.alignPage.Size = new System.Drawing.Size(776, 638);
            this.alignPage.TabIndex = 4;
            this.alignPage.Text = "Alignment";
            this.alignPage.UseVisualStyleBackColor = true;
            // 
            // groupBox1
            // 
            this.groupBox1.Controls.Add(this.cameraInRobotBManager);
            this.groupBox1.Font = new System.Drawing.Font("微軟正黑體", 12F, System.Drawing.FontStyle.Bold, System.Drawing.GraphicsUnit.Point, ((byte)(136)));
            this.groupBox1.ForeColor = System.Drawing.SystemColors.Highlight;
            this.groupBox1.Location = new System.Drawing.Point(312, 61);
            this.groupBox1.Name = "groupBox1";
            this.groupBox1.Size = new System.Drawing.Size(298, 587);
            this.groupBox1.TabIndex = 14;
            this.groupBox1.TabStop = false;
            this.groupBox1.Text = "Camera In RobotB";
            // 
            // cameraInRobotBManager
            // 
            this.cameraInRobotBManager.Font = new System.Drawing.Font("微軟正黑體", 12F, System.Drawing.FontStyle.Bold, System.Drawing.GraphicsUnit.Point, ((byte)(136)));
            this.cameraInRobotBManager.Location = new System.Drawing.Point(0, 19);
            this.cameraInRobotBManager.Margin = new System.Windows.Forms.Padding(5);
            this.cameraInRobotBManager.Name = "cameraInRobotBManager";
            this.cameraInRobotBManager.Size = new System.Drawing.Size(297, 497);
            this.cameraInRobotBManager.TabIndex = 0;
            // 
            // groupBox7
            // 
            this.groupBox7.Controls.Add(this.tabControl1);
            this.groupBox7.Font = new System.Drawing.Font("微軟正黑體", 12F, System.Drawing.FontStyle.Bold, System.Drawing.GraphicsUnit.Point, ((byte)(136)));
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
            this.tabPage1.Controls.Add(this.cameraToRobotAManager);
            this.tabPage1.Location = new System.Drawing.Point(4, 30);
            this.tabPage1.Name = "tabPage1";
            this.tabPage1.Padding = new System.Windows.Forms.Padding(3);
            this.tabPage1.Size = new System.Drawing.Size(290, 528);
            this.tabPage1.TabIndex = 0;
            this.tabPage1.Text = "ToRobotA";
            this.tabPage1.UseVisualStyleBackColor = true;
            // 
            // cameraToRobotAManager
            // 
            this.cameraToRobotAManager.Font = new System.Drawing.Font("微軟正黑體", 12F, System.Drawing.FontStyle.Bold, System.Drawing.GraphicsUnit.Point, ((byte)(136)));
            this.cameraToRobotAManager.Location = new System.Drawing.Point(0, 0);
            this.cameraToRobotAManager.Margin = new System.Windows.Forms.Padding(5);
            this.cameraToRobotAManager.Name = "cameraToRobotAManager";
            this.cameraToRobotAManager.Size = new System.Drawing.Size(290, 435);
            this.cameraToRobotAManager.TabIndex = 1;
            // 
            // tabPage2
            // 
            this.tabPage2.Controls.Add(this.cameraToRobotBManager);
            this.tabPage2.Location = new System.Drawing.Point(4, 30);
            this.tabPage2.Name = "tabPage2";
            this.tabPage2.Padding = new System.Windows.Forms.Padding(3);
            this.tabPage2.Size = new System.Drawing.Size(290, 528);
            this.tabPage2.TabIndex = 1;
            this.tabPage2.Text = "ToRobotB";
            this.tabPage2.UseVisualStyleBackColor = true;
            // 
            // cameraToRobotBManager
            // 
            this.cameraToRobotBManager.Font = new System.Drawing.Font("微軟正黑體", 12F, System.Drawing.FontStyle.Bold, System.Drawing.GraphicsUnit.Point, ((byte)(136)));
            this.cameraToRobotBManager.Location = new System.Drawing.Point(0, 0);
            this.cameraToRobotBManager.Margin = new System.Windows.Forms.Padding(5);
            this.cameraToRobotBManager.Name = "cameraToRobotBManager";
            this.cameraToRobotBManager.Size = new System.Drawing.Size(290, 435);
            this.cameraToRobotBManager.TabIndex = 2;
            // 
            // groupBox6
            // 
            this.groupBox6.Controls.Add(this.cameraInRobotAManager);
            this.groupBox6.Font = new System.Drawing.Font("微軟正黑體", 12F, System.Drawing.FontStyle.Bold, System.Drawing.GraphicsUnit.Point, ((byte)(136)));
            this.groupBox6.ForeColor = System.Drawing.SystemColors.Highlight;
            this.groupBox6.Location = new System.Drawing.Point(8, 61);
            this.groupBox6.Name = "groupBox6";
            this.groupBox6.Size = new System.Drawing.Size(298, 587);
            this.groupBox6.TabIndex = 13;
            this.groupBox6.TabStop = false;
            this.groupBox6.Text = "Camera In RobotA";
            // 
            // cameraInRobotAManager
            // 
            this.cameraInRobotAManager.Font = new System.Drawing.Font("微軟正黑體", 12F, System.Drawing.FontStyle.Bold, System.Drawing.GraphicsUnit.Point, ((byte)(136)));
            this.cameraInRobotAManager.Location = new System.Drawing.Point(0, 19);
            this.cameraInRobotAManager.Margin = new System.Windows.Forms.Padding(5);
            this.cameraInRobotAManager.Name = "cameraInRobotAManager";
            this.cameraInRobotAManager.Size = new System.Drawing.Size(297, 497);
            this.cameraInRobotAManager.TabIndex = 0;
            // 
            // label2
            // 
            this.label2.AutoSize = true;
            this.label2.Font = new System.Drawing.Font("微軟正黑體", 12F, System.Drawing.FontStyle.Bold, System.Drawing.GraphicsUnit.Point, ((byte)(136)));
            this.label2.Location = new System.Drawing.Point(8, 19);
            this.label2.Name = "label2";
            this.label2.Size = new System.Drawing.Size(74, 21);
            this.label2.TabIndex = 10;
            this.label2.Text = "Receipe:";
            // 
            // cbAlignmentReceipe
            // 
            this.cbAlignmentReceipe.FormattingEnabled = true;
            this.cbAlignmentReceipe.Location = new System.Drawing.Point(86, 15);
            this.cbAlignmentReceipe.Name = "cbAlignmentReceipe";
            this.cbAlignmentReceipe.Size = new System.Drawing.Size(337, 24);
            this.cbAlignmentReceipe.TabIndex = 9;
            this.cbAlignmentReceipe.SelectedIndexChanged += new System.EventHandler(this.cbAlignmentReceipe_SelectedIndexChanged);
            // 
            // outputCB_Pause_Button_Output
            // 
            this.outputCB_Pause_Button_Output.Location = new System.Drawing.Point(172, 242);
            this.outputCB_Pause_Button_Output.Margin = new System.Windows.Forms.Padding(2);
            this.outputCB_Pause_Button_Output.Name = "outputCB_Pause_Button_Output";
            this.outputCB_Pause_Button_Output.OutputCheckBoxOffText = "OFF";
            this.outputCB_Pause_Button_Output.OutputCheckBoxOnText = "ON";
            this.outputCB_Pause_Button_Output.OutputCheckBoxText = "Pause按鈕燈";
            this.outputCB_Pause_Button_Output.OutputCheckBoxTextAlign = System.Drawing.ContentAlignment.MiddleCenter;
            this.outputCB_Pause_Button_Output.Size = new System.Drawing.Size(150, 30);
            this.outputCB_Pause_Button_Output.TabIndex = 115;
            // 
            // outputBTN_Safety_Buzzer
            // 
            this.outputBTN_Safety_Buzzer.Location = new System.Drawing.Point(172, 107);
            this.outputBTN_Safety_Buzzer.Margin = new System.Windows.Forms.Padding(2, 2, 2, 2);
            this.outputBTN_Safety_Buzzer.Name = "outputBTN_Safety_Buzzer";
            this.outputBTN_Safety_Buzzer.OutputButtonText = "蜂鳴器";
            this.outputBTN_Safety_Buzzer.PulseTime = 500;
            this.outputBTN_Safety_Buzzer.Size = new System.Drawing.Size(150, 30);
            this.outputBTN_Safety_Buzzer.TabIndex = 101;
            // 
            // outputCB_Safety_RedLight
            // 
            this.outputCB_Safety_RedLight.Location = new System.Drawing.Point(172, 73);
            this.outputCB_Safety_RedLight.Margin = new System.Windows.Forms.Padding(2);
            this.outputCB_Safety_RedLight.Name = "outputCB_Safety_RedLight";
            this.outputCB_Safety_RedLight.OutputCheckBoxOffText = "OFF";
            this.outputCB_Safety_RedLight.OutputCheckBoxOnText = "ON";
            this.outputCB_Safety_RedLight.OutputCheckBoxText = "三色燈_紅";
            this.outputCB_Safety_RedLight.OutputCheckBoxTextAlign = System.Drawing.ContentAlignment.MiddleCenter;
            this.outputCB_Safety_RedLight.Size = new System.Drawing.Size(150, 30);
            this.outputCB_Safety_RedLight.TabIndex = 100;
            // 
            // outputCB_Safety_YellowLight
            // 
            this.outputCB_Safety_YellowLight.Location = new System.Drawing.Point(172, 39);
            this.outputCB_Safety_YellowLight.Margin = new System.Windows.Forms.Padding(2);
            this.outputCB_Safety_YellowLight.Name = "outputCB_Safety_YellowLight";
            this.outputCB_Safety_YellowLight.OutputCheckBoxOffText = "OFF";
            this.outputCB_Safety_YellowLight.OutputCheckBoxOnText = "ON";
            this.outputCB_Safety_YellowLight.OutputCheckBoxText = "三色燈_黃";
            this.outputCB_Safety_YellowLight.OutputCheckBoxTextAlign = System.Drawing.ContentAlignment.MiddleCenter;
            this.outputCB_Safety_YellowLight.Size = new System.Drawing.Size(150, 30);
            this.outputCB_Safety_YellowLight.TabIndex = 99;
            // 
            // outputCB_Safety_GreenLight
            // 
            this.outputCB_Safety_GreenLight.Location = new System.Drawing.Point(172, 5);
            this.outputCB_Safety_GreenLight.Margin = new System.Windows.Forms.Padding(2);
            this.outputCB_Safety_GreenLight.Name = "outputCB_Safety_GreenLight";
            this.outputCB_Safety_GreenLight.OutputCheckBoxOffText = "OFF";
            this.outputCB_Safety_GreenLight.OutputCheckBoxOnText = "ON";
            this.outputCB_Safety_GreenLight.OutputCheckBoxText = "三色燈_綠";
            this.outputCB_Safety_GreenLight.OutputCheckBoxTextAlign = System.Drawing.ContentAlignment.MiddleCenter;
            this.outputCB_Safety_GreenLight.Size = new System.Drawing.Size(150, 30);
            this.outputCB_Safety_GreenLight.TabIndex = 98;
            // 
            // pressureSensorLB_Safety_Total_2In_PressureSensor
            // 
            this.pressureSensorLB_Safety_Total_2In_PressureSensor.LabelText = "Pressure Sensor";
            this.pressureSensorLB_Safety_Total_2In_PressureSensor.Location = new System.Drawing.Point(8, 73);
            this.pressureSensorLB_Safety_Total_2In_PressureSensor.Margin = new System.Windows.Forms.Padding(2, 2, 2, 2);
            this.pressureSensorLB_Safety_Total_2In_PressureSensor.Name = "pressureSensorLB_Safety_Total_2In_PressureSensor";
            this.pressureSensorLB_Safety_Total_2In_PressureSensor.NothingColor = System.Drawing.Color.Gray;
            this.pressureSensorLB_Safety_Total_2In_PressureSensor.Size = new System.Drawing.Size(150, 30);
            this.pressureSensorLB_Safety_Total_2In_PressureSensor.TabIndex = 85;
            // 
            // inputLB_Safety_EmergencyStop
            // 
            this.inputLB_Safety_EmergencyStop.InputLabelText = "EmergencyStop";
            this.inputLB_Safety_EmergencyStop.InputLabelTextAlign = System.Drawing.ContentAlignment.MiddleCenter;
            this.inputLB_Safety_EmergencyStop.Location = new System.Drawing.Point(8, 5);
            this.inputLB_Safety_EmergencyStop.Margin = new System.Windows.Forms.Padding(2, 2, 2, 2);
            this.inputLB_Safety_EmergencyStop.Name = "inputLB_Safety_EmergencyStop";
            this.inputLB_Safety_EmergencyStop.OffColor = System.Drawing.Color.Red;
            this.inputLB_Safety_EmergencyStop.OnColor = System.Drawing.Color.ForestGreen;
            this.inputLB_Safety_EmergencyStop.Size = new System.Drawing.Size(150, 30);
            this.inputLB_Safety_EmergencyStop.TabIndex = 84;
            // 
            // inputLB_Safety_DoorSensor
            // 
            this.inputLB_Safety_DoorSensor.InputLabelText = "Door Sensor";
            this.inputLB_Safety_DoorSensor.InputLabelTextAlign = System.Drawing.ContentAlignment.MiddleCenter;
            this.inputLB_Safety_DoorSensor.Location = new System.Drawing.Point(8, 39);
            this.inputLB_Safety_DoorSensor.Margin = new System.Windows.Forms.Padding(2, 2, 2, 2);
            this.inputLB_Safety_DoorSensor.Name = "inputLB_Safety_DoorSensor";
            this.inputLB_Safety_DoorSensor.OffColor = System.Drawing.Color.Red;
            this.inputLB_Safety_DoorSensor.OnColor = System.Drawing.Color.ForestGreen;
            this.inputLB_Safety_DoorSensor.Size = new System.Drawing.Size(150, 30);
            this.inputLB_Safety_DoorSensor.TabIndex = 83;
            // 
            // testPage
            // 
            this.testPage.Controls.Add(this.groupBox12);
            this.testPage.Controls.Add(this.gBox_RobotB_XMMThread);
            this.testPage.Controls.Add(this.gBox_RobotA_XMMThread);
            this.testPage.Controls.Add(this.gBox_PCBFeederThread);
            this.testPage.Controls.Add(this.gBox_Conveyor_StopperThread);
            this.testPage.Controls.Add(this.gBox_ConveyorThread);
            this.testPage.Location = new System.Drawing.Point(4, 25);
            this.testPage.Name = "testPage";
            this.testPage.Size = new System.Drawing.Size(776, 638);
            this.testPage.TabIndex = 5;
            this.testPage.Text = "Test";
            this.testPage.UseVisualStyleBackColor = true;
            // 
            // groupBox12
            // 
            this.groupBox12.Controls.Add(this.threadSRUI_LowerConveyor);
            this.groupBox12.Font = new System.Drawing.Font("微軟正黑體", 14.25F, System.Drawing.FontStyle.Bold, System.Drawing.GraphicsUnit.Point, ((byte)(136)));
            this.groupBox12.ForeColor = System.Drawing.SystemColors.HotTrack;
            this.groupBox12.Location = new System.Drawing.Point(455, 230);
            this.groupBox12.Name = "groupBox12";
            this.groupBox12.Size = new System.Drawing.Size(425, 215);
            this.groupBox12.TabIndex = 8;
            this.groupBox12.TabStop = false;
            this.groupBox12.Text = "下層-CV流程";
            // 
            // threadSRUI_LowerConveyor
            // 
            this.threadSRUI_LowerConveyor.Font = new System.Drawing.Font("微軟正黑體", 12F, System.Drawing.FontStyle.Regular, System.Drawing.GraphicsUnit.Point, ((byte)(136)));
            this.threadSRUI_LowerConveyor.Location = new System.Drawing.Point(5, 30);
            this.threadSRUI_LowerConveyor.Name = "threadSRUI_LowerConveyor";
            this.threadSRUI_LowerConveyor.Size = new System.Drawing.Size(418, 109);
            this.threadSRUI_LowerConveyor.TabIndex = 0;
            // 
            // gBox_RobotB_XMMThread
            // 
            this.gBox_RobotB_XMMThread.Controls.Add(this.robotB_XMMThreadCommunicationControl);
            this.gBox_RobotB_XMMThread.Controls.Add(this.threadSRUI_RobotB_XMM);
            this.gBox_RobotB_XMMThread.Font = new System.Drawing.Font("微軟正黑體", 14.25F, System.Drawing.FontStyle.Bold, System.Drawing.GraphicsUnit.Point, ((byte)(136)));
            this.gBox_RobotB_XMMThread.ForeColor = System.Drawing.SystemColors.HotTrack;
            this.gBox_RobotB_XMMThread.Location = new System.Drawing.Point(450, 451);
            this.gBox_RobotB_XMMThread.Name = "gBox_RobotB_XMMThread";
            this.gBox_RobotB_XMMThread.Size = new System.Drawing.Size(425, 215);
            this.gBox_RobotB_XMMThread.TabIndex = 13;
            this.gBox_RobotB_XMMThread.TabStop = false;
            this.gBox_RobotB_XMMThread.Text = "RobotB_XMM流程";
            // 
            // robotB_XMMThreadCommunicationControl
            // 
            this.robotB_XMMThreadCommunicationControl.Location = new System.Drawing.Point(5, 145);
            this.robotB_XMMThreadCommunicationControl.Margin = new System.Windows.Forms.Padding(4);
            this.robotB_XMMThreadCommunicationControl.Name = "robotB_XMMThreadCommunicationControl";
            this.robotB_XMMThreadCommunicationControl.Size = new System.Drawing.Size(216, 59);
            this.robotB_XMMThreadCommunicationControl.TabIndex = 2;
            this.robotB_XMMThreadCommunicationControl.ThreadName = "ThreadVarName";
            // 
            // threadSRUI_RobotB_XMM
            // 
            this.threadSRUI_RobotB_XMM.Font = new System.Drawing.Font("微軟正黑體", 12F, System.Drawing.FontStyle.Regular, System.Drawing.GraphicsUnit.Point, ((byte)(136)));
            this.threadSRUI_RobotB_XMM.Location = new System.Drawing.Point(5, 30);
            this.threadSRUI_RobotB_XMM.Name = "threadSRUI_RobotB_XMM";
            this.threadSRUI_RobotB_XMM.Size = new System.Drawing.Size(418, 109);
            this.threadSRUI_RobotB_XMM.TabIndex = 0;
            // 
            // gBox_RobotA_XMMThread
            // 
            this.gBox_RobotA_XMMThread.Controls.Add(this.robotA_XMMThreadCommunicationControl);
            this.gBox_RobotA_XMMThread.Controls.Add(this.threadSRUI_RobotA_XMM);
            this.gBox_RobotA_XMMThread.Font = new System.Drawing.Font("微軟正黑體", 14.25F, System.Drawing.FontStyle.Bold, System.Drawing.GraphicsUnit.Point, ((byte)(136)));
            this.gBox_RobotA_XMMThread.ForeColor = System.Drawing.SystemColors.HotTrack;
            this.gBox_RobotA_XMMThread.Location = new System.Drawing.Point(10, 451);
            this.gBox_RobotA_XMMThread.Name = "gBox_RobotA_XMMThread";
            this.gBox_RobotA_XMMThread.Size = new System.Drawing.Size(425, 215);
            this.gBox_RobotA_XMMThread.TabIndex = 12;
            this.gBox_RobotA_XMMThread.TabStop = false;
            this.gBox_RobotA_XMMThread.Text = "RobotA_XMM流程";
            // 
            // robotA_XMMThreadCommunicationControl
            // 
            this.robotA_XMMThreadCommunicationControl.Location = new System.Drawing.Point(5, 145);
            this.robotA_XMMThreadCommunicationControl.Margin = new System.Windows.Forms.Padding(4);
            this.robotA_XMMThreadCommunicationControl.Name = "robotA_XMMThreadCommunicationControl";
            this.robotA_XMMThreadCommunicationControl.Size = new System.Drawing.Size(216, 59);
            this.robotA_XMMThreadCommunicationControl.TabIndex = 1;
            this.robotA_XMMThreadCommunicationControl.ThreadName = "ThreadVarName";
            // 
            // threadSRUI_RobotA_XMM
            // 
            this.threadSRUI_RobotA_XMM.Font = new System.Drawing.Font("微軟正黑體", 12F, System.Drawing.FontStyle.Regular, System.Drawing.GraphicsUnit.Point, ((byte)(136)));
            this.threadSRUI_RobotA_XMM.Location = new System.Drawing.Point(5, 30);
            this.threadSRUI_RobotA_XMM.Name = "threadSRUI_RobotA_XMM";
            this.threadSRUI_RobotA_XMM.Size = new System.Drawing.Size(418, 109);
            this.threadSRUI_RobotA_XMM.TabIndex = 0;
            // 
            // gBox_PCBFeederThread
            // 
            this.gBox_PCBFeederThread.Controls.Add(this.PCBFeederThreadCommunicationControl);
            this.gBox_PCBFeederThread.Controls.Add(this.threadSRUI_PCBFeeder);
            this.gBox_PCBFeederThread.Font = new System.Drawing.Font("微軟正黑體", 14.25F, System.Drawing.FontStyle.Bold, System.Drawing.GraphicsUnit.Point, ((byte)(136)));
            this.gBox_PCBFeederThread.ForeColor = System.Drawing.SystemColors.HotTrack;
            this.gBox_PCBFeederThread.Location = new System.Drawing.Point(10, 230);
            this.gBox_PCBFeederThread.Name = "gBox_PCBFeederThread";
            this.gBox_PCBFeederThread.Size = new System.Drawing.Size(425, 215);
            this.gBox_PCBFeederThread.TabIndex = 11;
            this.gBox_PCBFeederThread.TabStop = false;
            this.gBox_PCBFeederThread.Text = "PCB供料機交握流程";
            // 
            // PCBFeederThreadCommunicationControl
            // 
            this.PCBFeederThreadCommunicationControl.Location = new System.Drawing.Point(7, 149);
            this.PCBFeederThreadCommunicationControl.Margin = new System.Windows.Forms.Padding(4);
            this.PCBFeederThreadCommunicationControl.Name = "PCBFeederThreadCommunicationControl";
            this.PCBFeederThreadCommunicationControl.Size = new System.Drawing.Size(216, 59);
            this.PCBFeederThreadCommunicationControl.TabIndex = 4;
            this.PCBFeederThreadCommunicationControl.ThreadName = "ThreadVarName";
            // 
            // threadSRUI_PCBFeeder
            // 
            this.threadSRUI_PCBFeeder.Font = new System.Drawing.Font("微軟正黑體", 12F, System.Drawing.FontStyle.Regular, System.Drawing.GraphicsUnit.Point, ((byte)(136)));
            this.threadSRUI_PCBFeeder.Location = new System.Drawing.Point(5, 30);
            this.threadSRUI_PCBFeeder.Name = "threadSRUI_PCBFeeder";
            this.threadSRUI_PCBFeeder.Size = new System.Drawing.Size(418, 113);
            this.threadSRUI_PCBFeeder.TabIndex = 0;
            // 
            // gBox_Conveyor_StopperThread
            // 
            this.gBox_Conveyor_StopperThread.Controls.Add(this.conveyor_StopperThreadCommunicationControl);
            this.gBox_Conveyor_StopperThread.Controls.Add(this.threadSRUI_Conveyor_Stopper);
            this.gBox_Conveyor_StopperThread.Font = new System.Drawing.Font("微軟正黑體", 14.25F, System.Drawing.FontStyle.Bold, System.Drawing.GraphicsUnit.Point, ((byte)(136)));
            this.gBox_Conveyor_StopperThread.ForeColor = System.Drawing.SystemColors.HotTrack;
            this.gBox_Conveyor_StopperThread.Location = new System.Drawing.Point(450, 10);
            this.gBox_Conveyor_StopperThread.Name = "gBox_Conveyor_StopperThread";
            this.gBox_Conveyor_StopperThread.Size = new System.Drawing.Size(425, 215);
            this.gBox_Conveyor_StopperThread.TabIndex = 8;
            this.gBox_Conveyor_StopperThread.TabStop = false;
            this.gBox_Conveyor_StopperThread.Text = "CV止擋流程";
            // 
            // conveyor_StopperThreadCommunicationControl
            // 
            this.conveyor_StopperThreadCommunicationControl.Location = new System.Drawing.Point(5, 145);
            this.conveyor_StopperThreadCommunicationControl.Margin = new System.Windows.Forms.Padding(4);
            this.conveyor_StopperThreadCommunicationControl.Name = "conveyor_StopperThreadCommunicationControl";
            this.conveyor_StopperThreadCommunicationControl.Size = new System.Drawing.Size(216, 59);
            this.conveyor_StopperThreadCommunicationControl.TabIndex = 3;
            this.conveyor_StopperThreadCommunicationControl.ThreadName = "ThreadVarName";
            this.conveyor_StopperThreadCommunicationControl.SelectedValueOfCommunicationStateChanged += new System.EventHandler(this.ConveyorThreadCommunicationStateChanged);
            // 
            // threadSRUI_Conveyor_Stopper
            // 
            this.threadSRUI_Conveyor_Stopper.Font = new System.Drawing.Font("微軟正黑體", 12F, System.Drawing.FontStyle.Regular, System.Drawing.GraphicsUnit.Point, ((byte)(136)));
            this.threadSRUI_Conveyor_Stopper.Location = new System.Drawing.Point(5, 30);
            this.threadSRUI_Conveyor_Stopper.Name = "threadSRUI_Conveyor_Stopper";
            this.threadSRUI_Conveyor_Stopper.Size = new System.Drawing.Size(418, 109);
            this.threadSRUI_Conveyor_Stopper.TabIndex = 0;
            // 
            // gBox_ConveyorThread
            // 
            this.gBox_ConveyorThread.Controls.Add(this.threadSRUI_Conveyor);
            this.gBox_ConveyorThread.Font = new System.Drawing.Font("微軟正黑體", 14.25F, System.Drawing.FontStyle.Bold, System.Drawing.GraphicsUnit.Point, ((byte)(136)));
            this.gBox_ConveyorThread.ForeColor = System.Drawing.SystemColors.HotTrack;
            this.gBox_ConveyorThread.Location = new System.Drawing.Point(10, 10);
            this.gBox_ConveyorThread.Name = "gBox_ConveyorThread";
            this.gBox_ConveyorThread.Size = new System.Drawing.Size(425, 215);
            this.gBox_ConveyorThread.TabIndex = 7;
            this.gBox_ConveyorThread.TabStop = false;
            this.gBox_ConveyorThread.Text = "CV流程";
            // 
            // threadSRUI_Conveyor
            // 
            this.threadSRUI_Conveyor.Font = new System.Drawing.Font("微軟正黑體", 12F, System.Drawing.FontStyle.Regular, System.Drawing.GraphicsUnit.Point, ((byte)(136)));
            this.threadSRUI_Conveyor.Location = new System.Drawing.Point(5, 30);
            this.threadSRUI_Conveyor.Name = "threadSRUI_Conveyor";
            this.threadSRUI_Conveyor.Size = new System.Drawing.Size(418, 109);
            this.threadSRUI_Conveyor.TabIndex = 0;
            // 
            // messagePage
            // 
            this.messagePage.Controls.Add(this.groupBox9);
            this.messagePage.Controls.Add(this.groupBox8);
            this.messagePage.Controls.Add(this.groupBox4);
            this.messagePage.Controls.Add(this.groupBox3);
            this.messagePage.Controls.Add(this.SFISMsg_groupBox);
            this.messagePage.Controls.Add(this.ProductType_groupBox);
            this.messagePage.Location = new System.Drawing.Point(4, 25);
            this.messagePage.Name = "messagePage";
            this.messagePage.Size = new System.Drawing.Size(776, 638);
            this.messagePage.TabIndex = 6;
            this.messagePage.Text = "Message";
            this.messagePage.UseVisualStyleBackColor = true;
            // 
            // groupBox9
            // 
            this.groupBox9.Controls.Add(this.Keyence_SR_SDK_BarcodeReader_Coldplate);
            this.groupBox9.Font = new System.Drawing.Font("微軟正黑體", 14.25F, System.Drawing.FontStyle.Regular, System.Drawing.GraphicsUnit.Point, ((byte)(136)));
            this.groupBox9.Location = new System.Drawing.Point(446, 382);
            this.groupBox9.Name = "groupBox9";
            this.groupBox9.Size = new System.Drawing.Size(210, 215);
            this.groupBox9.TabIndex = 20;
            this.groupBox9.TabStop = false;
            this.groupBox9.Text = "Reader_Coldplate";
            // 
            // Keyence_SR_SDK_BarcodeReader_Coldplate
            // 
            this.Keyence_SR_SDK_BarcodeReader_Coldplate.Location = new System.Drawing.Point(6, 32);
            this.Keyence_SR_SDK_BarcodeReader_Coldplate.Margin = new System.Windows.Forms.Padding(4);
            this.Keyence_SR_SDK_BarcodeReader_Coldplate.Name = "Keyence_SR_SDK_BarcodeReader_Coldplate";
            this.Keyence_SR_SDK_BarcodeReader_Coldplate.Size = new System.Drawing.Size(197, 173);
            this.Keyence_SR_SDK_BarcodeReader_Coldplate.TabIndex = 18;
            // 
            // groupBox8
            // 
            this.groupBox8.Controls.Add(this.Keyence_SR_SDK_BarcodeReader_PCB);
            this.groupBox8.Font = new System.Drawing.Font("微軟正黑體", 14.25F, System.Drawing.FontStyle.Regular, System.Drawing.GraphicsUnit.Point, ((byte)(136)));
            this.groupBox8.Location = new System.Drawing.Point(230, 382);
            this.groupBox8.Name = "groupBox8";
            this.groupBox8.Size = new System.Drawing.Size(210, 215);
            this.groupBox8.TabIndex = 20;
            this.groupBox8.TabStop = false;
            this.groupBox8.Text = "Reader_PCB";
            // 
            // Keyence_SR_SDK_BarcodeReader_PCB
            // 
            this.Keyence_SR_SDK_BarcodeReader_PCB.Location = new System.Drawing.Point(6, 32);
            this.Keyence_SR_SDK_BarcodeReader_PCB.Margin = new System.Windows.Forms.Padding(4);
            this.Keyence_SR_SDK_BarcodeReader_PCB.Name = "Keyence_SR_SDK_BarcodeReader_PCB";
            this.Keyence_SR_SDK_BarcodeReader_PCB.Size = new System.Drawing.Size(197, 173);
            this.Keyence_SR_SDK_BarcodeReader_PCB.TabIndex = 18;
            // 
            // groupBox4
            // 
            this.groupBox4.Controls.Add(this.Keyence_SR_SDK_BarcodeReader_Cable);
            this.groupBox4.Font = new System.Drawing.Font("微軟正黑體", 14.25F, System.Drawing.FontStyle.Regular, System.Drawing.GraphicsUnit.Point, ((byte)(136)));
            this.groupBox4.Location = new System.Drawing.Point(14, 382);
            this.groupBox4.Name = "groupBox4";
            this.groupBox4.Size = new System.Drawing.Size(210, 215);
            this.groupBox4.TabIndex = 19;
            this.groupBox4.TabStop = false;
            this.groupBox4.Text = "Reader_Cable";
            // 
            // Keyence_SR_SDK_BarcodeReader_Cable
            // 
            this.Keyence_SR_SDK_BarcodeReader_Cable.Location = new System.Drawing.Point(6, 32);
            this.Keyence_SR_SDK_BarcodeReader_Cable.Margin = new System.Windows.Forms.Padding(4);
            this.Keyence_SR_SDK_BarcodeReader_Cable.Name = "Keyence_SR_SDK_BarcodeReader_Cable";
            this.Keyence_SR_SDK_BarcodeReader_Cable.Size = new System.Drawing.Size(197, 173);
            this.Keyence_SR_SDK_BarcodeReader_Cable.TabIndex = 18;
            // 
            // groupBox3
            // 
            this.groupBox3.Controls.Add(this.chbIsAgvTransMode);
            this.groupBox3.Controls.Add(this.chbIsUploadSFIS);
            this.groupBox3.Controls.Add(this.chbIsOmniverseEnabled);
            this.groupBox3.Font = new System.Drawing.Font("微軟正黑體", 15.75F, System.Drawing.FontStyle.Regular, System.Drawing.GraphicsUnit.Point, ((byte)(136)));
            this.groupBox3.Location = new System.Drawing.Point(8, 13);
            this.groupBox3.Name = "groupBox3";
            this.groupBox3.Size = new System.Drawing.Size(235, 190);
            this.groupBox3.TabIndex = 15;
            this.groupBox3.TabStop = false;
            this.groupBox3.Text = "Pass Setting";
            // 
            // chbIsAgvTransMode
            // 
            this.chbIsAgvTransMode.AutoSize = true;
            this.chbIsAgvTransMode.Checked = true;
            this.chbIsAgvTransMode.CheckState = System.Windows.Forms.CheckState.Checked;
            this.chbIsAgvTransMode.Font = new System.Drawing.Font("微軟正黑體", 12F, System.Drawing.FontStyle.Bold, System.Drawing.GraphicsUnit.Point, ((byte)(136)));
            this.chbIsAgvTransMode.Location = new System.Drawing.Point(6, 99);
            this.chbIsAgvTransMode.Name = "chbIsAgvTransMode";
            this.chbIsAgvTransMode.Size = new System.Drawing.Size(176, 25);
            this.chbIsAgvTransMode.TabIndex = 17;
            this.chbIsAgvTransMode.Text = "是否啟用AGV收送料";
            this.chbIsAgvTransMode.UseVisualStyleBackColor = true;
            this.chbIsAgvTransMode.Visible = false;
            // 
            // chbIsUploadSFIS
            // 
            this.chbIsUploadSFIS.AutoSize = true;
            this.chbIsUploadSFIS.Font = new System.Drawing.Font("微軟正黑體", 12F, System.Drawing.FontStyle.Bold, System.Drawing.GraphicsUnit.Point, ((byte)(136)));
            this.chbIsUploadSFIS.Location = new System.Drawing.Point(6, 37);
            this.chbIsUploadSFIS.Name = "chbIsUploadSFIS";
            this.chbIsUploadSFIS.Size = new System.Drawing.Size(93, 25);
            this.chbIsUploadSFIS.TabIndex = 15;
            this.chbIsUploadSFIS.Text = "上傳SFIS";
            this.chbIsUploadSFIS.UseVisualStyleBackColor = true;
            this.chbIsUploadSFIS.CheckedChanged += new System.EventHandler(this.chbIsUploadSFIS_CheckedChanged);
            // 
            // chbIsOmniverseEnabled
            // 
            this.chbIsOmniverseEnabled.AutoSize = true;
            this.chbIsOmniverseEnabled.Checked = true;
            this.chbIsOmniverseEnabled.CheckState = System.Windows.Forms.CheckState.Checked;
            this.chbIsOmniverseEnabled.Font = new System.Drawing.Font("微軟正黑體", 12F, System.Drawing.FontStyle.Bold, System.Drawing.GraphicsUnit.Point, ((byte)(136)));
            this.chbIsOmniverseEnabled.Location = new System.Drawing.Point(6, 68);
            this.chbIsOmniverseEnabled.Name = "chbIsOmniverseEnabled";
            this.chbIsOmniverseEnabled.Size = new System.Drawing.Size(210, 25);
            this.chbIsOmniverseEnabled.TabIndex = 16;
            this.chbIsOmniverseEnabled.Text = "是否詢問DigitalTwin機種";
            this.chbIsOmniverseEnabled.UseVisualStyleBackColor = true;
            this.chbIsOmniverseEnabled.Visible = false;
            // 
            // SFISMsg_groupBox
            // 
            this.SFISMsg_groupBox.Controls.Add(this.tbSFISmsg);
            this.SFISMsg_groupBox.Font = new System.Drawing.Font("微軟正黑體", 15.75F, System.Drawing.FontStyle.Regular, System.Drawing.GraphicsUnit.Point, ((byte)(136)));
            this.SFISMsg_groupBox.Location = new System.Drawing.Point(565, 13);
            this.SFISMsg_groupBox.Name = "SFISMsg_groupBox";
            this.SFISMsg_groupBox.Size = new System.Drawing.Size(504, 146);
            this.SFISMsg_groupBox.TabIndex = 9;
            this.SFISMsg_groupBox.TabStop = false;
            this.SFISMsg_groupBox.Text = "SFIS Message";
            // 
            // tbSFISmsg
            // 
            this.tbSFISmsg.Location = new System.Drawing.Point(6, 34);
            this.tbSFISmsg.Multiline = true;
            this.tbSFISmsg.Name = "tbSFISmsg";
            this.tbSFISmsg.ScrollBars = System.Windows.Forms.ScrollBars.Both;
            this.tbSFISmsg.Size = new System.Drawing.Size(441, 98);
            this.tbSFISmsg.TabIndex = 2;
            // 
            // ProductType_groupBox
            // 
            this.ProductType_groupBox.Controls.Add(this.panelCurrent);
            this.ProductType_groupBox.Controls.Add(this.panelColorBlock3);
            this.ProductType_groupBox.Controls.Add(this.panelColorBlock2);
            this.ProductType_groupBox.Controls.Add(this.panelColorBlock1);
            this.ProductType_groupBox.Font = new System.Drawing.Font("微軟正黑體", 15.75F, System.Drawing.FontStyle.Regular, System.Drawing.GraphicsUnit.Point, ((byte)(136)));
            this.ProductType_groupBox.Location = new System.Drawing.Point(272, 13);
            this.ProductType_groupBox.Name = "ProductType_groupBox";
            this.ProductType_groupBox.Size = new System.Drawing.Size(287, 190);
            this.ProductType_groupBox.TabIndex = 8;
            this.ProductType_groupBox.TabStop = false;
            this.ProductType_groupBox.Text = "Product Type";
            // 
            // panelCurrent
            // 
            this.panelCurrent.Controls.Add(this.txtCurrentWorkType);
            this.panelCurrent.Controls.Add(this.lbCurrentWorkType);
            this.panelCurrent.Font = new System.Drawing.Font("新細明體", 12F, System.Drawing.FontStyle.Regular, System.Drawing.GraphicsUnit.Pixel, ((byte)(136)));
            this.panelCurrent.Location = new System.Drawing.Point(16, 37);
            this.panelCurrent.Name = "panelCurrent";
            this.panelCurrent.Padding = new System.Windows.Forms.Padding(3);
            this.panelCurrent.Size = new System.Drawing.Size(257, 27);
            this.panelCurrent.TabIndex = 12;
            // 
            // txtCurrentWorkType
            // 
            this.txtCurrentWorkType.AuthorityLevel = MtdLibrary.Data.EditAuthorityLevel.Disable;
            this.txtCurrentWorkType.BackColor = System.Drawing.SystemColors.Window;
            this.txtCurrentWorkType.BorderStyle = System.Windows.Forms.BorderStyle.None;
            this.txtCurrentWorkType.DisplayField = null;
            this.txtCurrentWorkType.Dock = System.Windows.Forms.DockStyle.Left;
            this.txtCurrentWorkType.Font = new System.Drawing.Font("微軟正黑體", 16F, System.Drawing.FontStyle.Bold, System.Drawing.GraphicsUnit.Pixel);
            this.txtCurrentWorkType.Location = new System.Drawing.Point(113, 3);
            this.txtCurrentWorkType.Name = "txtCurrentWorkType";
            this.txtCurrentWorkType.ReadOnly = true;
            this.txtCurrentWorkType.RegExpress = null;
            this.txtCurrentWorkType.Size = new System.Drawing.Size(100, 22);
            this.txtCurrentWorkType.TabIndex = 8;
            this.txtCurrentWorkType.WatermarkText = null;
            // 
            // lbCurrentWorkType
            // 
            this.lbCurrentWorkType.AutoSize = true;
            this.lbCurrentWorkType.Dock = System.Windows.Forms.DockStyle.Left;
            this.lbCurrentWorkType.Font = new System.Drawing.Font("微軟正黑體", 16F, System.Drawing.FontStyle.Bold, System.Drawing.GraphicsUnit.Pixel);
            this.lbCurrentWorkType.Location = new System.Drawing.Point(3, 3);
            this.lbCurrentWorkType.Name = "lbCurrentWorkType";
            this.lbCurrentWorkType.Size = new System.Drawing.Size(110, 21);
            this.lbCurrentWorkType.TabIndex = 6;
            this.lbCurrentWorkType.Text = "當前作業機種:";
            this.lbCurrentWorkType.TextAlign = System.Drawing.ContentAlignment.MiddleLeft;
            // 
            // panelColorBlock3
            // 
            this.panelColorBlock3.BackColor = System.Drawing.Color.FromArgb(((int)(((byte)(128)))), ((int)(((byte)(255)))), ((int)(((byte)(128)))));
            this.panelColorBlock3.Controls.Add(this.txtSfisChoose);
            this.panelColorBlock3.Controls.Add(this.lbSfisChoose);
            this.panelColorBlock3.Font = new System.Drawing.Font("新細明體", 12F, System.Drawing.FontStyle.Regular, System.Drawing.GraphicsUnit.Pixel, ((byte)(136)));
            this.panelColorBlock3.Location = new System.Drawing.Point(16, 146);
            this.panelColorBlock3.Name = "panelColorBlock3";
            this.panelColorBlock3.Padding = new System.Windows.Forms.Padding(3);
            this.panelColorBlock3.Size = new System.Drawing.Size(257, 25);
            this.panelColorBlock3.TabIndex = 11;
            // 
            // txtSfisChoose
            // 
            this.txtSfisChoose.AuthorityLevel = MtdLibrary.Data.EditAuthorityLevel.Disable;
            this.txtSfisChoose.BackColor = System.Drawing.Color.FromArgb(((int)(((byte)(128)))), ((int)(((byte)(255)))), ((int)(((byte)(128)))));
            this.txtSfisChoose.BorderStyle = System.Windows.Forms.BorderStyle.None;
            this.txtSfisChoose.DisplayField = null;
            this.txtSfisChoose.Dock = System.Windows.Forms.DockStyle.Left;
            this.txtSfisChoose.Font = new System.Drawing.Font("微軟正黑體", 14F, System.Drawing.FontStyle.Bold, System.Drawing.GraphicsUnit.Pixel);
            this.txtSfisChoose.Location = new System.Drawing.Point(71, 3);
            this.txtSfisChoose.Name = "txtSfisChoose";
            this.txtSfisChoose.ReadOnly = true;
            this.txtSfisChoose.RegExpress = null;
            this.txtSfisChoose.Size = new System.Drawing.Size(100, 19);
            this.txtSfisChoose.TabIndex = 6;
            this.txtSfisChoose.WatermarkText = null;
            // 
            // lbSfisChoose
            // 
            this.lbSfisChoose.AutoSize = true;
            this.lbSfisChoose.BackColor = System.Drawing.Color.Transparent;
            this.lbSfisChoose.Dock = System.Windows.Forms.DockStyle.Left;
            this.lbSfisChoose.Font = new System.Drawing.Font("微軟正黑體", 14F, System.Drawing.FontStyle.Bold, System.Drawing.GraphicsUnit.Pixel, ((byte)(136)));
            this.lbSfisChoose.Location = new System.Drawing.Point(3, 3);
            this.lbSfisChoose.Margin = new System.Windows.Forms.Padding(0);
            this.lbSfisChoose.Name = "lbSfisChoose";
            this.lbSfisChoose.Size = new System.Drawing.Size(68, 18);
            this.lbSfisChoose.TabIndex = 5;
            this.lbSfisChoose.Text = "SFIS機種:";
            this.lbSfisChoose.TextAlign = System.Drawing.ContentAlignment.MiddleLeft;
            // 
            // panelColorBlock2
            // 
            this.panelColorBlock2.BackColor = System.Drawing.Color.LightSalmon;
            this.panelColorBlock2.Controls.Add(this.txtOmniverseChoose);
            this.panelColorBlock2.Controls.Add(this.lbOmniverseChoose);
            this.panelColorBlock2.Font = new System.Drawing.Font("新細明體", 12F, System.Drawing.FontStyle.Regular, System.Drawing.GraphicsUnit.Pixel, ((byte)(136)));
            this.panelColorBlock2.Location = new System.Drawing.Point(16, 115);
            this.panelColorBlock2.Name = "panelColorBlock2";
            this.panelColorBlock2.Padding = new System.Windows.Forms.Padding(3);
            this.panelColorBlock2.Size = new System.Drawing.Size(257, 25);
            this.panelColorBlock2.TabIndex = 10;
            // 
            // txtOmniverseChoose
            // 
            this.txtOmniverseChoose.AuthorityLevel = MtdLibrary.Data.EditAuthorityLevel.Disable;
            this.txtOmniverseChoose.BackColor = System.Drawing.Color.LightSalmon;
            this.txtOmniverseChoose.BorderStyle = System.Windows.Forms.BorderStyle.None;
            this.txtOmniverseChoose.DisplayField = null;
            this.txtOmniverseChoose.Dock = System.Windows.Forms.DockStyle.Left;
            this.txtOmniverseChoose.Font = new System.Drawing.Font("微軟正黑體", 14F, System.Drawing.FontStyle.Bold, System.Drawing.GraphicsUnit.Pixel);
            this.txtOmniverseChoose.Location = new System.Drawing.Point(117, 3);
            this.txtOmniverseChoose.Name = "txtOmniverseChoose";
            this.txtOmniverseChoose.ReadOnly = true;
            this.txtOmniverseChoose.RegExpress = null;
            this.txtOmniverseChoose.Size = new System.Drawing.Size(100, 19);
            this.txtOmniverseChoose.TabIndex = 5;
            this.txtOmniverseChoose.WatermarkText = null;
            // 
            // lbOmniverseChoose
            // 
            this.lbOmniverseChoose.AutoSize = true;
            this.lbOmniverseChoose.BackColor = System.Drawing.Color.Transparent;
            this.lbOmniverseChoose.Dock = System.Windows.Forms.DockStyle.Left;
            this.lbOmniverseChoose.Font = new System.Drawing.Font("微軟正黑體", 14F, System.Drawing.FontStyle.Bold, System.Drawing.GraphicsUnit.Pixel, ((byte)(136)));
            this.lbOmniverseChoose.Location = new System.Drawing.Point(3, 3);
            this.lbOmniverseChoose.Margin = new System.Windows.Forms.Padding(0);
            this.lbOmniverseChoose.Name = "lbOmniverseChoose";
            this.lbOmniverseChoose.Size = new System.Drawing.Size(114, 18);
            this.lbOmniverseChoose.TabIndex = 4;
            this.lbOmniverseChoose.Text = "Omniverse機種:";
            this.lbOmniverseChoose.TextAlign = System.Drawing.ContentAlignment.MiddleLeft;
            // 
            // panelColorBlock1
            // 
            this.panelColorBlock1.BackColor = System.Drawing.SystemColors.InactiveCaption;
            this.panelColorBlock1.Controls.Add(this.txtManualChoose);
            this.panelColorBlock1.Controls.Add(this.lbManualChoose);
            this.panelColorBlock1.Font = new System.Drawing.Font("新細明體", 12F, System.Drawing.FontStyle.Regular, System.Drawing.GraphicsUnit.Pixel, ((byte)(136)));
            this.panelColorBlock1.ForeColor = System.Drawing.SystemColors.InactiveCaptionText;
            this.panelColorBlock1.Location = new System.Drawing.Point(16, 84);
            this.panelColorBlock1.Name = "panelColorBlock1";
            this.panelColorBlock1.Padding = new System.Windows.Forms.Padding(3);
            this.panelColorBlock1.Size = new System.Drawing.Size(257, 25);
            this.panelColorBlock1.TabIndex = 9;
            // 
            // txtManualChoose
            // 
            this.txtManualChoose.AuthorityLevel = MtdLibrary.Data.EditAuthorityLevel.Disable;
            this.txtManualChoose.BackColor = System.Drawing.SystemColors.InactiveCaption;
            this.txtManualChoose.BorderStyle = System.Windows.Forms.BorderStyle.None;
            this.txtManualChoose.DisplayField = null;
            this.txtManualChoose.Dock = System.Windows.Forms.DockStyle.Left;
            this.txtManualChoose.Font = new System.Drawing.Font("微軟正黑體", 14F, System.Drawing.FontStyle.Bold, System.Drawing.GraphicsUnit.Pixel);
            this.txtManualChoose.Location = new System.Drawing.Point(71, 3);
            this.txtManualChoose.Name = "txtManualChoose";
            this.txtManualChoose.ReadOnly = true;
            this.txtManualChoose.RegExpress = null;
            this.txtManualChoose.Size = new System.Drawing.Size(100, 19);
            this.txtManualChoose.TabIndex = 4;
            this.txtManualChoose.WatermarkText = null;
            // 
            // lbManualChoose
            // 
            this.lbManualChoose.AutoSize = true;
            this.lbManualChoose.BackColor = System.Drawing.Color.Transparent;
            this.lbManualChoose.Dock = System.Windows.Forms.DockStyle.Left;
            this.lbManualChoose.Font = new System.Drawing.Font("微軟正黑體", 14F, System.Drawing.FontStyle.Bold, System.Drawing.GraphicsUnit.Pixel, ((byte)(136)));
            this.lbManualChoose.Location = new System.Drawing.Point(3, 3);
            this.lbManualChoose.Margin = new System.Windows.Forms.Padding(0);
            this.lbManualChoose.Name = "lbManualChoose";
            this.lbManualChoose.Size = new System.Drawing.Size(68, 18);
            this.lbManualChoose.TabIndex = 3;
            this.lbManualChoose.Text = "人員選擇:";
            this.lbManualChoose.TextAlign = System.Drawing.ContentAlignment.MiddleLeft;
            // 
            // test2Page
            // 
            this.test2Page.Controls.Add(this.gBox_CableFeederThread);
            this.test2Page.Controls.Add(this.gBox_CableFeederReplenishThread);
            this.test2Page.Controls.Add(this.gBox_RobotB_ACMThread);
            this.test2Page.Controls.Add(this.gBox_RobotA_ACMThread);
            this.test2Page.Location = new System.Drawing.Point(4, 25);
            this.test2Page.Name = "test2Page";
            this.test2Page.Size = new System.Drawing.Size(776, 638);
            this.test2Page.TabIndex = 7;
            this.test2Page.Text = "Test2";
            this.test2Page.UseVisualStyleBackColor = true;
            // 
            // gBox_CableFeederThread
            // 
            this.gBox_CableFeederThread.Controls.Add(this.cableFeederThreadCommunicationControl);
            this.gBox_CableFeederThread.Controls.Add(this.threadSRUI_CableFeeder);
            this.gBox_CableFeederThread.Font = new System.Drawing.Font("微軟正黑體", 14.25F, System.Drawing.FontStyle.Bold, System.Drawing.GraphicsUnit.Point, ((byte)(136)));
            this.gBox_CableFeederThread.ForeColor = System.Drawing.SystemColors.HotTrack;
            this.gBox_CableFeederThread.Location = new System.Drawing.Point(10, 240);
            this.gBox_CableFeederThread.Name = "gBox_CableFeederThread";
            this.gBox_CableFeederThread.Size = new System.Drawing.Size(425, 215);
            this.gBox_CableFeederThread.TabIndex = 14;
            this.gBox_CableFeederThread.TabStop = false;
            this.gBox_CableFeederThread.Text = "CableFeeder流程";
            // 
            // cableFeederThreadCommunicationControl
            // 
            this.cableFeederThreadCommunicationControl.Location = new System.Drawing.Point(5, 145);
            this.cableFeederThreadCommunicationControl.Margin = new System.Windows.Forms.Padding(4);
            this.cableFeederThreadCommunicationControl.Name = "cableFeederThreadCommunicationControl";
            this.cableFeederThreadCommunicationControl.Size = new System.Drawing.Size(216, 59);
            this.cableFeederThreadCommunicationControl.TabIndex = 3;
            this.cableFeederThreadCommunicationControl.ThreadName = "ThreadVarName";
            this.cableFeederThreadCommunicationControl.SelectedValueOfCommunicationStateChanged += new System.EventHandler(this.CableFeederThreadCommunicationStateChanged);
            // 
            // threadSRUI_CableFeeder
            // 
            this.threadSRUI_CableFeeder.Font = new System.Drawing.Font("微軟正黑體", 12F, System.Drawing.FontStyle.Regular, System.Drawing.GraphicsUnit.Point, ((byte)(136)));
            this.threadSRUI_CableFeeder.Location = new System.Drawing.Point(5, 30);
            this.threadSRUI_CableFeeder.Name = "threadSRUI_CableFeeder";
            this.threadSRUI_CableFeeder.Size = new System.Drawing.Size(418, 109);
            this.threadSRUI_CableFeeder.TabIndex = 0;
            // 
            // gBox_CableFeederReplenishThread
            // 
            this.gBox_CableFeederReplenishThread.Controls.Add(this.cableFeeder_ReplenishThreadCommunicationControl);
            this.gBox_CableFeederReplenishThread.Controls.Add(this.threadSRUI_CableFeeder_Replenish);
            this.gBox_CableFeederReplenishThread.Font = new System.Drawing.Font("微軟正黑體", 14.25F, System.Drawing.FontStyle.Bold, System.Drawing.GraphicsUnit.Point, ((byte)(136)));
            this.gBox_CableFeederReplenishThread.ForeColor = System.Drawing.SystemColors.HotTrack;
            this.gBox_CableFeederReplenishThread.Location = new System.Drawing.Point(450, 240);
            this.gBox_CableFeederReplenishThread.Name = "gBox_CableFeederReplenishThread";
            this.gBox_CableFeederReplenishThread.Size = new System.Drawing.Size(425, 215);
            this.gBox_CableFeederReplenishThread.TabIndex = 13;
            this.gBox_CableFeederReplenishThread.TabStop = false;
            this.gBox_CableFeederReplenishThread.Text = "CableFeeder補料流程";
            // 
            // cableFeeder_ReplenishThreadCommunicationControl
            // 
            this.cableFeeder_ReplenishThreadCommunicationControl.Location = new System.Drawing.Point(5, 145);
            this.cableFeeder_ReplenishThreadCommunicationControl.Margin = new System.Windows.Forms.Padding(4);
            this.cableFeeder_ReplenishThreadCommunicationControl.Name = "cableFeeder_ReplenishThreadCommunicationControl";
            this.cableFeeder_ReplenishThreadCommunicationControl.Size = new System.Drawing.Size(216, 59);
            this.cableFeeder_ReplenishThreadCommunicationControl.TabIndex = 3;
            this.cableFeeder_ReplenishThreadCommunicationControl.ThreadName = "ThreadVarName";
            this.cableFeeder_ReplenishThreadCommunicationControl.SelectedValueOfCommunicationStateChanged += new System.EventHandler(this.CableMagazineThreadCommunicationStateChanged);
            // 
            // threadSRUI_CableFeeder_Replenish
            // 
            this.threadSRUI_CableFeeder_Replenish.Font = new System.Drawing.Font("微軟正黑體", 12F, System.Drawing.FontStyle.Regular, System.Drawing.GraphicsUnit.Point, ((byte)(136)));
            this.threadSRUI_CableFeeder_Replenish.Location = new System.Drawing.Point(5, 30);
            this.threadSRUI_CableFeeder_Replenish.Name = "threadSRUI_CableFeeder_Replenish";
            this.threadSRUI_CableFeeder_Replenish.Size = new System.Drawing.Size(418, 109);
            this.threadSRUI_CableFeeder_Replenish.TabIndex = 0;
            // 
            // gBox_RobotB_ACMThread
            // 
            this.gBox_RobotB_ACMThread.Controls.Add(this.robotB_ACMThreadCommunicationControl);
            this.gBox_RobotB_ACMThread.Controls.Add(this.threadSRUI_RobotB_ACM);
            this.gBox_RobotB_ACMThread.Font = new System.Drawing.Font("微軟正黑體", 14.25F, System.Drawing.FontStyle.Bold, System.Drawing.GraphicsUnit.Point, ((byte)(136)));
            this.gBox_RobotB_ACMThread.ForeColor = System.Drawing.SystemColors.HotTrack;
            this.gBox_RobotB_ACMThread.Location = new System.Drawing.Point(450, 10);
            this.gBox_RobotB_ACMThread.Name = "gBox_RobotB_ACMThread";
            this.gBox_RobotB_ACMThread.Size = new System.Drawing.Size(425, 215);
            this.gBox_RobotB_ACMThread.TabIndex = 12;
            this.gBox_RobotB_ACMThread.TabStop = false;
            this.gBox_RobotB_ACMThread.Text = "RobotB_ACM流程";
            // 
            // robotB_ACMThreadCommunicationControl
            // 
            this.robotB_ACMThreadCommunicationControl.Location = new System.Drawing.Point(5, 145);
            this.robotB_ACMThreadCommunicationControl.Margin = new System.Windows.Forms.Padding(4);
            this.robotB_ACMThreadCommunicationControl.Name = "robotB_ACMThreadCommunicationControl";
            this.robotB_ACMThreadCommunicationControl.Size = new System.Drawing.Size(216, 59);
            this.robotB_ACMThreadCommunicationControl.TabIndex = 2;
            this.robotB_ACMThreadCommunicationControl.ThreadName = "ThreadVarName";
            this.robotB_ACMThreadCommunicationControl.SelectedValueOfCommunicationStateChanged += new System.EventHandler(this.RobotB_ACMThreadCommunicationStateChanged);
            // 
            // threadSRUI_RobotB_ACM
            // 
            this.threadSRUI_RobotB_ACM.Font = new System.Drawing.Font("微軟正黑體", 12F, System.Drawing.FontStyle.Regular, System.Drawing.GraphicsUnit.Point, ((byte)(136)));
            this.threadSRUI_RobotB_ACM.Location = new System.Drawing.Point(5, 30);
            this.threadSRUI_RobotB_ACM.Name = "threadSRUI_RobotB_ACM";
            this.threadSRUI_RobotB_ACM.Size = new System.Drawing.Size(418, 109);
            this.threadSRUI_RobotB_ACM.TabIndex = 0;
            // 
            // gBox_RobotA_ACMThread
            // 
            this.gBox_RobotA_ACMThread.Controls.Add(this.robotA_ACMThreadCommunicationControl);
            this.gBox_RobotA_ACMThread.Controls.Add(this.threadSRUI_RobotA_ACM);
            this.gBox_RobotA_ACMThread.Font = new System.Drawing.Font("微軟正黑體", 14.25F, System.Drawing.FontStyle.Bold, System.Drawing.GraphicsUnit.Point, ((byte)(136)));
            this.gBox_RobotA_ACMThread.ForeColor = System.Drawing.SystemColors.HotTrack;
            this.gBox_RobotA_ACMThread.Location = new System.Drawing.Point(10, 10);
            this.gBox_RobotA_ACMThread.Name = "gBox_RobotA_ACMThread";
            this.gBox_RobotA_ACMThread.Size = new System.Drawing.Size(425, 215);
            this.gBox_RobotA_ACMThread.TabIndex = 11;
            this.gBox_RobotA_ACMThread.TabStop = false;
            this.gBox_RobotA_ACMThread.Text = "RobotA_ACM流程";
            // 
            // robotA_ACMThreadCommunicationControl
            // 
            this.robotA_ACMThreadCommunicationControl.Location = new System.Drawing.Point(5, 145);
            this.robotA_ACMThreadCommunicationControl.Margin = new System.Windows.Forms.Padding(4);
            this.robotA_ACMThreadCommunicationControl.Name = "robotA_ACMThreadCommunicationControl";
            this.robotA_ACMThreadCommunicationControl.Size = new System.Drawing.Size(216, 59);
            this.robotA_ACMThreadCommunicationControl.TabIndex = 1;
            this.robotA_ACMThreadCommunicationControl.ThreadName = "ThreadVarName";
            this.robotA_ACMThreadCommunicationControl.SelectedValueOfCommunicationStateChanged += new System.EventHandler(this.RobotA_ACMThreadCommunicationStateChanged);
            // 
            // threadSRUI_RobotA_ACM
            // 
            this.threadSRUI_RobotA_ACM.Font = new System.Drawing.Font("微軟正黑體", 12F, System.Drawing.FontStyle.Regular, System.Drawing.GraphicsUnit.Point, ((byte)(136)));
            this.threadSRUI_RobotA_ACM.Location = new System.Drawing.Point(5, 30);
            this.threadSRUI_RobotA_ACM.Name = "threadSRUI_RobotA_ACM";
            this.threadSRUI_RobotA_ACM.Size = new System.Drawing.Size(418, 109);
            this.threadSRUI_RobotA_ACM.TabIndex = 0;
            // 
            // button4
            // 
            this.button4.Location = new System.Drawing.Point(0, 0);
            this.button4.Name = "button4";
            this.button4.Size = new System.Drawing.Size(75, 23);
            this.button4.TabIndex = 0;
            // 
            // gripperPage
            // 
            this.gripperPage.Controls.Add(this.elecCylinderUI_ElecCylinder);
            this.gripperPage.Controls.Add(this.gripperUI_GripperB);
            this.gripperPage.Controls.Add(this.gripperUI_GripperA);
            this.gripperPage.Location = new System.Drawing.Point(4, 25);
            this.gripperPage.Name = "gripperPage";
            this.gripperPage.Size = new System.Drawing.Size(776, 638);
            this.gripperPage.TabIndex = 8;
            this.gripperPage.Text = "電爪";
            this.gripperPage.UseVisualStyleBackColor = true;
            // 
            // elecCylinderUI_ElecCylinder
            // 
            this.elecCylinderUI_ElecCylinder.BorderStyle = System.Windows.Forms.BorderStyle.FixedSingle;
            this.elecCylinderUI_ElecCylinder.ElecCylinderName = "Rb2-ElecCylinder";
            this.elecCylinderUI_ElecCylinder.Font = new System.Drawing.Font("新細明體", 9F, System.Drawing.FontStyle.Regular, System.Drawing.GraphicsUnit.Pixel, ((byte)(136)));
            this.elecCylinderUI_ElecCylinder.Location = new System.Drawing.Point(8, 231);
            this.elecCylinderUI_ElecCylinder.Name = "elecCylinderUI_ElecCylinder";
            this.elecCylinderUI_ElecCylinder.Size = new System.Drawing.Size(345, 164);
            this.elecCylinderUI_ElecCylinder.TabIndex = 2;
            // 
            // gripperUI_GripperB
            // 
            this.gripperUI_GripperB.BorderStyle = System.Windows.Forms.BorderStyle.FixedSingle;
            this.gripperUI_GripperB.GripperName = "GripperB";
            this.gripperUI_GripperB.Location = new System.Drawing.Point(8, 117);
            this.gripperUI_GripperB.Name = "gripperUI_GripperB";
            this.gripperUI_GripperB.Size = new System.Drawing.Size(442, 108);
            this.gripperUI_GripperB.TabIndex = 1;
            // 
            // gripperUI_GripperA
            // 
            this.gripperUI_GripperA.BorderStyle = System.Windows.Forms.BorderStyle.FixedSingle;
            this.gripperUI_GripperA.GripperName = "GripperA";
            this.gripperUI_GripperA.Location = new System.Drawing.Point(8, 3);
            this.gripperUI_GripperA.Name = "gripperUI_GripperA";
            this.gripperUI_GripperA.Size = new System.Drawing.Size(442, 108);
            this.gripperUI_GripperA.TabIndex = 0;
            // 
            // button10
            // 
            this.button10.Font = new System.Drawing.Font("微軟正黑體", 12F, System.Drawing.FontStyle.Bold, System.Drawing.GraphicsUnit.Point, ((byte)(136)));
            this.button10.Location = new System.Drawing.Point(751, 625);
            this.button10.Name = "button10";
            this.button10.Size = new System.Drawing.Size(118, 57);
            this.button10.TabIndex = 125;
            this.button10.Text = "CalibHelper";
            this.button10.UseVisualStyleBackColor = true;
            this.button10.Visible = false;
            this.button10.Click += new System.EventHandler(this.button10_Click);
            // 
            // button5
            // 
            this.button5.Font = new System.Drawing.Font("微軟正黑體", 12F, System.Drawing.FontStyle.Bold, System.Drawing.GraphicsUnit.Point, ((byte)(136)));
            this.button5.Location = new System.Drawing.Point(875, 625);
            this.button5.Name = "button5";
            this.button5.Size = new System.Drawing.Size(118, 57);
            this.button5.TabIndex = 128;
            this.button5.Text = "GRRHelper";
            this.button5.UseVisualStyleBackColor = true;
            this.button5.Visible = false;
            this.button5.Click += new System.EventHandler(this.button5_Click);
            // 
            // outputCB_Reset_Button_Output
            // 
            this.outputCB_Reset_Button_Output.Location = new System.Drawing.Point(172, 209);
            this.outputCB_Reset_Button_Output.Margin = new System.Windows.Forms.Padding(2);
            this.outputCB_Reset_Button_Output.Name = "outputCB_Reset_Button_Output";
            this.outputCB_Reset_Button_Output.OutputCheckBoxOffText = "OFF";
            this.outputCB_Reset_Button_Output.OutputCheckBoxOnText = "ON";
            this.outputCB_Reset_Button_Output.OutputCheckBoxText = "Reset按鈕燈";
            this.outputCB_Reset_Button_Output.OutputCheckBoxTextAlign = System.Drawing.ContentAlignment.MiddleCenter;
            this.outputCB_Reset_Button_Output.Size = new System.Drawing.Size(150, 30);
            this.outputCB_Reset_Button_Output.TabIndex = 114;
            // 
            // outputCB_Stop_Button_Output
            // 
            this.outputCB_Stop_Button_Output.Location = new System.Drawing.Point(172, 175);
            this.outputCB_Stop_Button_Output.Margin = new System.Windows.Forms.Padding(2);
            this.outputCB_Stop_Button_Output.Name = "outputCB_Stop_Button_Output";
            this.outputCB_Stop_Button_Output.OutputCheckBoxOffText = "OFF";
            this.outputCB_Stop_Button_Output.OutputCheckBoxOnText = "ON";
            this.outputCB_Stop_Button_Output.OutputCheckBoxText = "Stop按鈕燈";
            this.outputCB_Stop_Button_Output.OutputCheckBoxTextAlign = System.Drawing.ContentAlignment.MiddleCenter;
            this.outputCB_Stop_Button_Output.Size = new System.Drawing.Size(150, 30);
            this.outputCB_Stop_Button_Output.TabIndex = 113;
            // 
            // outputCB_Start_Button_Output
            // 
            this.outputCB_Start_Button_Output.Location = new System.Drawing.Point(172, 141);
            this.outputCB_Start_Button_Output.Margin = new System.Windows.Forms.Padding(2);
            this.outputCB_Start_Button_Output.Name = "outputCB_Start_Button_Output";
            this.outputCB_Start_Button_Output.OutputCheckBoxOffText = "OFF";
            this.outputCB_Start_Button_Output.OutputCheckBoxOnText = "ON";
            this.outputCB_Start_Button_Output.OutputCheckBoxText = "Start按鈕燈";
            this.outputCB_Start_Button_Output.OutputCheckBoxTextAlign = System.Drawing.ContentAlignment.MiddleCenter;
            this.outputCB_Start_Button_Output.Size = new System.Drawing.Size(150, 30);
            this.outputCB_Start_Button_Output.TabIndex = 112;
            // 
            // inputLB_Start_Button_Input
            // 
            this.inputLB_Start_Button_Input.InputLabelText = "Start按鈕";
            this.inputLB_Start_Button_Input.InputLabelTextAlign = System.Drawing.ContentAlignment.MiddleCenter;
            this.inputLB_Start_Button_Input.Location = new System.Drawing.Point(8, 141);
            this.inputLB_Start_Button_Input.Margin = new System.Windows.Forms.Padding(2, 2, 2, 2);
            this.inputLB_Start_Button_Input.Name = "inputLB_Start_Button_Input";
            this.inputLB_Start_Button_Input.OffColor = System.Drawing.Color.Gray;
            this.inputLB_Start_Button_Input.OnColor = System.Drawing.Color.ForestGreen;
            this.inputLB_Start_Button_Input.Size = new System.Drawing.Size(150, 30);
            this.inputLB_Start_Button_Input.TabIndex = 109;
            // 
            // inputLB_Stop_Button_Input
            // 
            this.inputLB_Stop_Button_Input.InputLabelText = "Stop按鈕";
            this.inputLB_Stop_Button_Input.InputLabelTextAlign = System.Drawing.ContentAlignment.MiddleCenter;
            this.inputLB_Stop_Button_Input.Location = new System.Drawing.Point(8, 175);
            this.inputLB_Stop_Button_Input.Margin = new System.Windows.Forms.Padding(2, 2, 2, 2);
            this.inputLB_Stop_Button_Input.Name = "inputLB_Stop_Button_Input";
            this.inputLB_Stop_Button_Input.OffColor = System.Drawing.Color.Gray;
            this.inputLB_Stop_Button_Input.OnColor = System.Drawing.Color.ForestGreen;
            this.inputLB_Stop_Button_Input.Size = new System.Drawing.Size(150, 30);
            this.inputLB_Stop_Button_Input.TabIndex = 110;
            // 
            // inputLB_Reset_Button_Input
            // 
            this.inputLB_Reset_Button_Input.InputLabelText = "Reset按鈕";
            this.inputLB_Reset_Button_Input.InputLabelTextAlign = System.Drawing.ContentAlignment.MiddleCenter;
            this.inputLB_Reset_Button_Input.Location = new System.Drawing.Point(8, 209);
            this.inputLB_Reset_Button_Input.Margin = new System.Windows.Forms.Padding(2, 2, 2, 2);
            this.inputLB_Reset_Button_Input.Name = "inputLB_Reset_Button_Input";
            this.inputLB_Reset_Button_Input.OffColor = System.Drawing.Color.Gray;
            this.inputLB_Reset_Button_Input.OnColor = System.Drawing.Color.ForestGreen;
            this.inputLB_Reset_Button_Input.Size = new System.Drawing.Size(150, 30);
            this.inputLB_Reset_Button_Input.TabIndex = 116;
            // 
            // inputLB_Pause_Button_Input
            // 
            this.inputLB_Pause_Button_Input.InputLabelText = "Pause按鈕";
            this.inputLB_Pause_Button_Input.InputLabelTextAlign = System.Drawing.ContentAlignment.MiddleCenter;
            this.inputLB_Pause_Button_Input.Location = new System.Drawing.Point(8, 243);
            this.inputLB_Pause_Button_Input.Margin = new System.Windows.Forms.Padding(2, 2, 2, 2);
            this.inputLB_Pause_Button_Input.Name = "inputLB_Pause_Button_Input";
            this.inputLB_Pause_Button_Input.OffColor = System.Drawing.Color.Gray;
            this.inputLB_Pause_Button_Input.OnColor = System.Drawing.Color.ForestGreen;
            this.inputLB_Pause_Button_Input.Size = new System.Drawing.Size(150, 30);
            this.inputLB_Pause_Button_Input.TabIndex = 111;
            // 
            // UpperCV_groupBox
            // 
            this.UpperCV_groupBox.Controls.Add(this.inputLB_Upper_ColdplateCheck2_Sensor);
            this.UpperCV_groupBox.Controls.Add(this.inputLB_Upper_Vehicle_L_Sensor);
            this.UpperCV_groupBox.Controls.Add(this.inputLB_Upper_BufferStoper_Sensor);
            this.UpperCV_groupBox.Controls.Add(this.inputLB_Upper_ColdplateCheck1_Sensor);
            this.UpperCV_groupBox.Controls.Add(this.cylinderCTRL_UpperWorkspace_Up_2In2Out_Cylinder);
            this.UpperCV_groupBox.Controls.Add(this.cylinderCTRL_UpperWorkspace_Stop_2In2Out_Cylinder);
            this.UpperCV_groupBox.Controls.Add(this.cylinderCTRL_UpperBuffer_Stop_2In2Out_Cylinder);
            this.UpperCV_groupBox.Controls.Add(this.outputCB_Upper_Conveyor_FWD);
            this.UpperCV_groupBox.Controls.Add(this.inputLB_Upper_Out_Sensor);
            this.UpperCV_groupBox.Controls.Add(this.inputLB_Upper_Work_Sensor);
            this.UpperCV_groupBox.Controls.Add(this.inputLB_Upper_Buffer_Sensor);
            this.UpperCV_groupBox.Controls.Add(this.inputLB_Upper_Vehicle_R_Sensor);
            this.UpperCV_groupBox.Controls.Add(this.inputLB_Upper_In_Sensor);
            this.UpperCV_groupBox.Location = new System.Drawing.Point(327, 6);
            this.UpperCV_groupBox.Name = "UpperCV_groupBox";
            this.UpperCV_groupBox.Size = new System.Drawing.Size(330, 300);
            this.UpperCV_groupBox.TabIndex = 129;
            this.UpperCV_groupBox.TabStop = false;
            this.UpperCV_groupBox.Text = "上層-Conveyor";
            // 
            // inputLB_Upper_ColdplateCheck2_Sensor
            // 
            this.inputLB_Upper_ColdplateCheck2_Sensor.Font = new System.Drawing.Font("微軟正黑體", 12F, System.Drawing.FontStyle.Regular, System.Drawing.GraphicsUnit.Point, ((byte)(136)));
            this.inputLB_Upper_ColdplateCheck2_Sensor.InputLabelText = "ColdplateCheck2";
            this.inputLB_Upper_ColdplateCheck2_Sensor.InputLabelTextAlign = System.Drawing.ContentAlignment.MiddleCenter;
            this.inputLB_Upper_ColdplateCheck2_Sensor.Location = new System.Drawing.Point(170, 259);
            this.inputLB_Upper_ColdplateCheck2_Sensor.Margin = new System.Windows.Forms.Padding(2, 2, 2, 2);
            this.inputLB_Upper_ColdplateCheck2_Sensor.Name = "inputLB_Upper_ColdplateCheck2_Sensor";
            this.inputLB_Upper_ColdplateCheck2_Sensor.OffColor = System.Drawing.Color.Gray;
            this.inputLB_Upper_ColdplateCheck2_Sensor.OnColor = System.Drawing.Color.ForestGreen;
            this.inputLB_Upper_ColdplateCheck2_Sensor.Size = new System.Drawing.Size(150, 30);
            this.inputLB_Upper_ColdplateCheck2_Sensor.TabIndex = 115;
            this.inputLB_Upper_ColdplateCheck2_Sensor.Visible = false;
            // 
            // inputLB_Upper_Vehicle_L_Sensor
            // 
            this.inputLB_Upper_Vehicle_L_Sensor.InputLabelText = "上層載具到位_L";
            this.inputLB_Upper_Vehicle_L_Sensor.InputLabelTextAlign = System.Drawing.ContentAlignment.MiddleCenter;
            this.inputLB_Upper_Vehicle_L_Sensor.Location = new System.Drawing.Point(5, 225);
            this.inputLB_Upper_Vehicle_L_Sensor.Margin = new System.Windows.Forms.Padding(2, 2, 2, 2);
            this.inputLB_Upper_Vehicle_L_Sensor.Name = "inputLB_Upper_Vehicle_L_Sensor";
            this.inputLB_Upper_Vehicle_L_Sensor.OffColor = System.Drawing.Color.Gray;
            this.inputLB_Upper_Vehicle_L_Sensor.OnColor = System.Drawing.Color.ForestGreen;
            this.inputLB_Upper_Vehicle_L_Sensor.Size = new System.Drawing.Size(150, 30);
            this.inputLB_Upper_Vehicle_L_Sensor.TabIndex = 114;
            this.inputLB_Upper_Vehicle_L_Sensor.Visible = false;
            // 
            // inputLB_Upper_BufferStoper_Sensor
            // 
            this.inputLB_Upper_BufferStoper_Sensor.Font = new System.Drawing.Font("微軟正黑體", 12F, System.Drawing.FontStyle.Regular, System.Drawing.GraphicsUnit.Point, ((byte)(136)));
            this.inputLB_Upper_BufferStoper_Sensor.InputLabelText = "BufferStoper";
            this.inputLB_Upper_BufferStoper_Sensor.InputLabelTextAlign = System.Drawing.ContentAlignment.MiddleCenter;
            this.inputLB_Upper_BufferStoper_Sensor.Location = new System.Drawing.Point(5, 157);
            this.inputLB_Upper_BufferStoper_Sensor.Margin = new System.Windows.Forms.Padding(2, 2, 2, 2);
            this.inputLB_Upper_BufferStoper_Sensor.Name = "inputLB_Upper_BufferStoper_Sensor";
            this.inputLB_Upper_BufferStoper_Sensor.OffColor = System.Drawing.Color.Gray;
            this.inputLB_Upper_BufferStoper_Sensor.OnColor = System.Drawing.Color.ForestGreen;
            this.inputLB_Upper_BufferStoper_Sensor.Size = new System.Drawing.Size(150, 30);
            this.inputLB_Upper_BufferStoper_Sensor.TabIndex = 113;
            // 
            // inputLB_Upper_ColdplateCheck1_Sensor
            // 
            this.inputLB_Upper_ColdplateCheck1_Sensor.Font = new System.Drawing.Font("微軟正黑體", 12F, System.Drawing.FontStyle.Regular, System.Drawing.GraphicsUnit.Point, ((byte)(136)));
            this.inputLB_Upper_ColdplateCheck1_Sensor.InputLabelText = "ColdplateCheck1";
            this.inputLB_Upper_ColdplateCheck1_Sensor.InputLabelTextAlign = System.Drawing.ContentAlignment.MiddleCenter;
            this.inputLB_Upper_ColdplateCheck1_Sensor.Location = new System.Drawing.Point(5, 259);
            this.inputLB_Upper_ColdplateCheck1_Sensor.Margin = new System.Windows.Forms.Padding(2, 2, 2, 2);
            this.inputLB_Upper_ColdplateCheck1_Sensor.Name = "inputLB_Upper_ColdplateCheck1_Sensor";
            this.inputLB_Upper_ColdplateCheck1_Sensor.OffColor = System.Drawing.Color.Gray;
            this.inputLB_Upper_ColdplateCheck1_Sensor.OnColor = System.Drawing.Color.ForestGreen;
            this.inputLB_Upper_ColdplateCheck1_Sensor.Size = new System.Drawing.Size(150, 30);
            this.inputLB_Upper_ColdplateCheck1_Sensor.TabIndex = 112;
            this.inputLB_Upper_ColdplateCheck1_Sensor.Visible = false;
            // 
            // cylinderCTRL_UpperWorkspace_Up_2In2Out_Cylinder
            // 
            this.cylinderCTRL_UpperWorkspace_Up_2In2Out_Cylinder.CheckBoxInText = "上";
            this.cylinderCTRL_UpperWorkspace_Up_2In2Out_Cylinder.CheckBoxOutText = "下";
            this.cylinderCTRL_UpperWorkspace_Up_2In2Out_Cylinder.CheckBoxReleaseText = "Release";
            this.cylinderCTRL_UpperWorkspace_Up_2In2Out_Cylinder.CylinderDisplayText = "頂升汽缸_";
            this.cylinderCTRL_UpperWorkspace_Up_2In2Out_Cylinder.Location = new System.Drawing.Point(170, 191);
            this.cylinderCTRL_UpperWorkspace_Up_2In2Out_Cylinder.Margin = new System.Windows.Forms.Padding(2);
            this.cylinderCTRL_UpperWorkspace_Up_2In2Out_Cylinder.Name = "cylinderCTRL_UpperWorkspace_Up_2In2Out_Cylinder";
            this.cylinderCTRL_UpperWorkspace_Up_2In2Out_Cylinder.Size = new System.Drawing.Size(150, 64);
            this.cylinderCTRL_UpperWorkspace_Up_2In2Out_Cylinder.TabIndex = 111;
            // 
            // cylinderCTRL_UpperWorkspace_Stop_2In2Out_Cylinder
            // 
            this.cylinderCTRL_UpperWorkspace_Stop_2In2Out_Cylinder.CheckBoxInText = "上";
            this.cylinderCTRL_UpperWorkspace_Stop_2In2Out_Cylinder.CheckBoxOutText = "下";
            this.cylinderCTRL_UpperWorkspace_Stop_2In2Out_Cylinder.CheckBoxReleaseText = "Release";
            this.cylinderCTRL_UpperWorkspace_Stop_2In2Out_Cylinder.CylinderDisplayText = "Work止擋_";
            this.cylinderCTRL_UpperWorkspace_Stop_2In2Out_Cylinder.Location = new System.Drawing.Point(170, 123);
            this.cylinderCTRL_UpperWorkspace_Stop_2In2Out_Cylinder.Margin = new System.Windows.Forms.Padding(2);
            this.cylinderCTRL_UpperWorkspace_Stop_2In2Out_Cylinder.Name = "cylinderCTRL_UpperWorkspace_Stop_2In2Out_Cylinder";
            this.cylinderCTRL_UpperWorkspace_Stop_2In2Out_Cylinder.Size = new System.Drawing.Size(150, 64);
            this.cylinderCTRL_UpperWorkspace_Stop_2In2Out_Cylinder.TabIndex = 110;
            // 
            // cylinderCTRL_UpperBuffer_Stop_2In2Out_Cylinder
            // 
            this.cylinderCTRL_UpperBuffer_Stop_2In2Out_Cylinder.CheckBoxInText = "上";
            this.cylinderCTRL_UpperBuffer_Stop_2In2Out_Cylinder.CheckBoxOutText = "下";
            this.cylinderCTRL_UpperBuffer_Stop_2In2Out_Cylinder.CheckBoxReleaseText = "Release";
            this.cylinderCTRL_UpperBuffer_Stop_2In2Out_Cylinder.CylinderDisplayText = "Buffer止擋_";
            this.cylinderCTRL_UpperBuffer_Stop_2In2Out_Cylinder.Location = new System.Drawing.Point(170, 55);
            this.cylinderCTRL_UpperBuffer_Stop_2In2Out_Cylinder.Margin = new System.Windows.Forms.Padding(2);
            this.cylinderCTRL_UpperBuffer_Stop_2In2Out_Cylinder.Name = "cylinderCTRL_UpperBuffer_Stop_2In2Out_Cylinder";
            this.cylinderCTRL_UpperBuffer_Stop_2In2Out_Cylinder.Size = new System.Drawing.Size(150, 64);
            this.cylinderCTRL_UpperBuffer_Stop_2In2Out_Cylinder.TabIndex = 110;
            // 
            // outputCB_Upper_Conveyor_FWD
            // 
            this.outputCB_Upper_Conveyor_FWD.Location = new System.Drawing.Point(170, 21);
            this.outputCB_Upper_Conveyor_FWD.Margin = new System.Windows.Forms.Padding(2);
            this.outputCB_Upper_Conveyor_FWD.Name = "outputCB_Upper_Conveyor_FWD";
            this.outputCB_Upper_Conveyor_FWD.OutputCheckBoxOffText = "OFF";
            this.outputCB_Upper_Conveyor_FWD.OutputCheckBoxOnText = "ON";
            this.outputCB_Upper_Conveyor_FWD.OutputCheckBoxText = "上層CV正轉";
            this.outputCB_Upper_Conveyor_FWD.OutputCheckBoxTextAlign = System.Drawing.ContentAlignment.MiddleCenter;
            this.outputCB_Upper_Conveyor_FWD.Size = new System.Drawing.Size(150, 30);
            this.outputCB_Upper_Conveyor_FWD.TabIndex = 110;
            // 
            // inputLB_Upper_Out_Sensor
            // 
            this.inputLB_Upper_Out_Sensor.InputLabelText = "上層CV_Out";
            this.inputLB_Upper_Out_Sensor.InputLabelTextAlign = System.Drawing.ContentAlignment.MiddleCenter;
            this.inputLB_Upper_Out_Sensor.Location = new System.Drawing.Point(5, 123);
            this.inputLB_Upper_Out_Sensor.Margin = new System.Windows.Forms.Padding(2, 2, 2, 2);
            this.inputLB_Upper_Out_Sensor.Name = "inputLB_Upper_Out_Sensor";
            this.inputLB_Upper_Out_Sensor.OffColor = System.Drawing.Color.Gray;
            this.inputLB_Upper_Out_Sensor.OnColor = System.Drawing.Color.ForestGreen;
            this.inputLB_Upper_Out_Sensor.Size = new System.Drawing.Size(150, 30);
            this.inputLB_Upper_Out_Sensor.TabIndex = 3;
            // 
            // inputLB_Upper_Work_Sensor
            // 
            this.inputLB_Upper_Work_Sensor.InputLabelText = "上層CV_Work";
            this.inputLB_Upper_Work_Sensor.InputLabelTextAlign = System.Drawing.ContentAlignment.MiddleCenter;
            this.inputLB_Upper_Work_Sensor.Location = new System.Drawing.Point(5, 89);
            this.inputLB_Upper_Work_Sensor.Margin = new System.Windows.Forms.Padding(2, 2, 2, 2);
            this.inputLB_Upper_Work_Sensor.Name = "inputLB_Upper_Work_Sensor";
            this.inputLB_Upper_Work_Sensor.OffColor = System.Drawing.Color.Gray;
            this.inputLB_Upper_Work_Sensor.OnColor = System.Drawing.Color.ForestGreen;
            this.inputLB_Upper_Work_Sensor.Size = new System.Drawing.Size(150, 30);
            this.inputLB_Upper_Work_Sensor.TabIndex = 2;
            // 
            // inputLB_Upper_Buffer_Sensor
            // 
            this.inputLB_Upper_Buffer_Sensor.InputLabelText = "上層CV_Buffer";
            this.inputLB_Upper_Buffer_Sensor.InputLabelTextAlign = System.Drawing.ContentAlignment.MiddleCenter;
            this.inputLB_Upper_Buffer_Sensor.Location = new System.Drawing.Point(5, 55);
            this.inputLB_Upper_Buffer_Sensor.Margin = new System.Windows.Forms.Padding(2, 2, 2, 2);
            this.inputLB_Upper_Buffer_Sensor.Name = "inputLB_Upper_Buffer_Sensor";
            this.inputLB_Upper_Buffer_Sensor.OffColor = System.Drawing.Color.Gray;
            this.inputLB_Upper_Buffer_Sensor.OnColor = System.Drawing.Color.ForestGreen;
            this.inputLB_Upper_Buffer_Sensor.Size = new System.Drawing.Size(150, 30);
            this.inputLB_Upper_Buffer_Sensor.TabIndex = 1;
            // 
            // inputLB_Upper_Vehicle_R_Sensor
            // 
            this.inputLB_Upper_Vehicle_R_Sensor.InputLabelText = "上層載具到位_R";
            this.inputLB_Upper_Vehicle_R_Sensor.InputLabelTextAlign = System.Drawing.ContentAlignment.MiddleCenter;
            this.inputLB_Upper_Vehicle_R_Sensor.Location = new System.Drawing.Point(5, 191);
            this.inputLB_Upper_Vehicle_R_Sensor.Margin = new System.Windows.Forms.Padding(2, 2, 2, 2);
            this.inputLB_Upper_Vehicle_R_Sensor.Name = "inputLB_Upper_Vehicle_R_Sensor";
            this.inputLB_Upper_Vehicle_R_Sensor.OffColor = System.Drawing.Color.Gray;
            this.inputLB_Upper_Vehicle_R_Sensor.OnColor = System.Drawing.Color.ForestGreen;
            this.inputLB_Upper_Vehicle_R_Sensor.Size = new System.Drawing.Size(150, 30);
            this.inputLB_Upper_Vehicle_R_Sensor.TabIndex = 2;
            this.inputLB_Upper_Vehicle_R_Sensor.Visible = false;
            // 
            // inputLB_Upper_In_Sensor
            // 
            this.inputLB_Upper_In_Sensor.InputLabelText = "上層CV_In";
            this.inputLB_Upper_In_Sensor.InputLabelTextAlign = System.Drawing.ContentAlignment.MiddleCenter;
            this.inputLB_Upper_In_Sensor.Location = new System.Drawing.Point(5, 21);
            this.inputLB_Upper_In_Sensor.Margin = new System.Windows.Forms.Padding(2, 2, 2, 2);
            this.inputLB_Upper_In_Sensor.Name = "inputLB_Upper_In_Sensor";
            this.inputLB_Upper_In_Sensor.OffColor = System.Drawing.Color.Gray;
            this.inputLB_Upper_In_Sensor.OnColor = System.Drawing.Color.ForestGreen;
            this.inputLB_Upper_In_Sensor.Size = new System.Drawing.Size(150, 30);
            this.inputLB_Upper_In_Sensor.TabIndex = 0;
            // 
            // LowerCV_groupBox
            // 
            this.LowerCV_groupBox.Controls.Add(this.outputCB_Lower_Conveyor_FWD);
            this.LowerCV_groupBox.Controls.Add(this.inputLB_Lower_Out_Sensor);
            this.LowerCV_groupBox.Controls.Add(this.inputLB_Lower_In_Sensor);
            this.LowerCV_groupBox.Location = new System.Drawing.Point(663, 6);
            this.LowerCV_groupBox.Name = "LowerCV_groupBox";
            this.LowerCV_groupBox.Size = new System.Drawing.Size(330, 160);
            this.LowerCV_groupBox.TabIndex = 130;
            this.LowerCV_groupBox.TabStop = false;
            this.LowerCV_groupBox.Text = "下層-Conveyor";
            // 
            // outputCB_Lower_Conveyor_FWD
            // 
            this.outputCB_Lower_Conveyor_FWD.Location = new System.Drawing.Point(170, 21);
            this.outputCB_Lower_Conveyor_FWD.Margin = new System.Windows.Forms.Padding(2);
            this.outputCB_Lower_Conveyor_FWD.Name = "outputCB_Lower_Conveyor_FWD";
            this.outputCB_Lower_Conveyor_FWD.OutputCheckBoxOffText = "OFF";
            this.outputCB_Lower_Conveyor_FWD.OutputCheckBoxOnText = "ON";
            this.outputCB_Lower_Conveyor_FWD.OutputCheckBoxText = "下層CV正轉";
            this.outputCB_Lower_Conveyor_FWD.OutputCheckBoxTextAlign = System.Drawing.ContentAlignment.MiddleCenter;
            this.outputCB_Lower_Conveyor_FWD.Size = new System.Drawing.Size(150, 30);
            this.outputCB_Lower_Conveyor_FWD.TabIndex = 110;
            // 
            // inputLB_Lower_Out_Sensor
            // 
            this.inputLB_Lower_Out_Sensor.InputLabelText = "下層CV_Out";
            this.inputLB_Lower_Out_Sensor.InputLabelTextAlign = System.Drawing.ContentAlignment.MiddleCenter;
            this.inputLB_Lower_Out_Sensor.Location = new System.Drawing.Point(5, 55);
            this.inputLB_Lower_Out_Sensor.Margin = new System.Windows.Forms.Padding(2, 2, 2, 2);
            this.inputLB_Lower_Out_Sensor.Name = "inputLB_Lower_Out_Sensor";
            this.inputLB_Lower_Out_Sensor.OffColor = System.Drawing.Color.Gray;
            this.inputLB_Lower_Out_Sensor.OnColor = System.Drawing.Color.ForestGreen;
            this.inputLB_Lower_Out_Sensor.Size = new System.Drawing.Size(150, 30);
            this.inputLB_Lower_Out_Sensor.TabIndex = 3;
            // 
            // inputLB_Lower_In_Sensor
            // 
            this.inputLB_Lower_In_Sensor.InputLabelText = "下層CV_In";
            this.inputLB_Lower_In_Sensor.InputLabelTextAlign = System.Drawing.ContentAlignment.MiddleCenter;
            this.inputLB_Lower_In_Sensor.Location = new System.Drawing.Point(5, 21);
            this.inputLB_Lower_In_Sensor.Margin = new System.Windows.Forms.Padding(2, 2, 2, 2);
            this.inputLB_Lower_In_Sensor.Name = "inputLB_Lower_In_Sensor";
            this.inputLB_Lower_In_Sensor.OffColor = System.Drawing.Color.Gray;
            this.inputLB_Lower_In_Sensor.OnColor = System.Drawing.Color.ForestGreen;
            this.inputLB_Lower_In_Sensor.Size = new System.Drawing.Size(150, 30);
            this.inputLB_Lower_In_Sensor.TabIndex = 0;
            // 
            // PCBFeeder_groupBox
            // 
            this.PCBFeeder_groupBox.Controls.Add(this.outputCB_PCBFeeder_HandShake_Ready_Out);
            this.PCBFeeder_groupBox.Controls.Add(this.outputCB_PCBFeeder_HandShake_Chang_Out);
            this.PCBFeeder_groupBox.Controls.Add(this.outputCB_PCBFeeder_HandShake_Space_Out);
            this.PCBFeeder_groupBox.Controls.Add(this.inputLB_PCBFeeder_HandShake_Ready_In);
            this.PCBFeeder_groupBox.Controls.Add(this.inputLB_PCBFeeder_HandShake_Space_In);
            this.PCBFeeder_groupBox.Controls.Add(this.inputLB_PCBFeeder_HandShake_WaitChang_In);
            this.PCBFeeder_groupBox.Location = new System.Drawing.Point(663, 172);
            this.PCBFeeder_groupBox.Name = "PCBFeeder_groupBox";
            this.PCBFeeder_groupBox.Size = new System.Drawing.Size(330, 130);
            this.PCBFeeder_groupBox.TabIndex = 113;
            this.PCBFeeder_groupBox.TabStop = false;
            this.PCBFeeder_groupBox.Text = "PCB供料機交握";
            // 
            // outputCB_PCBFeeder_HandShake_Ready_Out
            // 
            this.outputCB_PCBFeeder_HandShake_Ready_Out.Location = new System.Drawing.Point(171, 21);
            this.outputCB_PCBFeeder_HandShake_Ready_Out.Margin = new System.Windows.Forms.Padding(2);
            this.outputCB_PCBFeeder_HandShake_Ready_Out.Name = "outputCB_PCBFeeder_HandShake_Ready_Out";
            this.outputCB_PCBFeeder_HandShake_Ready_Out.OutputCheckBoxOffText = "OFF";
            this.outputCB_PCBFeeder_HandShake_Ready_Out.OutputCheckBoxOnText = "ON";
            this.outputCB_PCBFeeder_HandShake_Ready_Out.OutputCheckBoxText = "To供料機_準備";
            this.outputCB_PCBFeeder_HandShake_Ready_Out.OutputCheckBoxTextAlign = System.Drawing.ContentAlignment.MiddleCenter;
            this.outputCB_PCBFeeder_HandShake_Ready_Out.Size = new System.Drawing.Size(150, 30);
            this.outputCB_PCBFeeder_HandShake_Ready_Out.TabIndex = 110;
            // 
            // outputCB_PCBFeeder_HandShake_Chang_Out
            // 
            this.outputCB_PCBFeeder_HandShake_Chang_Out.Location = new System.Drawing.Point(170, 55);
            this.outputCB_PCBFeeder_HandShake_Chang_Out.Margin = new System.Windows.Forms.Padding(2);
            this.outputCB_PCBFeeder_HandShake_Chang_Out.Name = "outputCB_PCBFeeder_HandShake_Chang_Out";
            this.outputCB_PCBFeeder_HandShake_Chang_Out.OutputCheckBoxOffText = "OFF";
            this.outputCB_PCBFeeder_HandShake_Chang_Out.OutputCheckBoxOnText = "ON";
            this.outputCB_PCBFeeder_HandShake_Chang_Out.OutputCheckBoxText = "To供料機_換盤";
            this.outputCB_PCBFeeder_HandShake_Chang_Out.OutputCheckBoxTextAlign = System.Drawing.ContentAlignment.MiddleCenter;
            this.outputCB_PCBFeeder_HandShake_Chang_Out.Size = new System.Drawing.Size(150, 30);
            this.outputCB_PCBFeeder_HandShake_Chang_Out.TabIndex = 110;
            // 
            // outputCB_PCBFeeder_HandShake_Space_Out
            // 
            this.outputCB_PCBFeeder_HandShake_Space_Out.Location = new System.Drawing.Point(170, 89);
            this.outputCB_PCBFeeder_HandShake_Space_Out.Margin = new System.Windows.Forms.Padding(2);
            this.outputCB_PCBFeeder_HandShake_Space_Out.Name = "outputCB_PCBFeeder_HandShake_Space_Out";
            this.outputCB_PCBFeeder_HandShake_Space_Out.OutputCheckBoxOffText = "OFF";
            this.outputCB_PCBFeeder_HandShake_Space_Out.OutputCheckBoxOnText = "ON";
            this.outputCB_PCBFeeder_HandShake_Space_Out.OutputCheckBoxText = "To供料機_預留";
            this.outputCB_PCBFeeder_HandShake_Space_Out.OutputCheckBoxTextAlign = System.Drawing.ContentAlignment.MiddleCenter;
            this.outputCB_PCBFeeder_HandShake_Space_Out.Size = new System.Drawing.Size(150, 30);
            this.outputCB_PCBFeeder_HandShake_Space_Out.TabIndex = 110;
            // 
            // inputLB_PCBFeeder_HandShake_Ready_In
            // 
            this.inputLB_PCBFeeder_HandShake_Ready_In.InputLabelText = "供料機_準備OK";
            this.inputLB_PCBFeeder_HandShake_Ready_In.InputLabelTextAlign = System.Drawing.ContentAlignment.MiddleCenter;
            this.inputLB_PCBFeeder_HandShake_Ready_In.Location = new System.Drawing.Point(5, 21);
            this.inputLB_PCBFeeder_HandShake_Ready_In.Margin = new System.Windows.Forms.Padding(2, 2, 2, 2);
            this.inputLB_PCBFeeder_HandShake_Ready_In.Name = "inputLB_PCBFeeder_HandShake_Ready_In";
            this.inputLB_PCBFeeder_HandShake_Ready_In.OffColor = System.Drawing.Color.Gray;
            this.inputLB_PCBFeeder_HandShake_Ready_In.OnColor = System.Drawing.Color.ForestGreen;
            this.inputLB_PCBFeeder_HandShake_Ready_In.Size = new System.Drawing.Size(150, 30);
            this.inputLB_PCBFeeder_HandShake_Ready_In.TabIndex = 2;
            // 
            // inputLB_PCBFeeder_HandShake_Space_In
            // 
            this.inputLB_PCBFeeder_HandShake_Space_In.InputLabelText = "供料機_預留";
            this.inputLB_PCBFeeder_HandShake_Space_In.InputLabelTextAlign = System.Drawing.ContentAlignment.MiddleCenter;
            this.inputLB_PCBFeeder_HandShake_Space_In.Location = new System.Drawing.Point(5, 89);
            this.inputLB_PCBFeeder_HandShake_Space_In.Margin = new System.Windows.Forms.Padding(2, 2, 2, 2);
            this.inputLB_PCBFeeder_HandShake_Space_In.Name = "inputLB_PCBFeeder_HandShake_Space_In";
            this.inputLB_PCBFeeder_HandShake_Space_In.OffColor = System.Drawing.Color.Gray;
            this.inputLB_PCBFeeder_HandShake_Space_In.OnColor = System.Drawing.Color.ForestGreen;
            this.inputLB_PCBFeeder_HandShake_Space_In.Size = new System.Drawing.Size(150, 30);
            this.inputLB_PCBFeeder_HandShake_Space_In.TabIndex = 1;
            // 
            // inputLB_PCBFeeder_HandShake_WaitChang_In
            // 
            this.inputLB_PCBFeeder_HandShake_WaitChang_In.InputLabelText = "供料機_等待";
            this.inputLB_PCBFeeder_HandShake_WaitChang_In.InputLabelTextAlign = System.Drawing.ContentAlignment.MiddleCenter;
            this.inputLB_PCBFeeder_HandShake_WaitChang_In.Location = new System.Drawing.Point(5, 55);
            this.inputLB_PCBFeeder_HandShake_WaitChang_In.Margin = new System.Windows.Forms.Padding(2, 2, 2, 2);
            this.inputLB_PCBFeeder_HandShake_WaitChang_In.Name = "inputLB_PCBFeeder_HandShake_WaitChang_In";
            this.inputLB_PCBFeeder_HandShake_WaitChang_In.OffColor = System.Drawing.Color.Gray;
            this.inputLB_PCBFeeder_HandShake_WaitChang_In.OnColor = System.Drawing.Color.ForestGreen;
            this.inputLB_PCBFeeder_HandShake_WaitChang_In.Size = new System.Drawing.Size(150, 30);
            this.inputLB_PCBFeeder_HandShake_WaitChang_In.TabIndex = 0;
            // 
            // CableFeeder_groupBox
            // 
            this.CableFeeder_groupBox.Controls.Add(this.label4);
            this.CableFeeder_groupBox.Controls.Add(this.btn_ZAxisMove);
            this.CableFeeder_groupBox.Controls.Add(this.cb_MagazineLevel);
            this.CableFeeder_groupBox.Controls.Add(this.cylinderCTRL_CableFeeder_Lock_2In2Out_Cylinder);
            this.CableFeeder_groupBox.Controls.Add(this.cylinderCTRL_CableFeeder_Clamp_2In2Out_Cylinder);
            this.CableFeeder_groupBox.Controls.Add(this.cylinderCTRL_CableFeeder_Push_2In2Out_Cylinder);
            this.CableFeeder_groupBox.Controls.Add(this.cylinderCTRL_CableFeeder_Move_2In2Out_Cylinder);
            this.CableFeeder_groupBox.Controls.Add(this.inputLB_CableFeeder_Magazine_Right);
            this.CableFeeder_groupBox.Controls.Add(this.inputLB_CableFeeder_Magazine_Left);
            this.CableFeeder_groupBox.Controls.Add(this.inputLB_CableFeeder_TrayIn_Sensor);
            this.CableFeeder_groupBox.Controls.Add(this.inputLB_CableFeeder_Tray_Sensor);
            this.CableFeeder_groupBox.Location = new System.Drawing.Point(327, 312);
            this.CableFeeder_groupBox.Name = "CableFeeder_groupBox";
            this.CableFeeder_groupBox.Size = new System.Drawing.Size(330, 344);
            this.CableFeeder_groupBox.TabIndex = 131;
            this.CableFeeder_groupBox.TabStop = false;
            this.CableFeeder_groupBox.Text = "Cable供料機";
            // 
            // label4
            // 
            this.label4.AutoSize = true;
            this.label4.Font = new System.Drawing.Font("微軟正黑體", 12F, System.Drawing.FontStyle.Bold, System.Drawing.GraphicsUnit.Point, ((byte)(136)));
            this.label4.Location = new System.Drawing.Point(36, 303);
            this.label4.Name = "label4";
            this.label4.Size = new System.Drawing.Size(128, 21);
            this.label4.TabIndex = 135;
            this.label4.Text = "MegazineFloor:";
            // 
            // btn_ZAxisMove
            // 
            this.btn_ZAxisMove.Location = new System.Drawing.Point(245, 300);
            this.btn_ZAxisMove.Name = "btn_ZAxisMove";
            this.btn_ZAxisMove.Size = new System.Drawing.Size(75, 30);
            this.btn_ZAxisMove.TabIndex = 8;
            this.btn_ZAxisMove.Text = "Move";
            this.btn_ZAxisMove.UseVisualStyleBackColor = true;
            this.btn_ZAxisMove.Click += new System.EventHandler(this.btn_ZAxisMove_Click);
            // 
            // cb_MagazineLevel
            // 
            this.cb_MagazineLevel.AutoCompleteCustomSource.AddRange(new string[] {
            "1",
            "2",
            "3",
            "4",
            "5",
            "6",
            "7",
            "8",
            "9",
            "10",
            "11",
            "12"});
            this.cb_MagazineLevel.Font = new System.Drawing.Font("微軟正黑體", 12F, System.Drawing.FontStyle.Regular, System.Drawing.GraphicsUnit.Point, ((byte)(136)));
            this.cb_MagazineLevel.FormattingEnabled = true;
            this.cb_MagazineLevel.Items.AddRange(new object[] {
            "1",
            "2",
            "3",
            "4",
            "5",
            "6",
            "7",
            "8",
            "9",
            "10",
            "11",
            "12"});
            this.cb_MagazineLevel.Location = new System.Drawing.Point(170, 300);
            this.cb_MagazineLevel.Name = "cb_MagazineLevel";
            this.cb_MagazineLevel.Size = new System.Drawing.Size(69, 28);
            this.cb_MagazineLevel.TabIndex = 134;
            this.cb_MagazineLevel.Text = "1";
            // 
            // cylinderCTRL_CableFeeder_Lock_2In2Out_Cylinder
            // 
            this.cylinderCTRL_CableFeeder_Lock_2In2Out_Cylinder.CheckBoxInText = "開";
            this.cylinderCTRL_CableFeeder_Lock_2In2Out_Cylinder.CheckBoxOutText = "夾";
            this.cylinderCTRL_CableFeeder_Lock_2In2Out_Cylinder.CheckBoxReleaseText = "Release";
            this.cylinderCTRL_CableFeeder_Lock_2In2Out_Cylinder.CylinderDisplayText = "固定汽缸_";
            this.cylinderCTRL_CableFeeder_Lock_2In2Out_Cylinder.Location = new System.Drawing.Point(170, 225);
            this.cylinderCTRL_CableFeeder_Lock_2In2Out_Cylinder.Margin = new System.Windows.Forms.Padding(2);
            this.cylinderCTRL_CableFeeder_Lock_2In2Out_Cylinder.Name = "cylinderCTRL_CableFeeder_Lock_2In2Out_Cylinder";
            this.cylinderCTRL_CableFeeder_Lock_2In2Out_Cylinder.Size = new System.Drawing.Size(150, 64);
            this.cylinderCTRL_CableFeeder_Lock_2In2Out_Cylinder.TabIndex = 111;
            // 
            // cylinderCTRL_CableFeeder_Clamp_2In2Out_Cylinder
            // 
            this.cylinderCTRL_CableFeeder_Clamp_2In2Out_Cylinder.CheckBoxInText = "開";
            this.cylinderCTRL_CableFeeder_Clamp_2In2Out_Cylinder.CheckBoxOutText = "夾";
            this.cylinderCTRL_CableFeeder_Clamp_2In2Out_Cylinder.CheckBoxReleaseText = "Release";
            this.cylinderCTRL_CableFeeder_Clamp_2In2Out_Cylinder.CylinderDisplayText = "夾盤汽缸_";
            this.cylinderCTRL_CableFeeder_Clamp_2In2Out_Cylinder.Location = new System.Drawing.Point(170, 157);
            this.cylinderCTRL_CableFeeder_Clamp_2In2Out_Cylinder.Margin = new System.Windows.Forms.Padding(2);
            this.cylinderCTRL_CableFeeder_Clamp_2In2Out_Cylinder.Name = "cylinderCTRL_CableFeeder_Clamp_2In2Out_Cylinder";
            this.cylinderCTRL_CableFeeder_Clamp_2In2Out_Cylinder.Size = new System.Drawing.Size(150, 64);
            this.cylinderCTRL_CableFeeder_Clamp_2In2Out_Cylinder.TabIndex = 111;
            // 
            // cylinderCTRL_CableFeeder_Push_2In2Out_Cylinder
            // 
            this.cylinderCTRL_CableFeeder_Push_2In2Out_Cylinder.CheckBoxInText = "回";
            this.cylinderCTRL_CableFeeder_Push_2In2Out_Cylinder.CheckBoxOutText = "出";
            this.cylinderCTRL_CableFeeder_Push_2In2Out_Cylinder.CheckBoxReleaseText = "Release";
            this.cylinderCTRL_CableFeeder_Push_2In2Out_Cylinder.CylinderDisplayText = "前後推桿_";
            this.cylinderCTRL_CableFeeder_Push_2In2Out_Cylinder.Location = new System.Drawing.Point(170, 89);
            this.cylinderCTRL_CableFeeder_Push_2In2Out_Cylinder.Margin = new System.Windows.Forms.Padding(2);
            this.cylinderCTRL_CableFeeder_Push_2In2Out_Cylinder.Name = "cylinderCTRL_CableFeeder_Push_2In2Out_Cylinder";
            this.cylinderCTRL_CableFeeder_Push_2In2Out_Cylinder.Size = new System.Drawing.Size(150, 64);
            this.cylinderCTRL_CableFeeder_Push_2In2Out_Cylinder.TabIndex = 110;
            // 
            // cylinderCTRL_CableFeeder_Move_2In2Out_Cylinder
            // 
            this.cylinderCTRL_CableFeeder_Move_2In2Out_Cylinder.CheckBoxInText = "右";
            this.cylinderCTRL_CableFeeder_Move_2In2Out_Cylinder.CheckBoxOutText = "左";
            this.cylinderCTRL_CableFeeder_Move_2In2Out_Cylinder.CheckBoxReleaseText = "Release";
            this.cylinderCTRL_CableFeeder_Move_2In2Out_Cylinder.CylinderDisplayText = "供料倉橫移_";
            this.cylinderCTRL_CableFeeder_Move_2In2Out_Cylinder.Location = new System.Drawing.Point(170, 21);
            this.cylinderCTRL_CableFeeder_Move_2In2Out_Cylinder.Margin = new System.Windows.Forms.Padding(2);
            this.cylinderCTRL_CableFeeder_Move_2In2Out_Cylinder.Name = "cylinderCTRL_CableFeeder_Move_2In2Out_Cylinder";
            this.cylinderCTRL_CableFeeder_Move_2In2Out_Cylinder.Size = new System.Drawing.Size(150, 64);
            this.cylinderCTRL_CableFeeder_Move_2In2Out_Cylinder.TabIndex = 110;
            // 
            // inputLB_CableFeeder_Magazine_Right
            // 
            this.inputLB_CableFeeder_Magazine_Right.InputLabelText = "Magazine_Right";
            this.inputLB_CableFeeder_Magazine_Right.InputLabelTextAlign = System.Drawing.ContentAlignment.MiddleCenter;
            this.inputLB_CableFeeder_Magazine_Right.Location = new System.Drawing.Point(5, 123);
            this.inputLB_CableFeeder_Magazine_Right.Margin = new System.Windows.Forms.Padding(2, 2, 2, 2);
            this.inputLB_CableFeeder_Magazine_Right.Name = "inputLB_CableFeeder_Magazine_Right";
            this.inputLB_CableFeeder_Magazine_Right.OffColor = System.Drawing.Color.Gray;
            this.inputLB_CableFeeder_Magazine_Right.OnColor = System.Drawing.Color.ForestGreen;
            this.inputLB_CableFeeder_Magazine_Right.Size = new System.Drawing.Size(150, 30);
            this.inputLB_CableFeeder_Magazine_Right.TabIndex = 3;
            // 
            // inputLB_CableFeeder_Magazine_Left
            // 
            this.inputLB_CableFeeder_Magazine_Left.InputLabelText = "Magazine_Left";
            this.inputLB_CableFeeder_Magazine_Left.InputLabelTextAlign = System.Drawing.ContentAlignment.MiddleCenter;
            this.inputLB_CableFeeder_Magazine_Left.Location = new System.Drawing.Point(5, 89);
            this.inputLB_CableFeeder_Magazine_Left.Margin = new System.Windows.Forms.Padding(2, 2, 2, 2);
            this.inputLB_CableFeeder_Magazine_Left.Name = "inputLB_CableFeeder_Magazine_Left";
            this.inputLB_CableFeeder_Magazine_Left.OffColor = System.Drawing.Color.Gray;
            this.inputLB_CableFeeder_Magazine_Left.OnColor = System.Drawing.Color.ForestGreen;
            this.inputLB_CableFeeder_Magazine_Left.Size = new System.Drawing.Size(150, 30);
            this.inputLB_CableFeeder_Magazine_Left.TabIndex = 2;
            // 
            // inputLB_CableFeeder_TrayIn_Sensor
            // 
            this.inputLB_CableFeeder_TrayIn_Sensor.InputLabelText = "CableTray_斷頭";
            this.inputLB_CableFeeder_TrayIn_Sensor.InputLabelTextAlign = System.Drawing.ContentAlignment.MiddleCenter;
            this.inputLB_CableFeeder_TrayIn_Sensor.Location = new System.Drawing.Point(5, 55);
            this.inputLB_CableFeeder_TrayIn_Sensor.Margin = new System.Windows.Forms.Padding(2, 2, 2, 2);
            this.inputLB_CableFeeder_TrayIn_Sensor.Name = "inputLB_CableFeeder_TrayIn_Sensor";
            this.inputLB_CableFeeder_TrayIn_Sensor.OffColor = System.Drawing.Color.Gray;
            this.inputLB_CableFeeder_TrayIn_Sensor.OnColor = System.Drawing.Color.ForestGreen;
            this.inputLB_CableFeeder_TrayIn_Sensor.Size = new System.Drawing.Size(150, 30);
            this.inputLB_CableFeeder_TrayIn_Sensor.TabIndex = 1;
            // 
            // inputLB_CableFeeder_Tray_Sensor
            // 
            this.inputLB_CableFeeder_Tray_Sensor.InputLabelText = "CableTray_到位";
            this.inputLB_CableFeeder_Tray_Sensor.InputLabelTextAlign = System.Drawing.ContentAlignment.MiddleCenter;
            this.inputLB_CableFeeder_Tray_Sensor.Location = new System.Drawing.Point(5, 21);
            this.inputLB_CableFeeder_Tray_Sensor.Margin = new System.Windows.Forms.Padding(2, 2, 2, 2);
            this.inputLB_CableFeeder_Tray_Sensor.Name = "inputLB_CableFeeder_Tray_Sensor";
            this.inputLB_CableFeeder_Tray_Sensor.OffColor = System.Drawing.Color.Gray;
            this.inputLB_CableFeeder_Tray_Sensor.OnColor = System.Drawing.Color.ForestGreen;
            this.inputLB_CableFeeder_Tray_Sensor.Size = new System.Drawing.Size(150, 30);
            this.inputLB_CableFeeder_Tray_Sensor.TabIndex = 0;
            // 
            // RobotA_groupBox
            // 
            this.RobotA_groupBox.Controls.Add(this.cylinderCTRL_RobotA_Gripper_2In2Out_Cylinder);
            this.RobotA_groupBox.Controls.Add(this.inputLB_RobotA_Hight_Sensor);
            this.RobotA_groupBox.Location = new System.Drawing.Point(663, 312);
            this.RobotA_groupBox.Name = "RobotA_groupBox";
            this.RobotA_groupBox.Size = new System.Drawing.Size(160, 130);
            this.RobotA_groupBox.TabIndex = 132;
            this.RobotA_groupBox.TabStop = false;
            this.RobotA_groupBox.Text = "RobotA";
            // 
            // cylinderCTRL_RobotA_Gripper_2In2Out_Cylinder
            // 
            this.cylinderCTRL_RobotA_Gripper_2In2Out_Cylinder.CheckBoxInText = "開";
            this.cylinderCTRL_RobotA_Gripper_2In2Out_Cylinder.CheckBoxOutText = "夾";
            this.cylinderCTRL_RobotA_Gripper_2In2Out_Cylinder.CheckBoxReleaseText = "Release";
            this.cylinderCTRL_RobotA_Gripper_2In2Out_Cylinder.CylinderDisplayText = "RobotA夾爪_";
            this.cylinderCTRL_RobotA_Gripper_2In2Out_Cylinder.Location = new System.Drawing.Point(5, 55);
            this.cylinderCTRL_RobotA_Gripper_2In2Out_Cylinder.Margin = new System.Windows.Forms.Padding(2);
            this.cylinderCTRL_RobotA_Gripper_2In2Out_Cylinder.Name = "cylinderCTRL_RobotA_Gripper_2In2Out_Cylinder";
            this.cylinderCTRL_RobotA_Gripper_2In2Out_Cylinder.Size = new System.Drawing.Size(150, 64);
            this.cylinderCTRL_RobotA_Gripper_2In2Out_Cylinder.TabIndex = 110;
            // 
            // inputLB_RobotA_Hight_Sensor
            // 
            this.inputLB_RobotA_Hight_Sensor.InputLabelText = "測高Sensor";
            this.inputLB_RobotA_Hight_Sensor.InputLabelTextAlign = System.Drawing.ContentAlignment.MiddleCenter;
            this.inputLB_RobotA_Hight_Sensor.Location = new System.Drawing.Point(5, 21);
            this.inputLB_RobotA_Hight_Sensor.Margin = new System.Windows.Forms.Padding(2, 2, 2, 2);
            this.inputLB_RobotA_Hight_Sensor.Name = "inputLB_RobotA_Hight_Sensor";
            this.inputLB_RobotA_Hight_Sensor.OffColor = System.Drawing.Color.Gray;
            this.inputLB_RobotA_Hight_Sensor.OnColor = System.Drawing.Color.ForestGreen;
            this.inputLB_RobotA_Hight_Sensor.Size = new System.Drawing.Size(150, 30);
            this.inputLB_RobotA_Hight_Sensor.TabIndex = 0;
            // 
            // RobotB_groupBox
            // 
            this.RobotB_groupBox.Controls.Add(this.nozzleCTRL_RobotB_2In2Out_Nozzle);
            this.RobotB_groupBox.Controls.Add(this.cylinderCTRL_RobotB_PushCable_2In2Out_Cylinder);
            this.RobotB_groupBox.Location = new System.Drawing.Point(829, 312);
            this.RobotB_groupBox.Name = "RobotB_groupBox";
            this.RobotB_groupBox.Size = new System.Drawing.Size(160, 160);
            this.RobotB_groupBox.TabIndex = 133;
            this.RobotB_groupBox.TabStop = false;
            this.RobotB_groupBox.Text = "RobotB";
            // 
            // nozzleCTRL_RobotB_2In2Out_Nozzle
            // 
            this.nozzleCTRL_RobotB_2In2Out_Nozzle.BreakVacuumText = "破";
            this.nozzleCTRL_RobotB_2In2Out_Nozzle.Location = new System.Drawing.Point(5, 89);
            this.nozzleCTRL_RobotB_2In2Out_Nozzle.Margin = new System.Windows.Forms.Padding(2);
            this.nozzleCTRL_RobotB_2In2Out_Nozzle.Name = "nozzleCTRL_RobotB_2In2Out_Nozzle";
            this.nozzleCTRL_RobotB_2In2Out_Nozzle.NozzleDisplayText = "RobotB吸嘴";
            this.nozzleCTRL_RobotB_2In2Out_Nozzle.Size = new System.Drawing.Size(150, 64);
            this.nozzleCTRL_RobotB_2In2Out_Nozzle.TabIndex = 114;
            // 
            // cylinderCTRL_RobotB_PushCable_2In2Out_Cylinder
            // 
            this.cylinderCTRL_RobotB_PushCable_2In2Out_Cylinder.CheckBoxInText = "上";
            this.cylinderCTRL_RobotB_PushCable_2In2Out_Cylinder.CheckBoxOutText = "下";
            this.cylinderCTRL_RobotB_PushCable_2In2Out_Cylinder.CheckBoxReleaseText = "Release";
            this.cylinderCTRL_RobotB_PushCable_2In2Out_Cylinder.CylinderDisplayText = "推Cable汽缸_";
            this.cylinderCTRL_RobotB_PushCable_2In2Out_Cylinder.Location = new System.Drawing.Point(5, 21);
            this.cylinderCTRL_RobotB_PushCable_2In2Out_Cylinder.Margin = new System.Windows.Forms.Padding(2);
            this.cylinderCTRL_RobotB_PushCable_2In2Out_Cylinder.Name = "cylinderCTRL_RobotB_PushCable_2In2Out_Cylinder";
            this.cylinderCTRL_RobotB_PushCable_2In2Out_Cylinder.Size = new System.Drawing.Size(150, 64);
            this.cylinderCTRL_RobotB_PushCable_2In2Out_Cylinder.TabIndex = 110;
            // 
            // motorPage
            // 
            this.motorPage.Controls.Add(this.motorUI_CableFeederZMotor);
            this.motorPage.Location = new System.Drawing.Point(4, 25);
            this.motorPage.Name = "motorPage";
            this.motorPage.Size = new System.Drawing.Size(776, 638);
            this.motorPage.TabIndex = 9;
            this.motorPage.Text = "馬達";
            this.motorPage.UseVisualStyleBackColor = true;
            // 
            // motorUI_CableFeederZMotor
            // 
            this.motorUI_CableFeederZMotor.BackColor = System.Drawing.SystemColors.Control;
            this.motorUI_CableFeederZMotor.BorderStyle = System.Windows.Forms.BorderStyle.FixedSingle;
            this.motorUI_CableFeederZMotor.Location = new System.Drawing.Point(8, 3);
            this.motorUI_CableFeederZMotor.MotorName = "CableFeederZMotor";
            this.motorUI_CableFeederZMotor.Name = "motorUI_CableFeederZMotor";
            this.motorUI_CableFeederZMotor.Size = new System.Drawing.Size(430, 120);
            this.motorUI_CableFeederZMotor.TabIndex = 0;
            // 
            // robotBPage
            // 
            this.robotBPage.Controls.Add(this.robotPositionTunerUI2);
            this.robotBPage.Controls.Add(this.robotUiControl_EpsonRobotB);
            this.robotBPage.Location = new System.Drawing.Point(4, 25);
            this.robotBPage.Name = "robotBPage";
            this.robotBPage.Size = new System.Drawing.Size(776, 638);
            this.robotBPage.TabIndex = 10;
            this.robotBPage.Text = "RobotB";
            this.robotBPage.UseVisualStyleBackColor = true;
            // 
            // robotPositionTunerUI2
            // 
            this.robotPositionTunerUI2.Font = new System.Drawing.Font("微軟正黑體", 12F, System.Drawing.FontStyle.Regular, System.Drawing.GraphicsUnit.Point, ((byte)(136)));
            this.robotPositionTunerUI2.Location = new System.Drawing.Point(8, 484);
            this.robotPositionTunerUI2.Margin = new System.Windows.Forms.Padding(4);
            this.robotPositionTunerUI2.Name = "robotPositionTunerUI2";
            this.robotPositionTunerUI2.Size = new System.Drawing.Size(510, 175);
            this.robotPositionTunerUI2.TabIndex = 2;
            // 
            // robotUiControl_EpsonRobotB
            // 
            this.robotUiControl_EpsonRobotB.AutoSizeMode = System.Windows.Forms.AutoSizeMode.GrowAndShrink;
            this.robotUiControl_EpsonRobotB.ForeColor = System.Drawing.Color.Transparent;
            this.robotUiControl_EpsonRobotB.Location = new System.Drawing.Point(3, 3);
            this.robotUiControl_EpsonRobotB.Name = "robotUiControl_EpsonRobotB";
            this.robotUiControl_EpsonRobotB.Size = new System.Drawing.Size(700, 493);
            this.robotUiControl_EpsonRobotB.TabIndex = 1;
            // 
            // outputCB_Light_Output
            // 
            this.outputCB_Light_Output.Location = new System.Drawing.Point(172, 276);
            this.outputCB_Light_Output.Margin = new System.Windows.Forms.Padding(2);
            this.outputCB_Light_Output.Name = "outputCB_Light_Output";
            this.outputCB_Light_Output.OutputCheckBoxOffText = "OFF";
            this.outputCB_Light_Output.OutputCheckBoxOnText = "ON";
            this.outputCB_Light_Output.OutputCheckBoxText = "日光燈";
            this.outputCB_Light_Output.OutputCheckBoxTextAlign = System.Drawing.ContentAlignment.MiddleCenter;
            this.outputCB_Light_Output.Size = new System.Drawing.Size(150, 30);
            this.outputCB_Light_Output.TabIndex = 134;
            // 
            // btn_gripperOpen
            // 
            this.btn_gripperOpen.Location = new System.Drawing.Point(833, 478);
            this.btn_gripperOpen.Name = "btn_gripperOpen";
            this.btn_gripperOpen.Size = new System.Drawing.Size(150, 30);
            this.btn_gripperOpen.TabIndex = 136;
            this.btn_gripperOpen.Text = "GripperOpen";
            this.btn_gripperOpen.UseVisualStyleBackColor = true;
            this.btn_gripperOpen.Click += new System.EventHandler(this.btn_gripperOpen_Click);
            // 
            // btn_gripperPick
            // 
            this.btn_gripperPick.Location = new System.Drawing.Point(833, 514);
            this.btn_gripperPick.Name = "btn_gripperPick";
            this.btn_gripperPick.Size = new System.Drawing.Size(150, 30);
            this.btn_gripperPick.TabIndex = 137;
            this.btn_gripperPick.Text = "GripperPick";
            this.btn_gripperPick.UseVisualStyleBackColor = true;
            this.btn_gripperPick.Click += new System.EventHandler(this.btn_gripperPick_Click);
            // 
            // Assem_Form
            // 
            this.AutoScaleDimensions = new System.Drawing.SizeF(7F, 16F);
            this.AutoScaleMode = System.Windows.Forms.AutoScaleMode.Font;
            this.ClientSize = new System.Drawing.Size(1028, 741);
            this.Name = "Assem_Form";
            this.Text = "Form1";
            this.Load += new System.EventHandler(this.Assem_Form_Load);
            this.tabControl.ResumeLayout(false);
            this.dioPage.ResumeLayout(false);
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
            this.testPage.ResumeLayout(false);
            this.groupBox12.ResumeLayout(false);
            this.gBox_RobotB_XMMThread.ResumeLayout(false);
            this.gBox_RobotA_XMMThread.ResumeLayout(false);
            this.gBox_PCBFeederThread.ResumeLayout(false);
            this.gBox_Conveyor_StopperThread.ResumeLayout(false);
            this.gBox_ConveyorThread.ResumeLayout(false);
            this.messagePage.ResumeLayout(false);
            this.groupBox9.ResumeLayout(false);
            this.groupBox8.ResumeLayout(false);
            this.groupBox4.ResumeLayout(false);
            this.groupBox3.ResumeLayout(false);
            this.groupBox3.PerformLayout();
            this.SFISMsg_groupBox.ResumeLayout(false);
            this.SFISMsg_groupBox.PerformLayout();
            this.ProductType_groupBox.ResumeLayout(false);
            this.panelCurrent.ResumeLayout(false);
            this.panelCurrent.PerformLayout();
            this.panelColorBlock3.ResumeLayout(false);
            this.panelColorBlock3.PerformLayout();
            this.panelColorBlock2.ResumeLayout(false);
            this.panelColorBlock2.PerformLayout();
            this.panelColorBlock1.ResumeLayout(false);
            this.panelColorBlock1.PerformLayout();
            this.test2Page.ResumeLayout(false);
            this.gBox_CableFeederThread.ResumeLayout(false);
            this.gBox_CableFeederReplenishThread.ResumeLayout(false);
            this.gBox_RobotB_ACMThread.ResumeLayout(false);
            this.gBox_RobotA_ACMThread.ResumeLayout(false);
            this.gripperPage.ResumeLayout(false);
            this.UpperCV_groupBox.ResumeLayout(false);
            this.LowerCV_groupBox.ResumeLayout(false);
            this.PCBFeeder_groupBox.ResumeLayout(false);
            this.CableFeeder_groupBox.ResumeLayout(false);
            this.CableFeeder_groupBox.PerformLayout();
            this.RobotA_groupBox.ResumeLayout(false);
            this.RobotB_groupBox.ResumeLayout(false);
            this.motorPage.ResumeLayout(false);
            this.robotBPage.ResumeLayout(false);
            this.ResumeLayout(false);
            this.PerformLayout();

        }

        #endregion
        private System.Windows.Forms.TabPage robotAPage;
        private RobotUiLibrary.RobotPositionTunerUI robotPositionTunerUI1;
        private RobotUiLibrary.RobotUiControl robotUiControl_EpsonRobotA;
        private System.Windows.Forms.TabPage imgprocPage;
        private System.Windows.Forms.TabControl tabControl_Vision;
        private System.Windows.Forms.TabPage CameraInRobotAPage;
        private System.Windows.Forms.TabPage CameraInRobotBPage;
        private System.Windows.Forms.TabPage alignPage;
        private System.Windows.Forms.Label label1;
        private System.Windows.Forms.ComboBox cbImgProcReceipe;
        private System.Windows.Forms.TabPage CameraToHandPage;
        private System.Windows.Forms.TabControl tcCCDDisplaySelect;
        private System.Windows.Forms.GroupBox groupBox6;
        private System.Windows.Forms.GroupBox groupBox7;
        private System.Windows.Forms.Label label2;
        private System.Windows.Forms.ComboBox cbAlignmentReceipe;
        private IoControl.OutputCheckBox outputCB_Pause_Button_Output;
        private IoControl.OutputButton outputBTN_Safety_Buzzer;
        private IoControl.OutputCheckBox outputCB_Safety_RedLight;
        private IoControl.OutputCheckBox outputCB_Safety_YellowLight;
        private IoControl.OutputCheckBox outputCB_Safety_GreenLight;
        private MtdComponent.PressureSensorLabel pressureSensorLB_Safety_Total_2In_PressureSensor;
        private IoControl.InputLabel inputLB_Safety_EmergencyStop;
        private IoControl.InputLabel inputLB_Safety_DoorSensor;
        private System.Windows.Forms.TabPage testPage;
        private System.Windows.Forms.GroupBox gBox_ConveyorThread;
        public AutoProcess.ThreadStepRunUI threadSRUI_Conveyor;
        private System.Windows.Forms.GroupBox gBox_Conveyor_StopperThread;
        public AutoProcess.ThreadStepRunUI threadSRUI_Conveyor_Stopper;
        private System.Windows.Forms.TabPage messagePage;
        private System.Windows.Forms.GroupBox SFISMsg_groupBox;
        private System.Windows.Forms.TextBox tbSFISmsg;
        private System.Windows.Forms.GroupBox ProductType_groupBox;
        private System.Windows.Forms.TabControl tabControl1;
        private System.Windows.Forms.TabPage tabPage1;
        private System.Windows.Forms.TabPage tabPage2;
        private System.Windows.Forms.TabPage test2Page;
        private System.Windows.Forms.GroupBox groupBox3;
        private System.Windows.Forms.CheckBox chbIsAgvTransMode;
        private System.Windows.Forms.CheckBox chbIsUploadSFIS;
        private System.Windows.Forms.CheckBox chbIsOmniverseEnabled;
        private MtdComponent.ThreadCommunicationControl conveyor_StopperThreadCommunicationControl;
        private MtdLibrary.DisplayControl.Base.MtdViewPanel panelCurrent;
        private MtdLibrary.DisplayControl.Base.MtdViewTextBox txtCurrentWorkType;
        internal MtdLibrary.DisplayControl.Base.MtdViewLabel lbCurrentWorkType;
        private MtdLibrary.DisplayControl.Base.MtdViewPanel panelColorBlock3;
        private MtdLibrary.DisplayControl.Base.MtdViewTextBox txtSfisChoose;
        internal MtdLibrary.DisplayControl.Base.MtdViewLabel lbSfisChoose;
        private MtdLibrary.DisplayControl.Base.MtdViewPanel panelColorBlock2;
        private MtdLibrary.DisplayControl.Base.MtdViewTextBox txtOmniverseChoose;
        internal MtdLibrary.DisplayControl.Base.MtdViewLabel lbOmniverseChoose;
        private MtdLibrary.DisplayControl.Base.MtdViewPanel panelColorBlock1;
        private MtdLibrary.DisplayControl.Base.MtdViewTextBox txtManualChoose;
        internal MtdLibrary.DisplayControl.Base.MtdViewLabel lbManualChoose;
        private System.Windows.Forms.Button button4;
        private System.Windows.Forms.TabPage gripperPage;
        private System.Windows.Forms.Button button10;
        private System.Windows.Forms.Button button5;
        private IoControl.InputLabel inputLB_Reset_Button_Input;
        private IoControl.OutputCheckBox outputCB_Reset_Button_Output;
        private IoControl.OutputCheckBox outputCB_Stop_Button_Output;
        private IoControl.OutputCheckBox outputCB_Start_Button_Output;
        private IoControl.InputLabel inputLB_Pause_Button_Input;
        private IoControl.InputLabel inputLB_Stop_Button_Input;
        private IoControl.InputLabel inputLB_Start_Button_Input;
        private System.Windows.Forms.GroupBox UpperCV_groupBox;
        private MtdComponent.CylinderControl cylinderCTRL_UpperWorkspace_Up_2In2Out_Cylinder;
        private MtdComponent.CylinderControl cylinderCTRL_UpperWorkspace_Stop_2In2Out_Cylinder;
        private MtdComponent.CylinderControl cylinderCTRL_UpperBuffer_Stop_2In2Out_Cylinder;
        private IoControl.OutputCheckBox outputCB_Upper_Conveyor_FWD;
        private IoControl.InputLabel inputLB_Upper_Out_Sensor;
        private IoControl.InputLabel inputLB_Upper_Work_Sensor;
        private IoControl.InputLabel inputLB_Upper_Buffer_Sensor;
        private IoControl.InputLabel inputLB_Upper_In_Sensor;
        private System.Windows.Forms.GroupBox LowerCV_groupBox;
        private IoControl.OutputCheckBox outputCB_Lower_Conveyor_FWD;
        private IoControl.InputLabel inputLB_Lower_Out_Sensor;
        private IoControl.InputLabel inputLB_Lower_In_Sensor;
        private System.Windows.Forms.GroupBox PCBFeeder_groupBox;
        private IoControl.OutputCheckBox outputCB_PCBFeeder_HandShake_Ready_Out;
        private IoControl.OutputCheckBox outputCB_PCBFeeder_HandShake_Chang_Out;
        private IoControl.OutputCheckBox outputCB_PCBFeeder_HandShake_Space_Out;
        private IoControl.InputLabel inputLB_PCBFeeder_HandShake_Ready_In;
        private IoControl.InputLabel inputLB_PCBFeeder_HandShake_Space_In;
        private IoControl.InputLabel inputLB_PCBFeeder_HandShake_WaitChang_In;
        private System.Windows.Forms.GroupBox CableFeeder_groupBox;
        private MtdComponent.CylinderControl cylinderCTRL_CableFeeder_Lock_2In2Out_Cylinder;
        private MtdComponent.CylinderControl cylinderCTRL_CableFeeder_Clamp_2In2Out_Cylinder;
        private MtdComponent.CylinderControl cylinderCTRL_CableFeeder_Push_2In2Out_Cylinder;
        private MtdComponent.CylinderControl cylinderCTRL_CableFeeder_Move_2In2Out_Cylinder;
        private IoControl.InputLabel inputLB_CableFeeder_Magazine_Right;
        private IoControl.InputLabel inputLB_CableFeeder_Magazine_Left;
        private IoControl.InputLabel inputLB_CableFeeder_TrayIn_Sensor;
        private IoControl.InputLabel inputLB_CableFeeder_Tray_Sensor;
        private System.Windows.Forms.GroupBox RobotA_groupBox;
        private MtdComponent.CylinderControl cylinderCTRL_RobotA_Gripper_2In2Out_Cylinder;
        private IoControl.InputLabel inputLB_RobotA_Hight_Sensor;
        private System.Windows.Forms.GroupBox RobotB_groupBox;
        private MtdComponent.NozzleControl nozzleCTRL_RobotB_2In2Out_Nozzle;
        private MtdComponent.CylinderControl cylinderCTRL_RobotB_PushCable_2In2Out_Cylinder;
        private System.Windows.Forms.TabPage motorPage;
        private System.Windows.Forms.GroupBox gBox_PCBFeederThread;
        public AutoProcess.ThreadStepRunUI threadSRUI_PCBFeeder;
        private System.Windows.Forms.GroupBox gBox_CableFeederThread;
        private MtdComponent.ThreadCommunicationControl cableFeederThreadCommunicationControl;
        public AutoProcess.ThreadStepRunUI threadSRUI_CableFeeder;
        private System.Windows.Forms.GroupBox gBox_CableFeederReplenishThread;
        private MtdComponent.ThreadCommunicationControl cableFeeder_ReplenishThreadCommunicationControl;
        public AutoProcess.ThreadStepRunUI threadSRUI_CableFeeder_Replenish;
        private System.Windows.Forms.GroupBox gBox_RobotB_ACMThread;
        private MtdComponent.ThreadCommunicationControl robotB_ACMThreadCommunicationControl;
        public AutoProcess.ThreadStepRunUI threadSRUI_RobotB_ACM;
        private System.Windows.Forms.GroupBox gBox_RobotA_ACMThread;
        private MtdComponent.ThreadCommunicationControl robotA_ACMThreadCommunicationControl;
        public AutoProcess.ThreadStepRunUI threadSRUI_RobotA_ACM;
        private System.Windows.Forms.GroupBox gBox_RobotA_XMMThread;
        private MtdComponent.ThreadCommunicationControl robotA_XMMThreadCommunicationControl;
        public AutoProcess.ThreadStepRunUI threadSRUI_RobotA_XMM;
        private System.Windows.Forms.GroupBox gBox_RobotB_XMMThread;
        private MtdComponent.ThreadCommunicationControl robotB_XMMThreadCommunicationControl;
        public AutoProcess.ThreadStepRunUI threadSRUI_RobotB_XMM;
        private MtdMotorControl.MotorUI motorUI_CableFeederZMotor;
        private System.Windows.Forms.TabPage robotBPage;
        private RobotUiLibrary.RobotPositionTunerUI robotPositionTunerUI2;
        private RobotUiLibrary.RobotUiControl robotUiControl_EpsonRobotB;
        private ImgprocUserControl.ImgprocManagerUserControl imgprocManagerUC_CameraInRobotA;
        private ImgprocUserControl.ImgprocManagerUserControl imgprocManagerUC_CameraToHand;
        private System.Windows.Forms.GroupBox groupBox1;
        private AlignManagerUserControl cameraInRobotBManager;
        private AlignManagerUserControl cameraToRobotAManager;
        private AlignManagerUserControl cameraToRobotBManager;
        private AlignManagerUserControl cameraInRobotAManager;
        private IoControl.InputLabel inputLB_Upper_ColdplateCheck1_Sensor;
        private Keyence_SR_SDK.Keyence_SR_SDK_Control Keyence_SR_SDK_BarcodeReader_Cable;
        private System.Windows.Forms.GroupBox groupBox9;
        private Keyence_SR_SDK.Keyence_SR_SDK_Control Keyence_SR_SDK_BarcodeReader_Coldplate;
        private System.Windows.Forms.GroupBox groupBox8;
        private Keyence_SR_SDK.Keyence_SR_SDK_Control Keyence_SR_SDK_BarcodeReader_PCB;
        private System.Windows.Forms.GroupBox groupBox4;
        private System.Windows.Forms.GroupBox groupBox12;
        public AutoProcess.ThreadStepRunUI threadSRUI_LowerConveyor;
        private System.Windows.Forms.Label label4;
        private System.Windows.Forms.Button btn_ZAxisMove;
        public System.Windows.Forms.ComboBox cb_MagazineLevel;
        private MtdElectricGripper.GripperUI gripperUI_GripperB;
        private MtdElectricGripper.GripperUI gripperUI_GripperA;
        private IoControl.OutputCheckBox outputCB_Light_Output;
        private ImgprocUserControl.ImgprocManagerUserControl imgprocManagerUC_CameraInRobotB;
        private IoControl.InputLabel inputLB_Upper_BufferStoper_Sensor;
        private MtdElectricCylinder.ElecCylinderUI elecCylinderUI_ElecCylinder;
        private MtdComponent.ThreadCommunicationControl PCBFeederThreadCommunicationControl;
        private IoControl.InputLabel inputLB_Upper_Vehicle_L_Sensor;
        private IoControl.InputLabel inputLB_Upper_Vehicle_R_Sensor;
        private IoControl.InputLabel inputLB_Upper_ColdplateCheck2_Sensor;
        private System.Windows.Forms.Button btn_gripperPick;
        private System.Windows.Forms.Button btn_gripperOpen;
    }
}


```

