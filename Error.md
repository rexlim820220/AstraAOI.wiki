|嚴重性|程式碼|說明|
|-----|------|---|
|錯誤|CS7036|未提供任何可對應到 'VirtualIOCard.VirtualIOCard(CardType, int, VirtualDioForm)' 之必要型式參數 'cardType' 的引數|
|錯誤|CS0246|找不到類型或命名空間名稱 'IIOCard' (是否遺漏了 using 指示詞或組件參考?)|
|錯誤|CS0246|找不到類型或命名空間名稱 'IIOCard' (是否遺漏了 using 指示詞或組件參考?)|
|錯誤|CS0246|找不到類型或命名空間名稱 'IIOCard' (是否遺漏了 using 指示詞或組件參考?)|
|錯誤|CS0246|找不到類型或命名空間名稱 'IIOCard' (是否遺漏了 using 指示詞或組件參考?)|
|錯誤|CS0246|找不到類型或命名空間名稱 'IIOCard' (是否遺漏了 using 指示詞或組件參考?)|
|錯誤|CS0246|找不到類型或命名空間名稱 'IIOCard' (是否遺漏了 using 指示詞或組件參考?)|
|錯誤|CS0246|找不到類型或命名空間名稱 'IIOCard' (是否遺漏了 using 指示詞或組件參考?)|
|錯誤|CS0246|找不到類型或命名空間名稱 'ErrorCode' (是否遺漏了 using 指示詞或組件參考?)|
|錯誤|CS0246|找不到類型或命名空間名稱 'ErrorCode' (是否遺漏了 using 指示詞或組件參考?)|
|錯誤|CS1503|引數 2: 無法從 'IoControl.VirtualIOCard' 轉換成 'IIOCard'|
|錯誤|CS8370|在 C# 7.3 中無法使用 '建立具目標類型的物件' 功能。請使用語言版本 9.0 或更高的版本。|
|錯誤|CS8370|在 C# 7.3 中無法使用 '建立具目標類型的物件' 功能。請使用語言版本 9.0 或更高的版本。|
|錯誤|CS8370|在 C# 7.3 中無法使用 '建立具目標類型的物件' 功能。請使用語言版本 9.0 或更高的版本。|
|錯誤|CS0103|名稱 'ErrorMessage' 不存在於目前的內容中|
|錯誤|CS0103|名稱 'ErrorCode' 不存在於目前的內容中|
|錯誤|CS0103|名稱 'ErrorCode' 不存在於目前的內容中	TestCsharpMotion|
|錯誤|CS1061|'VirtualIOCard' 未包含 'SetInputState' 的定義，也找不到可接受類型 'VirtualIOCard' 第一個引數的可存取擴充方法 'SetInputState' (是否遺漏 using 指示詞或組件參考?)|
|錯誤|CS1061|'VirtualIOCard' 未包含 'SetInputState' 的定義，也找不到可接受類型 'VirtualIOCard' 第一個引數的可存取擴充方法 'SetInputState' (是否遺漏 using 指示詞或組件參考?)|
|錯誤|CS1061|'VirtualIOCard' 未包含 'GetInputState' 的定義，也找不到可接受類型 'VirtualIOCard' 第一個引數的可存取擴充方法 'GetInputState' (是否遺漏 using 指示詞或組件參考?)|
|錯誤|CS1061|'VirtualIOCard' 未包含 'GetInputState' 的定義，也找不到可接受類型 'VirtualIOCard' 第一個引數的可存取擴充方法 'GetInputState' (是否遺漏 using 指示詞或組件參考?)|

我的`Program.cs`還是出現了問題，原因是因為以下幾行和SharedLibraries的介面定義的不一樣:

```
            var virtualDioForm = new VirtualDioForm(ioTable); // 未提供任何可對應到 'VirtualDioForm.VirtualDioForm(IOTable)' 之必要型式參數 'ioTable' 的引數
            var ioCard = new VirtualIOCard(cardType, 0, virtualDioForm); // 名稱 'cardType' 不存在於目前的內容中
            var ioManager = new IOManager("D:/TestCsharpMotion/TestCsharpMotion/IOTable.csv", ioCard); // 無法從 'IoControl.VirtualIOCard' 轉換成 'IIOCard'
```

