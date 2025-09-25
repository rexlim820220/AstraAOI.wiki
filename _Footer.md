```
PS D:\axm25> tree /F
列出磁碟區 新增磁碟區 的資料夾 PATH
磁碟區序號為 9C13-CF64
D:.
│  .gitignore
│
├─AXM_AssemMachine0923_1
│  │  AXM_AssemMachine.sln
│  │
│  ├─AXM_AssemMachine
│  │  │  AssemMachine.cs
│  │  │  Assem_Form.cs
│  │  │  Assem_Form.designer.cs
│  │  │  Assem_Form.resx
│  │  │  AXM_AssemMachine.csproj
│  │  │  Program.cs
│  │  │
│  │  ├─AlignmentUserControl
│  │  │      AlignManagerUserControl.cs
│  │  │      AlignManagerUserControl.designer.cs
│  │  │      AlignManagerUserControl.resx
│  │  │      AlignUserControlManager.cs
│  │  │
│  │  ├─AutoProcess
│  │  │  │  ProductSetting.cs
│  │  │  │  ThreadCommunicationVar.cs
│  │  │  │
│  │  │  └─StateMachine
│  │  │          CableFeeder.cs
│  │  │          CableFeeder_Replenish.cs
│  │  │          Conveyor.cs
│  │  │          Conveyor_Stopper.cs
│  │  │          LowerConveyor.cs
│  │  │          PCBFeeder.cs
│  │  │          RobotA_ACM.cs
│  │  │          RobotA_XMM.cs
│  │  │          RobotB_ACM.cs
│  │  │          RobotB_XMM.cs
│  │  │
│  │  ├─CalibHelper
│  │  │      CalibHelperUI.cs
│  │  │      CalibHelperUI.designer.cs
│  │  │      CalibHelperUI.resx
│  │  │      ConfigManager.cs
│  │  │      DataProperty.cs
│  │  │
│  │  ├─CommonUseMethod
│  │  │      CARLO_GetUserInputAssemControl.cs
│  │  │      CARLO_GetUserInputAssemControl.designer.cs
│  │  │      CARLO_GetUserInputAssemControl.resx
│  │  │      CheckUploadSFISCode.cs
│  │  │      CheckUploadSFISCode.designer.cs
│  │  │      CheckUploadSFISCode.resx
│  │  │      CommonUseMethod.cs
│  │  │      GetUserInputAssemControl.cs
│  │  │      GetUserInputAssemControl.designer.cs
│  │  │      GetUserInputAssemControl.resx
│  │  │      InputBarcode.cs
│  │  │      InputBarcode.designer.cs
│  │  │      InputBarcode.resx
│  │  │
│  │  ├─Components
│  │  │      MachineComponent.cs
│  │  │      MachineConfig.cs
│  │  │      ProductComponents.cs
│  │  │      Receipe2AssemInfo.cs
│  │  │      WebServiceFunc.cs
│  │  │
│  │  ├─GRRHelper
│  │  │      ConfigManager.cs
│  │  │      DataProperty.cs
│  │  │      GRRHelperUI.cs
│  │  │      GRRHelperUI.designer.cs
│  │  │      GRRHelperUI.resx
│  │  │
│  │  ├─ImgprocUserControl
│  │  │      ExptimeUserControl.cs
│  │  │      ExptimeUserControl.designer.cs
│  │  │      ExptimeUserControl.resx
│  │  │      ImgCaptureManager.cs
│  │  │      ImgprocManagerUserControl.cs
│  │  │      ImgprocManagerUserControl.designer.cs
│  │  │      ImgprocManagerUserControl.resx
│  │  │      ImgprocUserControl.cs
│  │  │      ImgprocUserControl.designer.cs
│  │  │      ImgprocUserControl.resx
│  │  │      LightIntensityUserControl.cs
│  │  │      LightIntensityUserControl.designer.cs
│  │  │      LightIntensityUserControl.resx
│  │  │
│  │  ├─InitSettingForm
│  │  │      FormToSelectAssemItem.cs
│  │  │      FormToSelectAssemItem.designer.cs
│  │  │      FormToSelectAssemItem.resx
│  │  │      IniSettingForm.cs
│  │  │      IniSettingForm.Designer.cs
│  │  │      IniSettingForm.resx
│  │  │      ProductChangeForm.cs
│  │  │      ProductChangeForm.designer.cs
│  │  │      ProductChangeForm.resx
│  │  │
│  │  ├─MessageBox
│  │  │      MtdMessageBox.cs
│  │  │
│  │  ├─Properties
│  │  │      AssemblyInfo.cs
│  │  │      Resources.Designer.cs
│  │  │      Resources.resx
│  │  │      Settings.Designer.cs
│  │  │      Settings.settings
│  │  │
│  │  ├─Resources
│  │  │  └─Language
│  │  │          Assem_Form.en-US.resx
│  │  │          Assem_Form.zh-TW.resx
│  │  │
│  │  ├─SFIS
│  │  │  │  SFISWebServiceProxy.cs
│  │  │  │  SFIS_Controller.cs
│  │  │  │  SFIS_LCDManager.cs
│  │  │  │  SFIS_Manager.cs
│  │  │  │  WindowFormPoster.cs
│  │  │  │  XmlConvert.cs
│  │  │  │
│  │  │  ├─SFISWeb
│  │  │  │      ISfisWebService.cs
│  │  │  │      SfisLoginForm.cs
│  │  │  │      SfisLoginForm.designer.cs
│  │  │  │      SfisLoginForm.resx
│  │  │  │      SfisWebService.cs
│  │  │  │      SFIS_log.cs
│  │  │  │      Translator.cs
│  │  │  │
│  │  │  └─WindowHandler
│  │  │          WindowFormDLL.cs
│  │  │          WindowFormEnum.cs
│  │  │          WindowFormManager.cs
│  │  │          WindowHandleParameter.cs
│  │  │
│  │  └─Web References
│  │      └─WebReference
│  │              Reference.cs
│  │              Reference.map
│  │              SFISTSPWebService.disco
│  │              SFISTSPWebService.wsdl
│  │
│  └─ShareLibraries
│      ├─AdvMotProject
│      │  │  AdvMotProject.csproj
│      │  │  ErrorMsg.cs
│      │  │
│      │  └─Properties
│      │          AssemblyInfo.cs
│      │
│      ├─mtd-share-lib-iocontrol
│      │  │  DigitalTwinDoTcp.cs
│      │  │  InputLabel.cs
│      │  │  InputLabel.Designer.cs
│      │  │  InputLabel.resx
│      │  │  IOCardCollection.cs
│      │  │  IOControl.cs
│      │  │  IoControl.csproj
│      │  │  IOTable.cs
│      │  │  OutputButton.cs
│      │  │  OutputButton.Designer.cs
│      │  │  OutputButton.resx
│      │  │  OutputCheckBox.cs
│      │  │  OutputCheckBox.Designer.cs
│      │  │  OutputCheckBox.resx
│      │  │
│      │  ├─IOCard
│      │  │      DigitalTwinDiServer.cs
│      │  │      IOCard.cs
│      │  │      IOCard_EtherCAT.cs
│      │  │      RealIOCard.cs
│      │  │      VirtualIOCard.cs
│      │  │
│      │  ├─Properties
│      │  │      AssemblyInfo.cs
│      │  │      Resources.Designer.cs
│      │  │      Resources.resx
│      │  │      Settings.Designer.cs
│      │  │      Settings.settings
│      │  │
│      │  └─VirtualIO
│      │          VirtualDioForm.cs
│      │          VirtualDioForm.designer.cs
│      │          VirtualDioForm.resx
│      │          VirtualDioModel.cs
│      │          VirtualPresenter.cs
│      │          VirtualViewer.cs
│      │
│      ├─mtd-share-lib-motorcontrol
│      │  │  Gantry.cs
│      │  │  MotionCard.cs
│      │  │  MotorConfig.cs
│      │  │  MotorControl.cs
│      │  │  MotorControl.csproj
│      │  │  MotorModule.cs
│      │  │  MotorSetting.cs
│      │  │  MotorSetting.designer.cs
│      │  │  MotorSetting.resx
│      │  │  MotorUI.cs
│      │  │  MototControlForm.cs
│      │  │  MototControlForm.Designer.cs
│      │  │  MototControlForm.resx
│      │  │  Program.cs
│      │  │
│      │  ├─Properties
│      │  │      AssemblyInfo.cs
│      │  │      Resources.Designer.cs
│      │  │      Resources.resx
│      │  │      Settings.Designer.cs
│      │  │      Settings.settings
│      │  │
│      │  ├─Resources
│      │  │      SingleAxisMotor.en-US.resx
│      │  │      SingleAxisMotor.zh-TW.resx
│      │  │      SingleAxisMotorTechPoint.en-US.resx
│      │  │      SingleAxisMotorTechPoint.zh-TW.resx
│      │  │
│      │  └─SingleMotor
│      │          SingleAxisMotor.cs
│      │          SingleAxisMotor.designer.cs
│      │          SingleAxisMotor.resx
│      │          SingleAxisMotorTeachPoint.cs
│      │          SingleAxisMotorTeachPoint.designer.cs
│      │          SingleAxisMotorTeachPoint.resx
│      │
│      ├─mtd-share-lib-mtdcomponent
│      │  │  ColorLight.cs
│      │  │  Conveyor.cs
│      │  │  FailRegion.cs
│      │  │  FitbitLog.cs
│      │  │  IO_Component.cs
│      │  │  MtdButton.cs
│      │  │  MtdButton.Designer.cs
│      │  │  MtdButton.resx
│      │  │  MtdComponent.csproj
│      │  │  MtdErrorMsgLabel.cs
│      │  │  MtdErrorMsgLabel.Designer.cs
│      │  │  pingme.txt
│      │  │  RobotIO.cs
│      │  │  RS232.cs
│      │  │  SafetySensor.cs
│      │  │  ThreadCommunicationControl.cs
│      │  │  ThreadCommunicationControl.Designer.cs
│      │  │  ThreadCommunicationControl.resx
│      │  │
│      │  ├─BarcodeReader
│      │  │  │  BarcodeReader.cs
│      │  │  │  DataLogicControl.cs
│      │  │  │  DataLogicControl.Designer.cs
│      │  │  │  DataLogicControl.resx
│      │  │  │  DataLogic_BarcodeReader.cs
│      │  │  │  KeyenceSR2000Control.cs
│      │  │  │  KeyenceSR2000Control.designer.cs
│      │  │  │  KeyenceSR2000Control.resx
│      │  │  │  KeyenceSR2000_Ethernet.cs
│      │  │  │  KeyenceSR700.cs
│      │  │  │  KeyenceSR700Control.cs
│      │  │  │  KeyenceSR700Control.designer.cs
│      │  │  │  KeyenceSR700Control.resx
│      │  │  │
│      │  │  ├─AutoInitial
│      │  │  │      AutoInitialBarcodeReader.cs
│      │  │  │
│      │  │  └─Keyence_SR_SDK
│      │  │          KeyenceImageForm.cs
│      │  │          KeyenceImageForm.designer.cs
│      │  │          KeyenceImageForm.resx
│      │  │          Keyence_SR_SDK_BarcodeReader.cs
│      │  │          Keyence_SR_SDK_Control.cs
│      │  │          Keyence_SR_SDK_Control.designer.cs
│      │  │          Keyence_SR_SDK_Control.resx
│      │  │
│      │  ├─Cylinder
│      │  │      Cylinder.cs
│      │  │      Cylinder2In1Out.cs
│      │  │      Cylinder2In2Out.cs
│      │  │      Cylinder4In2Out.cs
│      │  │      CylinderControl.cs
│      │  │      CylinderControl.Designer.cs
│      │  │      CylinderControl.resx
│      │  │      CylinderFactory.cs
│      │  │      CylinderGroup.cs
│      │  │
│      │  ├─DigitalTwinProcClient
│      │  │      DigitalTwinProcController.cs
│      │  │      DigitialTwinProcessClient.cs
│      │  │
│      │  ├─ForceSensor
│      │  │      Aobateer.cs
│      │  │      ForceSensorControl.cs
│      │  │      ForceSensorControl.designer.cs
│      │  │      ForceSensorControl.resx
│      │  │
│      │  ├─Nozzle
│      │  │      Nozzle.cs
│      │  │      Nozzle2In2Out.cs
│      │  │      Nozzle2In4Out.cs
│      │  │      NozzleControl.cs
│      │  │      NozzleControl.Designer.cs
│      │  │      NozzleControl.resx
│      │  │      NozzleFactory.cs
│      │  │      NozzleGroup.cs
│      │  │
│      │  ├─PressureSensor
│      │  │      PressureSensor.cs
│      │  │      PressureSensor1In.cs
│      │  │      PressureSensor2In.cs
│      │  │      PressureSensor4In.cs
│      │  │      PressureSensorFactory.cs
│      │  │      PressureSensorLabel.cs
│      │  │      PressureSensorLabel.Designer.cs
│      │  │      PressureSensorLabel.resx
│      │  │
│      │  ├─Properties
│      │  │      AssemblyInfo.cs
│      │  │      Resources.Designer.cs
│      │  │      Resources.resx
│      │  │      Settings.Designer.cs
│      │  │      Settings.settings
│      │  │
│      │  ├─Resources
│      │  │      CylinderControl.en-US.resx
│      │  │      CylinderControl.zh-TW.resx
│      │  │      DataLogicControl.en-US.resx
│      │  │      DataLogicControl.zh-TW.resx
│      │  │      KeyenceSR2000Control.en-US.Designer.cs
│      │  │      KeyenceSR2000Control.en-US.resx
│      │  │      KeyenceSR2000Control.zh-TW.resx
│      │  │      KeyenceSR700Control.en-US.resx
│      │  │      KeyenceSR700Control.zh-TW.resx
│      │  │      NozzleControl.en-US.resx
│      │  │      NozzleControl.zh-TW.resx
│      │  │      RS232Control.en-US.resx
│      │  │      RS232Control.zh-TW.resx
│      │  │
│      │  └─RS232
│      │          OT_N5P.cs
│      │          RS232.cs
│      │          RS232Control.cs
│      │          RS232Control.Designer.cs
│      │          RS232Control.resx
│      │
│      ├─mtd-share-lib-mtdcv
│      │  │  Component.cs
│      │  │  MsgAnalysis.cs
│      │  │  MtdCV-README.docx
│      │  │  MtdCV.csproj
│      │  │
│      │  ├─AutoInitial
│      │  │      AutoInitialCCD.cs
│      │  │      AutoInitialImgeProcess.cs
│      │  │
│      │  ├─BasicFunctions
│      │  │  │  BasicImgParameters.cs
│      │  │  │  BasicImgProcess.cs
│      │  │  │  ImageConfirmWindow.cs
│      │  │  │  ImageConfirmWindow.designer.cs
│      │  │  │  ImageConfirmWindow.resx
│      │  │  │  SaveLoadImage.cs
│      │  │  │  Utilities.cs
│      │  │  │
│      │  │  ├─1D_Barcode
│      │  │  │  │  1D_BarcodeInspectForm.cs
│      │  │  │  │  1D_BarcodeInspectForm.Designer.cs
│      │  │  │  │  1D_BarcodeInspectForm.resx
│      │  │  │  │  1D_BarcodeInspectUI.cs
│      │  │  │  │  1D_BarcodeInspectUI.Designer.cs
│      │  │  │  │  1D_BarcodeInspectUI.resx
│      │  │  │  │  1D_BarcodeReaderForm.cs
│      │  │  │  │  1D_BarcodeReaderForm.Designer.cs
│      │  │  │  │  1D_BarcodeReaderForm.resx
│      │  │  │  │  1D_BarcodeReaderUI.cs
│      │  │  │  │  1D_BarcodeReaderUI.Designer.cs
│      │  │  │  │  1D_BarcodeReaderUI.resx
│      │  │  │  │  ExtractCodeRegion.cs
│      │  │  │  │  Inspect1D_BarcodeParameterUI.cs
│      │  │  │  │  Inspect1D_BarcodeParameterUI.Designer.cs
│      │  │  │  │  Inspect1D_BarcodeParameterUI.resx
│      │  │  │  │  Inspect_1DBarcode.cs
│      │  │  │  │  Read1D_Barcode.cs
│      │  │  │  │  Read1D_BarcodeParameterUI.cs
│      │  │  │  │  Read1D_BarcodeParameterUI.designer.cs
│      │  │  │  │  Read1D_BarcodeParameterUI.resx
│      │  │  │  │
│      │  │  │  └─3rd_Function
│      │  │  │          IronBarCodeFunction.cs
│      │  │  │          SpireFunction.cs
│      │  │  │          ZBarFunction.cs
│      │  │  │          ZXingFunction.cs
│      │  │  │
│      │  │  ├─Alignment
│      │  │  │      AlignmentFeature.cs
│      │  │  │
│      │  │  ├─Brightness
│      │  │  │      BeightnessSettingForm.cs
│      │  │  │      BeightnessSettingForm.designer.cs
│      │  │  │      BeightnessSettingForm.resx
│      │  │  │      BrightnessAdjust.cs
│      │  │  │      ImgProcessBCG_UI.cs
│      │  │  │      ImgProcessBCG_UI.designer.cs
│      │  │  │      ImgProcessBCG_UI.resx
│      │  │  │
│      │  │  ├─BrightParticleCenter
│      │  │  │      BrightParticleCenterFinder.cs
│      │  │  │      BrightParticleCenterFinderForm.cs
│      │  │  │      BrightParticleCenterFinderForm.Designer.cs
│      │  │  │      BrightParticleCenterFinderForm.resx
│      │  │  │      ImgProcessBrightParticleCenter.cs
│      │  │  │      ImgProcessBrightParticleCenter.Designer.cs
│      │  │  │      ImgProcessBrightParticleCenter.resx
│      │  │  │
│      │  │  ├─ContourAnalysis
│      │  │  │      ContourAnalysis.cs
│      │  │  │      ContourAnalysisForm.cs
│      │  │  │      ContourAnalysisForm.Designer.cs
│      │  │  │      ContourAnalysisForm.resx
│      │  │  │      ContourAnalysisParameterUI.cs
│      │  │  │      ContourAnalysisParameterUI.Designer.cs
│      │  │  │      ContourAnalysisParameterUI.resx
│      │  │  │      ContourAnalysisUI.cs
│      │  │  │      ContourAnalysisUI.Designer.cs
│      │  │  │      ContourAnalysisUI.resx
│      │  │  │
│      │  │  ├─DataMatrix
│      │  │  │      DataMatrixReader.cs
│      │  │  │      DataMatrixReaderForm.cs
│      │  │  │      DataMatrixReaderForm.designer.cs
│      │  │  │      DataMatrixReaderForm.resx
│      │  │  │      DataMatrixReaderParameterUI.cs
│      │  │  │      DataMatrixReaderParameterUI.designer.cs
│      │  │  │      DataMatrixReaderParameterUI.resx
│      │  │  │      DataMatrixReaderUI.cs
│      │  │  │      DataMatrixReaderUI.Designer.cs
│      │  │  │      DataMatrixReaderUI.resx
│      │  │  │
│      │  │  ├─DefectInspection
│      │  │  │      GoldenTemplateComparison.cs
│      │  │  │      GoldenTemplateComparisonForm.cs
│      │  │  │      GoldenTemplateComparisonForm.Designer.cs
│      │  │  │      GoldenTemplateComparisonForm.resx
│      │  │  │      GoldenTemplateComparisonUI.cs
│      │  │  │      GoldenTemplateComparisonUI.Designer.cs
│      │  │  │      GoldenTemplateComparisonUI.resx
│      │  │  │      GoldenTemplateParamterUI.cs
│      │  │  │      GoldenTemplateParamterUI.Designer.cs
│      │  │  │      GoldenTemplateParamterUI.resx
│      │  │  │
│      │  │  ├─EdgeDetector
│      │  │  │      AdvancedEdgeDetector.cs
│      │  │  │      AdvancedEdgeDetectorParameterUI.cs
│      │  │  │      AdvancedEdgeDetectorParameterUI.Designer.cs
│      │  │  │      AdvancedEdgeDetectorParameterUI.resx
│      │  │  │      EdgeDetectorForm.cs
│      │  │  │      EdgeDetectorForm.Designer.cs
│      │  │  │      EdgeDetectorForm.resx
│      │  │  │      EdgeDetectorUI.cs
│      │  │  │      EdgeDetectorUI.Designer.cs
│      │  │  │      EdgeDetectorUI.resx
│      │  │  │      SimpleEdgeDetector.cs
│      │  │  │      SimpleEdgeDetectorParameterUI.cs
│      │  │  │      SimpleEdgeDetectorParameterUI.Designer.cs
│      │  │  │      SimpleEdgeDetectorParameterUI.resx
│      │  │  │
│      │  │  ├─FindCircularEdge
│      │  │  │      CircularEdgeFinder.cs
│      │  │  │      CircularEdgeFinderForm.cs
│      │  │  │      CircularEdgeFinderForm.Designer.cs
│      │  │  │      CircularEdgeFinderForm.resx
│      │  │  │      CircularEdgeParameterUI.cs
│      │  │  │      CircularEdgeParameterUI.designer.cs
│      │  │  │      CircularEdgeParameterUI.resx
│      │  │  │      ImgProcessCircularEdge.cs
│      │  │  │      ImgProcessCircularEdge.designer.cs
│      │  │  │      ImgProcessCircularEdge.resx
│      │  │  │
│      │  │  ├─FindLineEdge
│      │  │  │      GetLineEndPoint.cs
│      │  │  │      GetLineStartPoint.cs
│      │  │  │      ImgProcessLineEdge.cs
│      │  │  │      ImgProcessLineEdge.designer.cs
│      │  │  │      ImgProcessLineEdge.resx
│      │  │  │      LineEdgeFinder.cs
│      │  │  │      LineEdgeFinderForm.cs
│      │  │  │      LineEdgeFinderForm.Designer.cs
│      │  │  │      LineEdgeFinderForm.resx
│      │  │  │      LineEdgeParameterUI.cs
│      │  │  │      LineEdgeParameterUI.designer.cs
│      │  │  │      LineEdgeParameterUI.resx
│      │  │  │
│      │  │  ├─Frame
│      │  │  │      ReferenceFrame.cs
│      │  │  │      RefFrameControl.cs
│      │  │  │      RefFrameControl.Designer.cs
│      │  │  │      RefFrameControl.resx
│      │  │  │
│      │  │  ├─GeometricEdgePatternMatch
│      │  │  │      GeometricEdgeBasedPatternMatcherForm.cs
│      │  │  │      GeometricEdgeBasedPatternMatcherForm.Designer.cs
│      │  │  │      GeometricEdgeBasedPatternMatcherForm.resx
│      │  │  │      GeometricEdgePatternMatcher.cs
│      │  │  │      GeometricEdgePatternMatchParameterUI.cs
│      │  │  │      GeometricEdgePatternMatchParameterUI.Designer.cs
│      │  │  │      GeometricEdgePatternMatchParameterUI.resx
│      │  │  │      ImgProcessGeometricEdgePatternMatch.cs
│      │  │  │      ImgProcessGeometricEdgePatternMatch.Designer.cs
│      │  │  │      ImgProcessGeometricEdgePatternMatch.resx
│      │  │  │
│      │  │  ├─GetValue
│      │  │  │      BuildPointData.cs
│      │  │  │      GetMaxValue.cs
│      │  │  │      GetMinValue.cs
│      │  │  │      GetValue.cs
│      │  │  │
│      │  │  ├─GrayLookupTable
│      │  │  │      GrayLookupTable.cs
│      │  │  │      GrayLookupTableForm.cs
│      │  │  │      GrayLookupTableForm.designer.cs
│      │  │  │      GrayLookupTableForm.resx
│      │  │  │      ImgProcessGrayLookupTable.cs
│      │  │  │      ImgProcessGrayLookupTable.designer.cs
│      │  │  │      ImgProcessGrayLookupTable.resx
│      │  │  │
│      │  │  ├─GrayMorthology
│      │  │  │      GrayMorthology.cs
│      │  │  │      GrayMorthologyForm.cs
│      │  │  │      GrayMorthologyForm.designer.cs
│      │  │  │      GrayMorthologyForm.resx
│      │  │  │      ImgProcessGrayMorthology.cs
│      │  │  │      ImgProcessGrayMorthology.designer.cs
│      │  │  │      ImgProcessGrayMorthology.resx
│      │  │  │
│      │  │  ├─HistogramCal
│      │  │  │      HistogramCal.cs
│      │  │  │      HistogramCalSettingForm.cs
│      │  │  │      HistogramCalSettingForm.designer.cs
│      │  │  │      HistogramCalSettingForm.resx
│      │  │  │      ImgProcessHistogramCal.cs
│      │  │  │      ImgProcessHistogramCal.designer.cs
│      │  │  │      ImgProcessHistogramCal.resx
│      │  │  │
│      │  │  ├─ImgSharpness
│      │  │  │      ImgProcessImgSharpness.cs
│      │  │  │      ImgProcessImgSharpness.Designer.cs
│      │  │  │      ImgProcessImgSharpness.resx
│      │  │  │      ImgSharpness.cs
│      │  │  │      ImgSharpnessForm.cs
│      │  │  │      ImgSharpnessForm.Designer.cs
│      │  │  │      ImgSharpnessForm.resx
│      │  │  │
│      │  │  ├─LinesCombination
│      │  │  │      DistanceOfTwoParallelLines.cs
│      │  │  │      LineBetweenTwoLine.cs
│      │  │  │
│      │  │  ├─LocationFromLineCircle
│      │  │  │      GetAngle.cs
│      │  │  │      GetIntersection.cs
│      │  │  │      PerpendicularLine.cs
│      │  │  │
│      │  │  ├─Morthology
│      │  │  │      ImgProcessMorthology.cs
│      │  │  │      ImgProcessMorthology.designer.cs
│      │  │  │      ImgProcessMorthology.resx
│      │  │  │      Morthology.cs
│      │  │  │      MorthologyForm.cs
│      │  │  │      MorthologyForm.designer.cs
│      │  │  │      MorthologyForm.resx
│      │  │  │
│      │  │  ├─MultiPatternMatch
│      │  │  │      ImgProcessMultiPatternMatch.cs
│      │  │  │      ImgProcessMultiPatternMatch.Designer.cs
│      │  │  │      ImgProcessMultiPatternMatch.resx
│      │  │  │      MultiPatternMatch.cs
│      │  │  │      MultiPatternMatcherForm.cs
│      │  │  │      MultiPatternMatcherForm.Designer.cs
│      │  │  │      MultiPatternMatcherForm.resx
│      │  │  │
│      │  │  ├─OCR
│      │  │  │      ImgProcessOCRReader.cs
│      │  │  │      ImgProcessOCRReader.Designer.cs
│      │  │  │      ImgProcessOCRReader.resx
│      │  │  │      OCRReader.cs
│      │  │  │      OCRReaderForm.cs
│      │  │  │      OCRReaderForm.Designer.cs
│      │  │  │      OCRReaderForm.resx
│      │  │  │
│      │  │  ├─ParticleAnalysis
│      │  │  │      ImgProcessParticleAnalysis.cs
│      │  │  │      ImgProcessParticleAnalysis.designer.cs
│      │  │  │      ImgProcessParticleAnalysis.resx
│      │  │  │      ParticleAnalysis.cs
│      │  │  │      ParticleAnalysisForm.cs
│      │  │  │      ParticleAnalysisForm.designer.cs
│      │  │  │      ParticleAnalysisForm.resx
│      │  │  │
│      │  │  ├─ParticleFilter
│      │  │  │      ImgProcessParticleFilter.cs
│      │  │  │      ImgProcessParticleFilter.designer.cs
│      │  │  │      ImgProcessParticleFilter.resx
│      │  │  │      ParticleFilter.cs
│      │  │  │      ParticleFilterForm.cs
│      │  │  │      ParticleFilterForm.designer.cs
│      │  │  │      ParticleFilterForm.resx
│      │  │  │
│      │  │  ├─PatternMatch
│      │  │  │      ImgProcessPatternMatch.cs
│      │  │  │      ImgProcessPatternMatch.designer.cs
│      │  │  │      ImgProcessPatternMatch.resx
│      │  │  │      PatternMatcher.cs
│      │  │  │      PatternMatcherForm.cs
│      │  │  │      PatternMatcherForm.Designer.cs
│      │  │  │      PatternMatcherForm.resx
│      │  │  │      PatternMatchParameterUI.cs
│      │  │  │      PatternMatchParameterUI.designer.cs
│      │  │  │      PatternMatchParameterUI.resx
│      │  │  │
│      │  │  ├─PointsCombination
│      │  │  │      CenterOfPoints.cs
│      │  │  │      DistanceOfTwoPoints.cs
│      │  │  │      EllipseFit.cs
│      │  │  │      GetPoint.cs
│      │  │  │      GetRotatedRectangleContourFromFourCorners.cs
│      │  │  │      LineBuiltByMultiPoints.cs
│      │  │  │      LineBuiltByTwoPoints.cs
│      │  │  │
│      │  │  ├─QRCode
│      │  │  │      QrCodeReader.cs
│      │  │  │      QrCodeReaderSettingForm.cs
│      │  │  │      QrCodeReaderSettingForm.Designer.cs
│      │  │  │      QrCodeReaderSettingForm.resx
│      │  │  │      QRReaderParameterUI.cs
│      │  │  │      QRReaderParameterUI.Designer.cs
│      │  │  │      QRReaderParameterUI.resx
│      │  │  │      QRReaderUI.cs
│      │  │  │      QRReaderUI.Designer.cs
│      │  │  │      QRReaderUI.resx
│      │  │  │
│      │  │  ├─Quantify
│      │  │  │      ImgProcessQuantify.cs
│      │  │  │      ImgProcessQuantify.Designer.cs
│      │  │  │      ImgProcessQuantify.resx
│      │  │  │      Quantify.cs
│      │  │  │      QuantifyForm.cs
│      │  │  │      QuantifyForm.Designer.cs
│      │  │  │      QuantifyForm.resx
│      │  │  │      QuantifyParameterUI.cs
│      │  │  │      QuantifyParameterUI.Designer.cs
│      │  │  │      QuantifyParameterUI.resx
│      │  │  │
│      │  │  ├─Rotate
│      │  │  │      ImageRotation.cs
│      │  │  │      ImageRotationSettingForm.cs
│      │  │  │      ImageRotationSettingForm.Designer.cs
│      │  │  │      ImageRotationSettingForm.resx
│      │  │  │      ImgProcessRotation.cs
│      │  │  │      ImgProcessRotation.Designer.cs
│      │  │  │      ImgProcessRotation.resx
│      │  │  │
│      │  │  ├─SharedMultiPatternMatch
│      │  │  │      ImgProcessSharedMultiPatternMatch.cs
│      │  │  │      ImgProcessSharedMultiPatternMatch.Designer.cs
│      │  │  │      ImgProcessSharedMultiPatternMatch.resx
│      │  │  │      SharedMultiPatternMatch.cs
│      │  │  │      SharedMultiPatternMatcherForm.cs
│      │  │  │      SharedMultiPatternMatcherForm.Designer.cs
│      │  │  │      SharedMultiPatternMatcherForm.resx
│      │  │  │
│      │  │  ├─Threshold
│      │  │  │      ImgProcessThreshold.cs
│      │  │  │      ImgProcessThreshold.Designer.cs
│      │  │  │      ImgProcessThreshold.resx
│      │  │  │      Threshold.cs
│      │  │  │      ThresholdForm.cs
│      │  │  │      ThresholdForm.Designer.cs
│      │  │  │      ThresholdForm.resx
│      │  │  │
│      │  │  └─VarCalculation
│      │  │          ImgProcessVarCalculation.cs
│      │  │          ImgProcessVarCalculation.Designer.cs
│      │  │          ImgProcessVarCalculation.resx
│      │  │          VarCalculationForm.cs
│      │  │          VarCalculationForm.Designer.cs
│      │  │          VarCalculationForm.resx
│      │  │          varCalculator.cs
│      │  │          VarCalculatorFor2.cs
│      │  │
│      │  ├─CCD_Light
│      │  │  │  CcdBasicFunctionUI.cs
│      │  │  │  CcdBasicFunctionUI.designer.cs
│      │  │  │  CcdBasicFunctionUI.resx
│      │  │  │  CcdExpTimeUI.cs
│      │  │  │  CcdExpTimeUI.designer.cs
│      │  │  │  CcdExpTimeUI.resx
│      │  │  │  CCD_Light_Modual.cs
│      │  │  │  LightIntensityUI.cs
│      │  │  │  LightIntensityUI.designer.cs
│      │  │  │  LightIntensityUI.resx
│      │  │  │
│      │  │  ├─CCD
│      │  │  │      CameraBase.cs
│      │  │  │      CameraFunction_UI.cs
│      │  │  │      HikCamera.cs
│      │  │  │      PylonCamera_V61.cs
│      │  │  │      PylonCamera_V62.cs
│      │  │  │      VirtualCamera.cs
│      │  │  │
│      │  │  ├─Lens
│      │  │  │  │  ComputarLens_Controller.cs
│      │  │  │  │  LensControlUI.cs
│      │  │  │  │  LensControlUI.Designer.cs
│      │  │  │  │  LensControlUI.resx
│      │  │  │  │
│      │  │  │  └─ComputarUSB
│      │  │  │          ConfigVal.cs
│      │  │  │          DevAddr.cs
│      │  │  │          LensCtrl.cs
│      │  │  │          SLABCP2112.cs
│      │  │  │          UsbCtrl.cs
│      │  │  │
│      │  │  └─Light
│      │  │          LightController.cs
│      │  │          LightControllerList.cs
│      │  │          NaroLightController.cs
│      │  │          OPTController.cs
│      │  │          OPTControllerAPI.cs
│      │  │          VirtualLightController.cs
│      │  │
│      │  ├─CombinationUse
│      │  │      TryGroup.cs
│      │  │
│      │  ├─NIViewer
│      │  │      NIViewer.cs
│      │  │      NIViewer.Designer.cs
│      │  │      NIViewer.resx
│      │  │
│      │  ├─ProcessSessionBuilder
│      │  │      InputConstructorDataForm.cs
│      │  │      InputConstructorDataForm.Designer.cs
│      │  │      InputConstructorDataForm.resx
│      │  │      InputConstructorDataForm_ArrayInput.cs
│      │  │      InputConstructorDataForm_ArrayInput.Designer.cs
│      │  │      InputConstructorDataForm_ArrayInput.resx
│      │  │      ProcessSessionBuilder.cs
│      │  │      ProcessSessionBuilderUI.cs
│      │  │      ProcessSessionBuilderUI.Designer.cs
│      │  │      ProcessSessionBuilderUI.resx
│      │  │
│      │  ├─Properties
│      │  │      AssemblyInfo.cs
│      │  │      Resources.Designer.cs
│      │  │      Resources.resx
│      │  │      Settings.Designer.cs
│      │  │      Settings.settings
│      │  │
│      │  └─Resources
│      │      │  icon-viewer-back.png
│      │      │  icon-viewer-expand.png
│      │      │  icon-viewer-grab.png
│      │      │  icon-viewer-link.png
│      │      │  icon-viewer-live.png
│      │      │  icon-viewer-open.png
│      │      │  icon-viewer-out.png
│      │      │  icon-viewer-pause.png
│      │      │  icon-viewer-save.png
│      │      │  icon-viewer-snap.png
│      │      │  icon-viewer-stop.png
│      │      │  icon-viewer-view.png
│      │      │
│      │      └─Language
│      │              CcdBasicFunctionUI.en-US.resx
│      │              CcdBasicFunctionUI.zh-TW.resx
│      │              CcdExpTimeUI.en-US.resx
│      │              CcdExpTimeUI.zh-TW.resx
│      │              ProcessSessionBuilderUI.en-US.resx
│      │              ProcessSessionBuilderUI.zh-TW.resx
│      │
│      ├─mtd-share-lib-mtdframework
│      │  │  Language.cs
│      │  │  MtdEquipmentBase.cs
│      │  │  MtdFormBase.cs
│      │  │  MtdFormBase.Designer.cs
│      │  │  MtdFormBase.resx
│      │  │  MtdFramework.csproj
│      │  │  MtdOpForm.cs
│      │  │  MtdOpForm.Designer.cs
│      │  │  MtdOpForm.resx
│      │  │  pingme.txt
│      │  │
│      │  ├─ErrorHandle
│      │  │      AlarmState.cs
│      │  │      DigitalTwinErrorServer.cs
│      │  │      DigitalTwinErrorTcp.cs
│      │  │      ErrMsg.cs
│      │  │      ErrMsg.resx
│      │  │      ErrorTable.cs
│      │  │
│      │  ├─iconResource
│      │  │      .nomedia
│      │  │      Basic-Lock-icon32.png
│      │  │      Basic-Unlock-icon32.png
│      │  │      Home-icon32.png
│      │  │      Media-Controls-Force-Play-icon48.png
│      │  │      Media-Controls-Pause-icon48.png
│      │  │      Media-Controls-Play-icon48.png
│      │  │      Media-Controls-Stop-icon48.png
│      │  │      MTD Logo s1.png
│      │  │      share.png
│      │  │
│      │  ├─MachineLamp
│      │  │      MachineLamp.cs
│      │  │
│      │  ├─PhysicalButton
│      │  │      PhysicalButton.cs
│      │  │
│      │  ├─Properties
│      │  │      AssemblyInfo.cs
│      │  │      Resources.Designer.cs
│      │  │      Resources.resx
│      │  │      Settings.Designer.cs
│      │  │      Settings.settings
│      │  │
│      │  ├─Resources
│      │  │      MtdEquipmentBase.en-US.resx
│      │  │      MtdEquipmentBase.zh-TW.resx
│      │  │      MtdFormBase.en-US.resx
│      │  │      MtdFormBase.zh-TW.resx
│      │  │      MtdOpForm.en-US.resx
│      │  │      MtdOpForm.zh-TW.resx
│      │  │
│      │  └─SystemStateCheck
│      │          SystemChcek.cs
│      │
│      ├─mtd-share-lib-mtdlibrary
│      │  │  ConfigBase.cs
│      │  │  Coordinates.cs
│      │  │  DateDayNight.cs
│      │  │  ErrorInfo.cs
│      │  │  InvokeAction.cs
│      │  │  MessageLog.cs
│      │  │  MtdLibrary.csproj
│      │  │  TimeoutCnt.cs
│      │  │
│      │  ├─Athority
│      │  │      PassWordCheck.cs
│      │  │      PassWordCheck.designer.cs
│      │  │      PassWordCheck.resx
│      │  │
│      │  ├─AutoInitial
│      │  │      AutoInit.cs
│      │  │
│      │  ├─BasicForm
│      │  │      AuthorityForm.cs
│      │  │      AuthorityForm.Designer.cs
│      │  │      AuthorityForm.resx
│      │  │      InputBox.cs
│      │  │      InputBox.designer.cs
│      │  │      InputBox.resx
│      │  │      InputTextForm.cs
│      │  │      InputTextForm.designer.cs
│      │  │      InputTextForm.resx
│      │  │      PasswordForm.cs
│      │  │      PasswordForm.Designer.cs
│      │  │      PasswordForm.resx
│      │  │
│      │  ├─CPK
│      │  │      CalculationCPK_PPK.cs
│      │  │      CalculationCPK_UI.cs
│      │  │      CalculationCPK_UI.Designer.cs
│      │  │      CalculationCPK_UI.resx
│      │  │
│      │  ├─DataProcessing
│      │  │      CTcounter.cs
│      │  │      ProductNumberCounter.cs
│      │  │
│      │  ├─Judge
│      │  │      Judge.cs
│      │  │      ReadConditionsFile.cs
│      │  │
│      │  ├─MathMethods
│      │  │      MathCalculation.cs
│      │  │
│      │  ├─Message
│      │  │      FloatingMessage.cs
│      │  │      FloatingMessage.resx
│      │  │
│      │  ├─MtdInterface
│      │  │      IDIO.cs
│      │  │      IMotionTable.cs
│      │  │      IMtdEquipmentBase.cs
│      │  │      IRobot.cs
│      │  │      ISystemCheck.cs
│      │  │
│      │  ├─Properties
│      │  │      AssemblyInfo.cs
│      │  │      Resources.Designer.cs
│      │  │      Resources.resx
│      │  │      Settings.Designer.cs
│      │  │      Settings.settings
│      │  │
│      │  └─Resources
│      │          ErrorInfo.en-US.resx
│      │          ErrorInfo.zh-TW.resx
│      │
│      ├─mtd-share-lib-mtdstatemachine
│      │  │  MtdStateMachine.csproj
│      │  │
│      │  ├─Base
│      │  │      ThreadStateMachine.cs
│      │  │      ThreadStepRun.cs
│      │  │      ThreadStepRunUI.cs
│      │  │      ThreadStepRunUI.designer.cs
│      │  │      ThreadStepRunUI.resx
│      │  │
│      │  ├─Properties
│      │  │      AssemblyInfo.cs
│      │  │      Resources.Designer.cs
│      │  │      Resources.resx
│      │  │      Settings.Designer.cs
│      │  │      Settings.settings
│      │  │
│      │  └─Resources
│      │          ThreadStepRunUI.en-US.resx
│      │          ThreadStepRunUI.zh-TW.resx
│      │
│      ├─mtd-share-lib-robotuilibrary
│      │  ├─EpsonRCCode
│      │  │      DigitalTwin.prg
│      │  │      ForceMethods.prg
│      │  │      Main.prg
│      │  │      PathCheck.prg
│      │  │      PositionFile.prg
│      │  │
│      │  └─RobotUiLibrary
│      │      ├─RobotUiLibrary
│      │      │  │  EpsonRobot.cs
│      │      │  │  ForceRelaxSelectionForm.cs
│      │      │  │  ForceRelaxSelectionForm.Designer.cs
│      │      │  │  ForceRelaxSelectionForm.resx
│      │      │  │  NachiRobot.cs
│      │      │  │  RobotBase.cs
│      │      │  │  RobotPositionAdjusterUI.cs
│      │      │  │  RobotPositionAdjusterUI.Designer.cs
│      │      │  │  RobotPositionAdjusterUI.resx
│      │      │  │  RobotPositionTuner.cs
│      │      │  │  RobotPositionTunerUI.cs
│      │      │  │  RobotPositionTunerUI.Designer.cs
│      │      │  │  RobotPositionTunerUI.resx
│      │      │  │  RobotProperty.cs
│      │      │  │  RobotSetting.cs
│      │      │  │  RobotUIControl.cs
│      │      │  │  RobotUIControl.Designer.cs
│      │      │  │  RobotUIControl.resx
│      │      │  │  RobotUiLibrary.csproj
│      │      │  │  TcpIPCommunication.cs
│      │      │  │  VirtualRobot.cs
│      │      │  │
│      │      │  ├─AutoInitial
│      │      │  │      AutoInitialRobot.cs
│      │      │  │
│      │      │  ├─FTP
│      │      │  │      FtpExtension.cs
│      │      │  │      FtpWebRequest.cs
│      │      │  │
│      │      │  ├─Properties
│      │      │  │      AssemblyInfo.cs
│      │      │  │
│      │      │  ├─Resources
│      │      │  │      RobotUIControl.en-US.resx
│      │      │  │      RobotUIControl.zh-TW.resx
│      │      │  │
│      │      │  └─RoutePlanner
│      │      │          PointNodeCreator.cs
│      │      │          RobotPathManager.cs
│      │      │          RoutePlanner.cs
│      │      │
│      │      └─RobotUITest
│      │          │  Program.cs
│      │          │  RobotPathCreator.cs
│      │          │  RobotUITest.csproj
│      │          │  RobotUI_Example.cs
│      │          │  RobotUI_Example.Designer.cs
│      │          │  RobotUI_Example.resx
│      │          │
│      │          └─Properties
│      │                  AssemblyInfo.cs
│      │                  Resources.Designer.cs
│      │                  Resources.resx
│      │                  Settings.Designer.cs
│      │                  Settings.settings
│      │
│      ├─mtd-share-lib-robotuilibrary_BK
│      │  ├─EpsonRCCode
│      │  │      DigitalTwin.prg
│      │  │      ForceMethods.prg
│      │  │      Main.prg
│      │  │      PathCheck.prg
│      │  │
│      │  └─RobotUiLibrary
│      │      ├─RobotUiLibrary
│      │      │  │  EpsonRobot.cs
│      │      │  │  ForceRelaxSelectionForm.cs
│      │      │  │  ForceRelaxSelectionForm.Designer.cs
│      │      │  │  ForceRelaxSelectionForm.resx
│      │      │  │  NachiRobot.cs
│      │      │  │  RobotBase.cs
│      │      │  │  RobotPositionAdjusterUI.cs
│      │      │  │  RobotPositionAdjusterUI.Designer.cs
│      │      │  │  RobotPositionAdjusterUI.resx
│      │      │  │  RobotPositionTuner.cs
│      │      │  │  RobotPositionTunerUI.cs
│      │      │  │  RobotPositionTunerUI.Designer.cs
│      │      │  │  RobotPositionTunerUI.resx
│      │      │  │  RobotProperty.cs
│      │      │  │  RobotSetting.cs
│      │      │  │  RobotUIControl.cs
│      │      │  │  RobotUIControl.Designer.cs
│      │      │  │  RobotUIControl.resx
│      │      │  │  RobotUiLibrary.csproj
│      │      │  │  TcpIPCommunication.cs
│      │      │  │  VirtualRobot.cs
│      │      │  │
│      │      │  ├─AutoInitial
│      │      │  │      AutoInitialRobot.cs
│      │      │  │
│      │      │  ├─FTP
│      │      │  │      FtpExtension.cs
│      │      │  │      FtpWebRequest.cs
│      │      │  │
│      │      │  ├─Properties
│      │      │  │      AssemblyInfo.cs
│      │      │  │
│      │      │  ├─Resources
│      │      │  │      RobotUIControl.en-US.resx
│      │      │  │      RobotUIControl.zh-TW.resx
│      │      │  │
│      │      │  └─RoutePlanner
│      │      │          PointNodeCreator.cs
│      │      │          RobotPathManager.cs
│      │      │          RoutePlanner.cs
│      │      │
│      │      └─RobotUITest
│      │          │  Program.cs
│      │          │  RobotPathCreator.cs
│      │          │  RobotUITest.csproj
│      │          │  RobotUI_Example.cs
│      │          │  RobotUI_Example.Designer.cs
│      │          │  RobotUI_Example.resx
│      │          │
│      │          └─Properties
│      │                  AssemblyInfo.cs
│      │                  Resources.Designer.cs
│      │                  Resources.resx
│      │                  Settings.Designer.cs
│      │                  Settings.settings
│      │
│      ├─MtdEditor.Library.VisionAlignment
│      │  │  AlignmentLog.cs
│      │  │  MtdVisionAlignment.csproj
│      │  │
│      │  ├─Controller
│      │  │  │  AbsEyeCalib.cs
│      │  │  │  AbsEyeHandAlignment.cs
│      │  │  │  EyeInHandAlignment.cs
│      │  │  │  EyeToHandAlignment.cs
│      │  │  │  EyeToTargetAlignment.cs
│      │  │  │  HandEyeCalibPythonManager.cs
│      │  │  │  IAlignment.cs
│      │  │  │
│      │  │  └─CoordAlign
│      │  │          EyeInHandCoordinateAlign.cs
│      │  │
│      │  ├─Data
│      │  │      AbsCalibData.cs
│      │  │      ConvertToString.cs
│      │  │      EyeCoordData.cs
│      │  │      EyeInHandAlignCoordData.cs
│      │  │      EyeInHandData.cs
│      │  │      EyeToHandData.cs
│      │  │      EyeToTargetData.cs
│      │  │      HandEyeData.cs
│      │  │      MotionPoint.cs
│      │  │
│      │  ├─EnumType
│      │  │      CalculationResult.cs
│      │  │      Plane.cs
│      │  │      RotatDirection.cs
│      │  │      VisionAlignmentType.cs
│      │  │
│      │  ├─ExecutePython
│      │  │  │  ProcessManager.cs
│      │  │  │  PythonCmdManager.cs
│      │  │  │
│      │  │  └─HandEyeCalib
│      │  │          CameraHandCalib.cs
│      │  │          CameraHandCalibParameter.cs
│      │  │          CameraInHandCalib.cs
│      │  │          CameraToHandCalib.cs
│      │  │          eCalibBoardType.cs
│      │  │
│      │  ├─ImgProcForCalib
│      │  │      FormVisionCalib.cs
│      │  │      FormVisionCalib.Designer.cs
│      │  │      FormVisionCalib.resx
│      │  │      FormVisionCoordAlign.cs
│      │  │      FormVisionCoordAlign.Designer.cs
│      │  │      FormVisionCoordAlign.resx
│      │  │      ImgProc.cs
│      │  │      ImgProcStandardMark.cs
│      │  │
│      │  ├─Properties
│      │  │      AssemblyInfo.cs
│      │  │
│      │  ├─PythonTool
│      │  │  └─HandEyeCalib
│      │  │      │  AbsHandEyeCalib.py
│      │  │      │  CalibEnum.py
│      │  │      │  Camera.py
│      │  │      │  Coord.py
│      │  │      │  EyeInHandCalib.py
│      │  │      │  EyeToHandCalib.py
│      │  │      │  HandEyeCalibManager.py
│      │  │      │  ShowPosition.py
│      │  │      │  Test_CameraCalib.py
│      │  │      │
│      │  │      ├─CalibBoard
│      │  │      │  │  CaptureCalibPattern.py
│      │  │      │  │  SearchGrids.py
│      │  │      │  │
│      │  │      │  └─__pycache__
│      │  │      │          CaptureCalibPattern.cpython-39.pyc
│      │  │      │          SearchGrids.cpython-39.pyc
│      │  │      │
│      │  │      └─__pycache__
│      │  │              AbsHandEyeCalib.cpython-39.pyc
│      │  │              CalibEnum.cpython-39.pyc
│      │  │              EyeInHandCalib.cpython-39.pyc
│      │  │              EyeToHandCalib.cpython-39.pyc
│      │  │
│      │  └─UserController
│      │      │  BaseFormLightCamera.cs
│      │      │  BaseFormLightCamera.designer.cs
│      │      │  BaseFormLightCamera.resx
│      │      │  HandEyeImgProcess.cs
│      │      │  HandEyeImgProcess.designer.cs
│      │      │  HandEyeImgProcess.resx
│      │      │  TablePositionUI.cs
│      │      │  TablePositionUI.designer.cs
│      │      │  TablePositionUI.resx
│      │      │  UserControllerDelegate.cs
│      │      │
│      │      └─HandEye
│      │          │  AbsCalibUI.cs
│      │          │  AbsCalibUI.Designer.cs
│      │          │  AbsCalibUI.resx
│      │          │  EyeHandUI.cs
│      │          │  EyeHandUI.Designer.cs
│      │          │  EyeHandUI.resx
│      │          │  FormAddFiducailFeature.cs
│      │          │  FormAddFiducailFeature.designer.cs
│      │          │  FormAddFiducailFeature.resx
│      │          │  FormHandEyeCalibration.cs
│      │          │  FormHandEyeCalibration.designer.cs
│      │          │  FormHandEyeCalibration.resx
│      │          │  FormNewFiducialValue.cs
│      │          │  FormNewFiducialValue.designer.cs
│      │          │  FormNewFiducialValue.resx
│      │          │
│      │          ├─AutoCalibUI
│      │          │      AutoEyeHandCalib.cs
│      │          │      AutoEyeHandCalib.designer.cs
│      │          │      AutoEyeHandCalib.resx
│      │          │
│      │          ├─EyeInHand
│      │          │  │  EyeInHandUI.cs
│      │          │  │  EyeInHandUI.designer.cs
│      │          │  │  EyeInHandUI.resx
│      │          │  │  FormAddToolOffset.cs
│      │          │  │  FormAddToolOffset.designer.cs
│      │          │  │  FormAddToolOffset.resx
│      │          │  │  FormEyeInHandToolOffsetManager.cs
│      │          │  │  FormEyeInHandToolOffsetManager.designer.cs
│      │          │  │  FormEyeInHandToolOffsetManager.resx
│      │          │  │  FormSetToolOnHand.cs
│      │          │  │  FormSetToolOnHand.Designer.cs
│      │          │  │  FormSetToolOnHand.resx
│      │          │  │
│      │          │  └─CoordinateAlign
│      │          │          AddMotionTablePointsUI.cs
│      │          │          AddMotionTablePointsUI.Designer.cs
│      │          │          AddMotionTablePointsUI.resx
│      │          │          FormAddCoodinate.cs
│      │          │          FormAddCoodinate.designer.cs
│      │          │          FormAddCoodinate.resx
│      │          │          FormEyeInHandCoordAlign.cs
│      │          │          FormEyeInHandCoordAlign.designer.cs
│      │          │          FormEyeInHandCoordAlign.resx
│      │          │          FormPhotoAndWorkPointsSetting.cs
│      │          │          FormPhotoAndWorkPointsSetting.Designer.cs
│      │          │          FormPhotoAndWorkPointsSetting.resx
│      │          │
│      │          └─EyeToTarget
│      │                  EyeToTargetUI.cs
│      │                  EyeToTargetUI.Designer.cs
│      │                  EyeToTargetUI.resx
│      │                  FormEoatToolManager.cs
│      │                  FormEoatToolManager.Designer.cs
│      │                  FormEoatToolManager.resx
│      │                  FormEyeToTargetCalibration.cs
│      │                  FormEyeToTargetCalibration.Designer.cs
│      │                  FormEyeToTargetCalibration.resx
│      │                  FormSetEOAT.cs
│      │                  FormSetEOAT.Designer.cs
│      │                  FormSetEOAT.resx
│      │
│      ├─MtdElectricCylinder
│      │  │  AutoInitialElecCylinder.cs
│      │  │  ElecCylinderFactory.cs
│      │  │  ElecCylinderTool.cs
│      │  │  MtdElectricCylinder.csproj
│      │  │
│      │  ├─Controller
│      │  │      ElecCylinderController.cs
│      │  │
│      │  ├─Modbus
│      │  │      AbsCylinderModbus.cs
│      │  │      ElecCylinderModbus.cs
│      │  │      IElecCylinderModbus.cs
│      │  │      VirtualModbus.cs
│      │  │
│      │  ├─Properties
│      │  │      AssemblyInfo.cs
│      │  │
│      │  └─UserInterface
│      │          ElecCylinderUI.cs
│      │          ElecCylinderUI.Designer.cs
│      │          ElecCylinderUI.resx
│      │          FormPoints.cs
│      │          FormPoints.Designer.cs
│      │          FormPoints.resx
│      │          FormSetting.cs
│      │          FormSetting.Designer.cs
│      │          FormSetting.resx
│      │
│      ├─MtdElectricGripper
│      │  │  AutoInitialGripper.cs
│      │  │  GripperFactory.cs
│      │  │  GripperTool.cs
│      │  │  MtdElectricGripper.csproj
│      │  │
│      │  ├─Controller
│      │  │      DigitalTwinGripperPosTcp.cs
│      │  │      GripperController.cs
│      │  │
│      │  ├─Modbus
│      │  │      AbsGripperModbus.cs
│      │  │      GripperModbus.cs
│      │  │      IGripperModbus.cs
│      │  │      VirtualModbus.cs
│      │  │
│      │  ├─Properties
│      │  │      AssemblyInfo.cs
│      │  │
│      │  ├─Resources
│      │  │  └─Language
│      │  │          FormGripperPoint.en-US.resx
│      │  │          FormGripperPoint.zh-TW.resx
│      │  │          FormSetting.en-US.resx
│      │  │          FormSetting.zh-TW.resx
│      │  │          GripperUI.en-US.resx
│      │  │          GripperUI.zh-TW.resx
│      │  │
│      │  └─UserInterface
│      │          FormGripperPoint.cs
│      │          FormGripperPoint.Designer.cs
│      │          FormGripperPoint.resx
│      │          FormPoints.cs
│      │          FormPoints.Designer.cs
│      │          FormPoints.resx
│      │          FormSetting.cs
│      │          FormSetting.Designer.cs
│      │          FormSetting.resx
│      │          GripperUI.cs
│      │          GripperUI.Designer.cs
│      │          GripperUI.resx
│      │
│      ├─MtdLibrary.Data
│      │  │  AppConfiguration.cs
│      │  │  MtdLibrary.Data.csproj
│      │  │
│      │  ├─Attributes
│      │  │      IniSettingAttribute.cs
│      │  │      MtdXmlAttribute.cs
│      │  │
│      │  ├─BasicAndSystem
│      │  │      BasicDataStructures.cs
│      │  │      BasicDelegate.cs
│      │  │      BasicEnum.cs
│      │  │      ErrorEnum.cs
│      │  │      ModbusRtuReturnData.cs
│      │  │      SystemEnum.cs
│      │  │
│      │  ├─Error
│      │  │      ErrInfo.cs
│      │  │
│      │  ├─Hradware
│      │  │  │  GripperData.cs
│      │  │  │  HardwareEnum.cs
│      │  │  │  HwReturnData.cs
│      │  │  │  IniSettingAttribute.cs
│      │  │  │  IOData.cs
│      │  │  │  PointXmlData.cs
│      │  │  │  SerialPortSetting.cs
│      │  │  │
│      │  │  ├─ElectricCylinder
│      │  │  │      ElecCylinderData.cs
│      │  │  │      ElecCylinderDelegate.cs
│      │  │  │      ElecCylinderPoint.cs
│      │  │  │      ElecCylinderSetting.cs
│      │  │  │
│      │  │  ├─Gripper
│      │  │  │      GripperData.cs
│      │  │  │      GripperDelegate.cs
│      │  │  │      GripperPoint.cs
│      │  │  │      GripperReturnData.cs
│      │  │  │      GripperSetting.cs
│      │  │  │
│      │  │  ├─MotionTable
│      │  │  │      MotionPoint.cs
│      │  │  │      MotionTableDelegate.cs
│      │  │  │      MotionTableException.cs
│      │  │  │      PathStatusData.cs
│      │  │  │
│      │  │  └─Motor
│      │  │          MotionCardSetting.cs
│      │  │          MotorDelegate.cs
│      │  │          MotorEnum.cs
│      │  │          MotorException.cs
│      │  │          MotorGroupSetting.cs
│      │  │          MotorIo.cs
│      │  │          MotorPoint.cs
│      │  │          MotorSetting.cs
│      │  │
│      │  ├─MqttData
│      │  │  │  MqttEnum.cs
│      │  │  │
│      │  │  └─CyberClone
│      │  │          CyberCloneActionStatusFormat.cs
│      │  │          CyberCloneAnalogFormat.cs
│      │  │          CyberCloneConfigFormat.cs
│      │  │          CyberCloneCoordinationFormat.cs
│      │  │          CyberCloneDeviceStatusFormat.cs
│      │  │          CyberCloneDigitalFormat.cs
│      │  │          CyberCloneEnum.cs
│      │  │          CyberCloneFiniteStateFormat.cs
│      │  │          CyberCloneSetting.cs
│      │  │          CyberCloneTestStatusFormat.cs
│      │  │          CyberCloneVersionWarningFormat.cs
│      │  │
│      │  └─Properties
│      │          AssemblyInfo.cs
│      │
│      ├─MtdLibrary.DisplayControl.Base
│      │  │  BaseCtlControl.cs
│      │  │  Language.cs
│      │  │  MtdConform.cs
│      │  │  MtdConform.Designer.cs
│      │  │  MtdConform.resx
│      │  │  MtdLibrary.DisplayControl.Base.csproj
│      │  │  MtdResourceManager.cs
│      │  │  MtdUserControlBase.cs
│      │  │  MtdUserControlBase.Designer.cs
│      │  │  MtdUserControlBase.resx
│      │  │  MtdViewFormBase.cs
│      │  │  MtdViewFormBase.Designer.cs
│      │  │  MtdViewFormBase.resx
│      │  │  UserInterfaceTool.cs
│      │  │
│      │  ├─BaseControls
│      │  │      CueProvider.cs
│      │  │      IBaseControl.cs
│      │  │      MtdGridviewColumnData.cs
│      │  │      MtdViewButton.cs
│      │  │      MtdViewButton.Designer.cs
│      │  │      MtdViewButton.resx
│      │  │      MtdViewCheckBox.cs
│      │  │      MtdViewCheckBox.Designer.cs
│      │  │      MtdViewCheckedListBox.cs
│      │  │      MtdViewCheckedListBox.Designer.cs
│      │  │      MtdViewComboBox.cs
│      │  │      MtdViewComboBox.Designer.cs
│      │  │      MtdViewComboBox.resx
│      │  │      MtdViewDataGridview.cs
│      │  │      MtdViewDataGridview.Designer.cs
│      │  │      MtdViewDataGridview.resx
│      │  │      MtdViewFlowLayoutPanel.cs
│      │  │      MtdViewFlowLayoutPanel.Designer.cs
│      │  │      MtdViewFlowLayoutPanel.resx
│      │  │      MtdViewGroupBox.cs
│      │  │      MtdViewGroupBox.Designer.cs
│      │  │      MtdViewGroupBox.resx
│      │  │      MtdViewLabel.cs
│      │  │      MtdViewLabel.Designer.cs
│      │  │      MtdViewLabel.resx
│      │  │      MtdViewLayoutEmptyItem.cs
│      │  │      MtdViewLayoutEmptyItem.Designer.cs
│      │  │      MtdViewLayoutEmptyItem.resx
│      │  │      MtdViewListbox.cs
│      │  │      MtdViewListbox.Designer.cs
│      │  │      MtdViewMenuStrip.cs
│      │  │      MtdViewMenuStrip.Designer.cs
│      │  │      MtdViewNumericUpDown.cs
│      │  │      MtdViewNumericUpDown.Designer.cs
│      │  │      MtdViewNumericUpDown.resx
│      │  │      MtdViewOpacityPanel.cs
│      │  │      MtdViewOpacityPanel.Designer.cs
│      │  │      MtdViewPanel.cs
│      │  │      MtdViewPanel.Designer.cs
│      │  │      MtdViewPanel.resx
│      │  │      MtdViewPictureBox.cs
│      │  │      MtdViewPictureBox.Designer.cs
│      │  │      MtdViewRadioButton.cs
│      │  │      MtdViewRadioButton.Designer.cs
│      │  │      MtdViewRichTextBox.cs
│      │  │      MtdViewRichTextBox.Designer.cs
│      │  │      MtdViewTabControl.cs
│      │  │      MtdViewTabControl.Designer.cs
│      │  │      MtdViewTabControl.resx
│      │  │      MtdViewTextBox.cs
│      │  │      MtdViewTextBox.Designer.cs
│      │  │      MtdViewTextBox.resx
│      │  │      MtdViewToolStrip.cs
│      │  │      MtdViewToolStrip.Designer.cs
│      │  │      MtdViewToolStripItem.cs
│      │  │      MtdViewToolStripItem.Designer.cs
│      │  │
│      │  └─Properties
│      │          AssemblyInfo.cs
│      │
│      ├─MtdLibrary.MqttComm
│      │  │  CyberCloneClientController.cs
│      │  │  MqttClientPool.cs
│      │  │  MtdLibrary.MqttComm.csproj
│      │  │  XmlAndSettingCreater.cs
│      │  │  XmlValidator.cs
│      │  │
│      │  ├─CyberCloneUpload
│      │  │      AbsCyberCloneUpload.cs
│      │  │      CyberCloneUploadActionStatus.cs
│      │  │      CyberCloneUploadAnalog.cs
│      │  │      CyberCloneUploadConfig.cs
│      │  │      CyberCloneUploadCoordination.cs
│      │  │      CyberCloneUploadDeviceStatus.cs
│      │  │      CyberCloneUploadDigital.cs
│      │  │      CyberCloneUploadFiniteState.cs
│      │  │      CyberCloneUploadTestStatus.cs
│      │  │
│      │  └─Properties
│      │          AssemblyInfo.cs
│      │
│      ├─MtdLibrary.Tool
│      │  │  ExceptionLog.cs
│      │  │  IpProcessTool.cs
│      │  │  MtdLibrary.Tool.csproj
│      │  │  MtdXmlObject.cs
│      │  │
│      │  ├─Extensions
│      │  │      DataExtensions.cs
│      │  │      JsonExtension.cs
│      │  │      MtdModBus.cs
│      │  │      MtdMqttClient.cs
│      │  │      MtdRs232Extension.cs
│      │  │      MtdTaskExtensions.cs
│      │  │      SymbolExtensions.cs
│      │  │      XmlExtensions.cs
│      │  │
│      │  ├─Ini
│      │  │      IniCommon.cs
│      │  │      IniProcess.cs
│      │  │
│      │  ├─Properties
│      │  │      AssemblyInfo.cs
│      │  │
│      │  └─TCPSocket
│      │          AsyncTCPSocket.cs
│      │          ITCPSocket.cs
│      │          SyncTCPSocket.cs
│      │          TCPSocketServer.cs
│      │          TCPSocketSetting.cs
│      │          TcpStateObject.cs
│      │
│      ├─MtdMotionTableControl
│      │  │  AutoInitialMotionTable.cs
│      │  │  MotionTableFactory.cs
│      │  │  MtdMotionTableControl.csproj
│      │  │
│      │  ├─Controller
│      │  │      AbsMotionTableController.cs
│      │  │      MotorTableController.cs
│      │  │
│      │  ├─Properties
│      │  │      AssemblyInfo.cs
│      │  │
│      │  └─UserInterface
│      │      │  FormEnterPointName.cs
│      │      │  FormEnterPointName.Designer.cs
│      │      │  FormEnterPointName.resx
│      │      │  MotionTableUI.cs
│      │      │  MotionTableUI.Designer.cs
│      │      │  MotionTableUI.resx
│      │      │
│      │      └─Motor
│      │              FormMotorSeq.cs
│      │              FormMotorSeq.Designer.cs
│      │              FormMotorSeq.resx
│      │              MotionTableUI_Motor.cs
│      │              MotionTableUI_Motor.Designer.cs
│      │              MotionTableUI_Motor.resx
│      │
│      ├─MtdMotorControl
│      │  │  AutoInitialMotor.cs
│      │  │  MotorFactory.cs
│      │  │  MtdMotorControl.csproj
│      │  │
│      │  ├─Controller
│      │  │      DigitalTwinMorotPosTcp.cs
│      │  │      MotorController.cs
│      │  │      SyncMotorSetting.cs
│      │  │
│      │  ├─MotionCard
│      │  │      AbsMotionCard.cs
│      │  │      AdvanTechCard.cs
│      │  │      ICommMotionCard.cs
│      │  │      IGroupMotionCard.cs
│      │  │      VCMotionCard.cs
│      │  │      VirtualCard.cs
│      │  │
│      │  ├─Properties
│      │  │      AssemblyInfo.cs
│      │  │
│      │  ├─Resources
│      │  │  └─Language
│      │  │          FormGrpMotorSpdSetting.en-US.resx
│      │  │          FormGrpMotorSpdSetting.zh-TW.resx
│      │  │          FormMotorGroup.en-US.resx
│      │  │          FormMotorGroup.zh-TW.resx
│      │  │          FormMotorPoint.en-US.resx
│      │  │          FormMotorPoint.zh-TW.resx
│      │  │          FormMotorSetting.en-US.resx
│      │  │          FormMotorSetting.zh-TW.resx
│      │  │          MotorUI.en-US.resx
│      │  │          MotorUI.zh-TW.resx
│      │  │          MotorUI_Group.en-US.resx
│      │  │          MotorUI_Group.zh-TW.resx
│      │  │
│      │  └─UserInterface
│      │      │  FormGrpMotorSpdSetting.cs
│      │      │  FormGrpMotorSpdSetting.Designer.cs
│      │      │  FormGrpMotorSpdSetting.resx
│      │      │  FormMotorGroup.cs
│      │      │  FormMotorGroup.Designer.cs
│      │      │  FormMotorGroup.resx
│      │      │  FormMotorPoint.cs
│      │      │  FormMotorPoint.Designer.cs
│      │      │  FormMotorPoint.resx
│      │      │  FormMotorSetting.cs
│      │      │  FormMotorSetting.Designer.cs
│      │      │  FormMotorSetting.resx
│      │      │  Language.cs
│      │      │  MotorUI.cs
│      │      │  MotorUI.Designer.cs
│      │      │  MotorUI.resx
│      │      │  MotorUI_Group.cs
│      │      │  MotorUI_Group.Designer.cs
│      │      │  MotorUI_Group.resx
│      │      │
│      │      └─VirtualUI
│      │              VirtualMotorUI.cs
│      │              VirtualMotorUI.Designer.cs
│      │              VirtualMotorUI.resx
│      │
│      └─RobotMath
│          │  BasicAlgorithm.cs
│          │  DistanceReference.cs
│          │  ImagePos.cs
│          │  RobotMath.csproj
│          │  RobotMotionMath.cs
│          │  RobotPositionBase.cs
│          │  Vector2.cs
│          │  Vector3.cs
│          │
│          └─Properties
│                  AssemblyInfo.cs
│
└─AXM_AssemMachine_Para
    ├─AlignmentPara
    │  ├─CameraInRobotA
    │  │  └─AXM25
    │  │      ├─CableModule
    │  │      │      HandEyeCalib_CableModule.ini
    │  │      │      ImgProcSessionBuilder.ini
    │  │      │      ImgProcSessionParameter.ini
    │  │      │
    │  │      └─CatchCableModule
    │  │              ImgProcSessionBuilder.ini
    │  │              ImgProcSessionParameter.ini
    │  │
    │  ├─CameraInRobotB
    │  │  └─AXM25
    │  │      └─PCBModule
    │  │              HandEyeCalib_PCBModule.ini
    │  │              ImgProcSessionBuilder.ini
    │  │              ImgProcSessionParameter.ini
    │  │
    │  ├─CameraToHand
    │  │  └─AXM25
    │  │      └─CameraToRobotA
    │  │              HandEyeCalib_CameraToRobotA.ini
    │  │              ImgProcSessionBuilder.ini
    │  │              ImgProcSessionParameter.ini
    │  │
    │  └─CameraToHand_RobotA
    │      └─AXM25
    │          └─CheckCable
    │                  HandEyeCalib_CheckCable.ini
    │                  ImgProcSessionBuilder.ini
    │                  ImgProcSessionParameter.ini
    │
    ├─ImgCaptureManager_CameraInRobotA
    │  │  CaptureImageSetting.ini
    │  │
    │  └─AXM25
    │      ├─CableModule
    │      │      ImageProcessParaConfig.ini
    │      │      ImageProcessSessionConfig.ini
    │      │
    │      └─CameraInRobotA
    │              ImageProcessParaConfig.ini
    │              ImageProcessSessionConfig.ini
    │
    ├─ImgCaptureManager_CameraInRobotB
    │  │  CaptureImageSetting.ini
    │  │
    │  └─AXM25
    │      ├─ACM_PCBModule
    │      │      ImageProcessParaConfig.ini
    │      │      ImageProcessSessionConfig.ini
    │      │
    │      ├─CameraInRobotB
    │      │      ImageProcessParaConfig.ini
    │      │      ImageProcessSessionConfig.ini
    │      │
    │      ├─PCBModule
    │      │      ImageProcessParaConfig.ini
    │      │      ImageProcessSessionConfig.ini
    │      │
    │      ├─Pin1_Module
    │      │      ImageProcessParaConfig.ini
    │      │      ImageProcessSessionConfig.ini
    │      │
    │      └─Pin2_Module
    │              ImageProcessParaConfig.ini
    │              ImageProcessSessionConfig.ini
    │
    ├─ImgCaptureManager_CameraToHand
    │  │  CaptureImageSetting.ini
    │  │
    │  └─AXM25
    │      ├─CameraToHand
    │      │      ImageProcessParaConfig.ini
    │      │      ImageProcessSessionConfig.ini
    │      │
    │      ├─CheckCable
    │      │      ImageProcessParaConfig.ini
    │      │      ImageProcessSessionConfig.ini
    │      │
    │      └─UnderCCD_PCB
    │              ImageProcessParaConfig.ini
    │              ImageProcessSessionConfig.ini
    │
    ├─ImgCaptureManager_CameraToTray
    │  │  CaptureImageSetting.ini
    │  │
    │  └─AXM25
    │      └─CameraToTray
    │              ImageProcessParaConfig.ini
    │              ImageProcessSessionConfig.ini
    │
    └─Para
        │  config.ini
        │
        ├─Components
        │      BarcodeReader.ini
        │      Camera.ini
        │      CameraLightControlModule.ini
        │      ElecCylinder.ini
        │      Gripper.ini
        │      LightControl.ini
        │      Motor.ini
        │      NIViewer.ini
        │      Robot-test.ini
        │      Robot.ini
        │      SerialPort.ini
        │
        ├─EpsonRobotA
        │  ├─AXM25
        │  │      01_Home.ini
        │  │      02_CableReader.ini
        │  │      03_UnderCCD.ini
        │  │      04_PickCable_Standby.ini
        │  │      05_Cable_CCDFirst.ini
        │  │      06_Cable_CCDSecond.ini
        │  │      07_Cable_CCDThird.ini
        │  │      08_Cable_CCDLast.ini
        │  │      09_PickCable_First.ini
        │  │      10_PickCable_Second.ini
        │  │      11_PickCable_Third.ini
        │  │      12_BeforePickCable_First.ini
        │  │      13_PickCable_Last.ini
        │  │      14_BeforePickCable_Last.ini
        │  │      15_Insert_Up.ini
        │  │      16_Insert.ini
        │  │      17_ShiftMove.ini
        │  │      18_TouchWall.ini
        │  │      19_Press_Up.ini
        │  │      20_Press.ini
        │  │      21_ChangePos.ini
        │  │      22_BendingPos.ini
        │  │      23_Hight1.ini
        │  │      24_Hight2.ini
        │  │      25_Hight3.ini
        │  │      26_Press_Mid.ini
        │  │
        │  └─Backup
        │      └─AXM25
        │              01_Home.ini
        │              02_CableReader.ini
        │              03_UnderCCD.ini
        │              04_CatchCableCCD.ini
        │              05_PickCable_Standby.ini
        │              06_Cable_CCDFirst.ini
        │              07_Cable_CCDSecond.ini
        │              08_Cable_CCDThird.ini
        │              09_Cable_CCDLast.ini
        │              10_PickCable_First.ini
        │              11_PickCable_Second.ini
        │              12_PickCable_Third.ini
        │              13_BeforePickCable_First.ini
        │              14_PickCable_Last.ini
        │              15_BeforePickCable_Last.ini
        │              16_Insert_Up.ini
        │              17_Insert.ini
        │              18_ShiftMove.ini
        │              19_TouchWall.ini
        │              20_Press_Up.ini
        │              21_Press.ini
        │              22_ChangePos.ini
        │              23_BendingPos.ini
        │              24_CatchCable_Standby.ini
        │              25_CatchCable.ini
        │              26_BeforeCatchCable.ini
        │              27_XMMPress_Up.ini
        │              28_XMMPress.ini
        │              29_XMMBendingPos.ini
        │              30_Hight1.ini
        │              31_Hight2.ini
        │              32_Hight3.ini
        │              33_XMMHight1.ini
        │              34_XMMHight2.ini
        │              35_XMMHight3.ini
        │
        └─EpsonRobotB
            └─AXM25
                    01_Home.ini
                    02_PCBReader.ini
                    03_UnderCCD.ini
                    04_PickPCB_Standby.ini
                    04_XMM_PCBReader.ini
                    05_PickPCB_CCDFirst.ini
                    05_XMM_UnderCCD.ini
                    06_PickPCB_First.ini
                    06_PickPCB_Standby.ini
                    07_BeforePickPCB_First.ini
                    07_PickPCB_CCDFirst.ini
                    08_PickPCB_CCDLast.ini
                    08_PickPCB_First.ini
                    09_BeforePickPCB_First.ini
                    09_PickPCB_Last.ini
                    10_BeforePickPCB_Last.ini
                    10_PickPCB_CCDLast.ini
                    11_PickPCB_Last.ini
                    11_PutPCB_Up.ini
                    12_BeforePickPCB_Last.ini
                    12_PutPCB.ini
                    13_PutPCB_Standby.ini
                    13_PutPCB_Up.ini
                    14_PCB_Pin1.ini
                    14_PutPCB.ini
                    15_PCB_Pin2.ini
                    15_VacuumStandby.ini
                    16_VacuumCable_Up.ini
                    17_VacuumCable.ini
                    18_AfterVacuum.ini
                    19_XMM_PickPCB_Standby.ini
                    20_XMM_PickPCB_CCDFirst.ini
                    21_XMM_PickPCB_First.ini
                    22_XMM_BeforePickPCB_First.ini
                    23_XMM_PickPCB_CCDLast.ini
                    24_XMM_PickPCB_Last.ini
                    25_XMM_BeforePickPCB_Second.ini
                    26_XMM_PutPCB_Up.ini
                    27_XMM_PutPCB.ini
                    28_PutPCB_Standby.ini
```