以下是同事的`Assem_Form.cs`內容(耦合度超嚴重，不建議照抄)，你可以找一下他是怎麼實例化`ioTable`、`virtualDioForm`、`VirtualDioForm`以及`ioManager`等物件的，然後搬到我們的`Program.cs`內去。

```
namespace AXM_AssemMachine
{
    public partial class Assem_Form : MtdFramework.MtdFormBase
    {
        public AssemMachine Machine { get; private set; }
        //
        CommonUseMethod commonUseMethod = null;
        //
        MotorController cableFeederZMotor = null;
        EpsonRobot epsonRobotA { get { return Machine.epsonRobotA; } }
        ThreadCommunicationVar comm = null;
        public RobotUiLibrary.RobotPositionTunerUI RobotAPositionTunerControl { get { return robotPositionTunerUI1; } }
        public RobotUiLibrary.RobotPositionTunerUI RobotBPositionTunerControl { get { return robotPositionTunerUI2; } }
        //
        GripperController gripperACtrl { get { return Machine.GripperACtrl; } }
        GripperController gripperBCtrl { get { return Machine.GripperBCtrl; } }

        public Assem_Form()
        {
            Machine = new AssemMachine(this);
            equipment = Machine;
            InitializeComponent();
            commonUseMethod = new CommonUseMethod(Machine);
            otherLanguageManager = new ResourceManager("AXM_AssemMachine.Resources.Language.Assem_Form", typeof(Assem_Form).Assembly);
            cableFeederZMotor = Machine.cableFeederZMotor;

            
        }

        private void Assem_Form_Load(object sender, EventArgs e)
        {
            WebServiceFunc.GetInstance().updateMesssageInfo = UpdateMesssage;
            #region ImgCaptureManager
            cbImgProcReceipe.Items.Clear();
            foreach (string _receipe in Components.MachineConfig.GetInstance().SupportedReceipes)
                cbImgProcReceipe.Items.Add(_receipe);
            cbImgProcReceipe.SelectedIndex = cbImgProcReceipe.Items.IndexOf(Components.MachineConfig.GetInstance().LastReceipe);
            #endregion ImgCaptureManager

            #region AlignUnitManager
            cbAlignmentReceipe.Items.Clear();
            foreach (string _receipe in Components.MachineConfig.GetInstance().SupportedReceipes)
                cbAlignmentReceipe.Items.Add(_receipe);
            cbAlignmentReceipe.SelectedIndex = cbAlignmentReceipe.Items.IndexOf(Components.MachineConfig.GetInstance().LastReceipe);

            #endregion

            #region Thread UI Link

            if (Machine.robotA_ACM != null)
            {
                robotA_ACMThreadCommunicationControl.LinkThreadCommunicationControl<RobotA_ACM_Communication>();
                threadSRUI_RobotA_ACM.LinkThreadStepRunUI(Machine.robotA_ACM, null, this);
            }
            if (Machine.robotB_ACM != null)
            {
                robotB_ACMThreadCommunicationControl.LinkThreadCommunicationControl<RobotB_ACM_Communication>();
                threadSRUI_RobotB_ACM.LinkThreadStepRunUI(Machine.robotB_ACM, null, this);
            }
            if(Machine.conveyor != null)
            {
                conveyor_StopperThreadCommunicationControl.LinkThreadCommunicationControl<Conveyor_Communication>();
                threadSRUI_Conveyor.LinkThreadStepRunUI(Machine.conveyor, null, this);
            }
            if (Machine.conveyor_Stopper != null)
            {
                threadSRUI_Conveyor_Stopper.LinkThreadStepRunUI(Machine.conveyor_Stopper, null, this);
            }
            if (Machine.robotA_XMM != null)
            {
                robotA_XMMThreadCommunicationControl.LinkThreadCommunicationControl<RobotA_XMM_Communication>();
                threadSRUI_RobotA_XMM.LinkThreadStepRunUI(Machine.robotA_XMM, null, this);
            }
            if(Machine.robotB_XMM != null)
            {
                robotB_XMMThreadCommunicationControl.LinkThreadCommunicationControl<RobotB_XMM_Communication>();
                threadSRUI_RobotB_XMM.LinkThreadStepRunUI(Machine.robotB_XMM, null, this);
            }
            if(Machine.cableFeeder != null)
            {
                cableFeederThreadCommunicationControl.LinkThreadCommunicationControl<CableFeeder_Communication>();
                threadSRUI_CableFeeder.LinkThreadStepRunUI(Machine.cableFeeder, null, this);
            }
            if (Machine.cableFeeder_Replenish != null)
            {
                cableFeeder_ReplenishThreadCommunicationControl.LinkThreadCommunicationControl<CableMagazine_Communication>();
                threadSRUI_CableFeeder_Replenish.LinkThreadStepRunUI(Machine.cableFeeder_Replenish, null, this);
            }
            if (Machine.pCBFeeder != null)
            {
                PCBFeederThreadCommunicationControl.LinkThreadCommunicationControl<PCBFeeder_Communication>();
                threadSRUI_PCBFeeder.LinkThreadStepRunUI(Machine.pCBFeeder, null, this);
            }
            if(Machine.lowerConveyor != null)
            {
                threadSRUI_LowerConveyor.LinkThreadStepRunUI(Machine.lowerConveyor, null, this);
            }
            if (Machine.machineConfig.AssemType == "ACM")
            {
                RobotB_groupBox.Visible = false;
                gBox_RobotA_XMMThread.Visible = false;
                gBox_RobotB_XMMThread.Visible = false;
            }
            if(Machine.machineConfig.AssemType == "XMM")
            {
                tabControl.TabPages.Remove(motorPage);
                tabControl.TabPages.Remove(test2Page);
                elecCylinderUI_ElecCylinder.Visible = false;
                motorUI_CableFeederZMotor.Visible = false;
                CableFeeder_groupBox.Visible = false;
                gBox_RobotA_ACMThread.Visible = false;
                gBox_RobotB_ACMThread.Visible = false;
                gBox_CableFeederThread.Visible = false;
                gBox_CableFeederReplenishThread.Visible = false;
            }



            #endregion

                #region PassSetting
                Machine.threadCommunicationVar.SetPassSFISDlg = SetIsUploadSFIS;
            Machine.threadCommunicationVar.SetOmniverseEnableDlg = SetIsOmniverseEnabled;
            Machine.threadCommunicationVar.SetAgvTransModeDlg = SetIsAgvTransMode;
            #endregion PassSetting
        }

        #region PassSetting
        private void chbIsUploadSFIS_CheckedChanged(object sender, EventArgs e)
        {
            Machine.threadCommunicationVar.IsPassSFIS = !chbIsUploadSFIS.Checked;
        }

        private void SetIsUploadSFIS(bool isPassSFIS)
        {
            MtdLibrary.InvokeAction.BeginInvokeIfRequired(this, () =>
            {
                chbIsUploadSFIS.CheckedChanged -= chbIsUploadSFIS_CheckedChanged;
                chbIsUploadSFIS.Checked = !isPassSFIS;
                chbIsUploadSFIS.CheckedChanged += chbIsUploadSFIS_CheckedChanged;
            });
        }

        private void chbIsOmniverseEnabled_CheckedChanged(object sender, EventArgs e)
        {
            Machine.threadCommunicationVar.IsOmniverseEnabled = chbIsOmniverseEnabled.Checked;
        }

        private void SetIsOmniverseEnabled(bool isOmniverseEnabled)
        {
            MtdLibrary.InvokeAction.BeginInvokeIfRequired(this, () =>
            {
                chbIsOmniverseEnabled.CheckedChanged -= chbIsOmniverseEnabled_CheckedChanged;
                chbIsOmniverseEnabled.Checked = isOmniverseEnabled;
                chbIsOmniverseEnabled.CheckedChanged += chbIsOmniverseEnabled_CheckedChanged;
            });
        }

        private void chbIsAgvTransMode_CheckedChanged(object sender, EventArgs e)
        {
            Machine.threadCommunicationVar.AgvTransMode = chbIsAgvTransMode.Checked;
        }

        private void SetIsAgvTransMode(bool isAgvTransMode)
        {
            MtdLibrary.InvokeAction.BeginInvokeIfRequired(this, () =>
            {
                chbIsAgvTransMode.CheckedChanged -= chbIsAgvTransMode_CheckedChanged;
                chbIsAgvTransMode.Checked = isAgvTransMode;
                chbIsAgvTransMode.CheckedChanged += chbIsAgvTransMode_CheckedChanged;
            });
        }
        #endregion PassSetting

        /// <summary>
        /// Check The UpdateMessage.ProductType sequence: ManualChoose, OmniverseChoose, SfisChoose, CurrentWork
        /// </summary>
        public void UpdateMesssage(UpdateMessageType messageType, params string[] msg)
        {
            Action action = new Action(() =>
            {
                if (!messageType.Equals(UpdateMessageType.None))
                {
                    if (msg == null) throw new Exception("Invalid Message, msg is null");
                    switch (messageType)
                    {
                        case UpdateMessageType.ProductType:
                            lbManualChoose.Text = msg[0];
                            lbOmniverseChoose.Text = msg[1];
                            lbSfisChoose.Text = msg[2];
                            lbCurrentWorkType.Text = msg[3];
                            break;
                        case UpdateMessageType.SFISmsg:
                            string allMsg = "Send:" + msg[0] + Environment.NewLine
                                            + "Error Code:" + msg[1] + Environment.NewLine
                                            + "Return Message:" + msg[2];
                            tbSFISmsg.Text = allMsg;
                            break;
                    }
                }
            });
            if (InvokeRequired) Invoke(action);
            else action();
        }

        private void cbImgProcReceipe_SelectedIndexChanged(object sender, EventArgs e)
        {
            string _receipe = cbImgProcReceipe.SelectedItem.ToString();

            imgprocManagerUC_CameraInRobotA.Link(Machine.ImgCaptureManager_CameraInRobotA, _receipe);
            //Camera to hand(Upward)
            if (Machine.ImgCaptureManager_CameraInRobotB != null)
                imgprocManagerUC_CameraInRobotB.Link(Machine.ImgCaptureManager_CameraInRobotB, _receipe);
            else
                imgprocManagerUC_CameraInRobotB.Enabled = false;
            //Camera to hand(Forward)
            if (Machine.ImgCaptureManager_CameraToHand != null)
                imgprocManagerUC_CameraToHand.Link(Machine.ImgCaptureManager_CameraToHand, _receipe);
            else
                imgprocManagerUC_CameraToHand.Enabled = false;
            //Camera to tray
            //if (Machine.ImgCaptureManager_CameraToTray != null)
            //    imgprocManagerUC_CameraToTray.Link(Machine.ImgCaptureManager_CameraToTray, _receipe);
            //else
            //    imgprocManagerUC_CameraToTray.Enabled = false;
        }

        public void UpdateImgProcReceipe(string _receipe)
        {
            Action action = new Action(() =>
            {
                cbImgProcReceipe.SelectedIndex = cbImgProcReceipe.Items.IndexOf(_receipe);
            });
            if (InvokeRequired) Invoke(action);
            else action();
        }

        private void cbAlignmentReceipe_SelectedIndexChanged(object sender, EventArgs e)
        {
            string _receipe = cbAlignmentReceipe.SelectedItem.ToString();

            cameraInRobotAManager.Link(Machine.AlignEyeInRobotAManager, _receipe);
            cameraInRobotBManager.Link(Machine.AlignEyeInRobotBManager, _receipe);

            if (Machine.AlignEyeToRobotAManager != null)
            {
                cameraToRobotAManager.Link(Machine.AlignEyeToRobotAManager, _receipe);
            }

            if (Machine.AlignEyeToRobotBManager != null)
            {
                cameraToRobotBManager.Link(Machine.AlignEyeToRobotBManager, _receipe);
            }

            //if (Machine.AlignEyeToTargetManager != null)
            //{
            //    cameraToTrayManager.Link(Machine.AlignEyeToTargetManager, _receipe);
            //}
        }

        public void UpdateAlignmentReceipe(string _receipe)
        {
            Action action = new Action(() =>
            {
                cbAlignmentReceipe.SelectedIndex = cbAlignmentReceipe.Items.IndexOf(_receipe);
            });
            if (InvokeRequired) Invoke(action);
            else action();
        }

        #region ThreadCommunication State Change

        private void RobotA_ACMThreadCommunicationStateChanged(object sender, EventArgs e)
        {
            Machine.threadCommunicationVar.RobotA_ACMCommStatus = (RobotA_ACM_Communication)robotA_ACMThreadCommunicationControl.SelectedValueOfCommunicationState;
        }
        private void RobotB_ACMThreadCommunicationStateChanged(object sender, EventArgs e)
        {
            Machine.threadCommunicationVar.RobotB_ACMCommStatus = (RobotB_ACM_Communication)robotB_ACMThreadCommunicationControl.SelectedValueOfCommunicationState;
        }
        private void ConveyorThreadCommunicationStateChanged(object sender, EventArgs e)
        {
            Machine.threadCommunicationVar.ConveyorCommStatus = (Conveyor_Communication)conveyor_StopperThreadCommunicationControl.SelectedValueOfCommunicationState;
        }
        private void CableFeederThreadCommunicationStateChanged(object sender, EventArgs e)
        {
            Machine.threadCommunicationVar.CableFeederCommStatus = (CableFeeder_Communication)conveyor_StopperThreadCommunicationControl.SelectedValueOfCommunicationState;
        }
        private void CableMagazineThreadCommunicationStateChanged(object sender, EventArgs e)
        {
            Machine.threadCommunicationVar.CableMagazineCommStatus = (CableMagazine_Communication)conveyor_StopperThreadCommunicationControl.SelectedValueOfCommunicationState;
        }
        private void RobotA_XMMThreadCommunicationStateChanged(object sender, EventArgs e)
        {
            Machine.threadCommunicationVar.RobotA_XMMCommStatus = (RobotA_XMM_Communication)robotA_XMMThreadCommunicationControl.SelectedValueOfCommunicationState;
        }
        private void RobotB_XMMThreadCommunicationStateChanged(object sender, EventArgs e)
        {
            Machine.threadCommunicationVar.RobotB_XMMCommStatus = (RobotB_XMM_Communication)robotB_XMMThreadCommunicationControl.SelectedValueOfCommunicationState;
        }
        #endregion


        public static Dictionary<MotionAxis, double> CalPositionInNewCoord(Dictionary<MotionAxis, double> position, Dictionary<MotionAxis, double> OriginalCoordinate, Dictionary<MotionAxis, double> CurrentCoordinate)
        {
            Dictionary<MotionAxis, double> positionBaseCoordinate = RobotMotionMath.GetCoordinatePositionFromWorldPosition(position, OriginalCoordinate);
            Dictionary<MotionAxis, double> positionBaseNewCoordinate = RobotMotionMath.GetWorldPositionFromCoordinatePosition(CurrentCoordinate, positionBaseCoordinate);
            return positionBaseNewCoordinate;
        }


        private void button10_Click(object sender, EventArgs e)
        {
            CalibHelperUI form = new CalibHelperUI(Machine);
            form.Show();
        }


        private void button5_Click(object sender, EventArgs e)
        {
            GRRHelperUI form = new GRRHelperUI(Machine);
            form.Show();
        }
        private void btn_ZAxisMove_Click(object sender, EventArgs e)
        {
            if (!MachineComponent.GetMachineComponent().CableFeeder_TrayIn.State)
            {
                Machine.threadCommunicationVar.Magazine_Num = int.Parse((string)cb_MagazineLevel.SelectedItem);
                Machine.cableFeeder.GetLVPosition();
                if (!Machine.cableFeederZMotor.MoveToPosition(Machine.cableFeeder.LVPosition).Success)
                    MtdMessageBox.Show("馬達移動失敗，請確認是否復歸完成\r\n Motor move error ,Please check initial", "移動失敗  MoveError", MessageBoxButtons.OK, MessageBoxIcon.Warning);
            }
            else
                MtdMessageBox.Show("平台有料無法移動!!", "移動失敗", MessageBoxButtons.OK, MessageBoxIcon.Warning);

        }

        private void btn_gripperOpen_Click(object sender, EventArgs e)
        {
            if (Machine.machineConfig.AssemType == "ACM")
            {
                gripperACtrl.MovePoint("ACM_G1Open");
                gripperBCtrl.MovePoint("ACM_G2Open");
            }
            else if(Machine.machineConfig.AssemType == "XMM")
            {
                gripperACtrl.MovePoint("XMM_G1Open");
                gripperBCtrl.MovePoint("XMM_G2Open");
            }
        }

        private void btn_gripperPick_Click(object sender, EventArgs e)
        {
            if (Machine.machineConfig.AssemType == "ACM")
            {
                gripperACtrl.MovePoint("ACM_G1Pick");
                gripperBCtrl.MovePoint("ACM_G2Pick");
            }
            else if (Machine.machineConfig.AssemType == "XMM")
            {
                gripperACtrl.MovePoint("XMM_G1Pick");
                gripperBCtrl.MovePoint("XMM_G2Pick");
            }
        }
    }
}

```