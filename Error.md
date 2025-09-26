是這樣的，我的主管給了我一份據說是團隊成員「夜以繼日」開發出來的「機器人套件函式庫」，他的內容非常龐大，如下:

```
├─AdvMotProject
│  │  AdvMotProject.csproj
│  │  AdvMotProject.csproj.vspscc
│  │  ErrorMsg.cs
│  │
│  ├─obj
│  │  └─Debug
│  │          AdvMotProject.csproj.FileListAbsolute.txt
│  │
│  └─Properties
│          AssemblyInfo.cs
│
├─mtd-share-lib-iocontrol
│  │  app.config
│  │  DigitalTwinDoTcp.cs
│  │  InputLabel.cs
│  │  InputLabel.Designer.cs
│  │  InputLabel.resx
│  │  IOCardCollection.cs
│  │  IOControl.cs
│  │  IoControl.csproj
│  │  IoControl.csproj.vspscc
│  │  IOTable.cs
│  │  OutputButton.cs
│  │  OutputButton.Designer.cs
│  │  OutputButton.resx
│  │  OutputCheckBox.cs
│  │  OutputCheckBox.Designer.cs
│  │  OutputCheckBox.resx
│  │
│  ├─.vs
│  │  └─IoControl
│  │      └─v14
│  │              .suo
│  │
│  ├─IOCard
│  │      DigitalTwinDiServer.cs
│  │      IOCard.cs
│  │      IOCard_EtherCAT.cs
│  │      RealIOCard.cs
│  │      VirtualIOCard.cs
│  │
│  ├─lib
│  │      AdvMotAPI.dll
│  │      Automation.BDaq.dll
│  │
│  ├─obj
│  │  └─Debug
│  │          IoControl.csproj.FileListAbsolute.txt
│  │
│  ├─Properties
│  │      AssemblyInfo.cs
│  │      Resources.Designer.cs
│  │      Resources.resx
│  │      Settings.Designer.cs
│  │      Settings.settings
│  │
│  └─VirtualIO
│          VirtualDioForm.cs
│          VirtualDioForm.designer.cs
│          VirtualDioForm.resx
│          VirtualDioModel.cs
│          VirtualPresenter.cs
│          VirtualViewer.cs
│
├─mtd-share-lib-motorcontrol
│  │  app.config
│  │  Gantry.cs
│  │  MotionCard.cs
│  │  MotorConfig.cs
│  │  MotorControl.cs
│  │  MotorControl.csproj
│  │  MotorControl.csproj.user
│  │  MotorControl.csproj.vspscc
│  │  MotorModule.cs
│  │  MotorSetting.cs
│  │  MotorSetting.designer.cs
│  │  MotorSetting.resx
│  │  MotorUI.cs
│  │  MototControlForm.cs
│  │  MototControlForm.Designer.cs
│  │  MototControlForm.resx
│  │  Program.cs
│  │
│  ├─Library
│  │      AdvMotAPI.dll
│  │      AMS.Profile.dll
│  │
│  ├─Properties
│  │      AssemblyInfo.cs
│  │      Resources.Designer.cs
│  │      Resources.resx
│  │      Settings.Designer.cs
│  │      Settings.settings
│  │
│  ├─Resources
│  │      SingleAxisMotor.en-US.resx
│  │      SingleAxisMotor.zh-TW.resx
│  │      SingleAxisMotorTechPoint.en-US.resx
│  │      SingleAxisMotorTechPoint.zh-TW.resx
│  │
│  └─SingleMotor
│          SingleAxisMotor.cs
│          SingleAxisMotor.designer.cs
│          SingleAxisMotor.resx
│          SingleAxisMotorTeachPoint.cs
│          SingleAxisMotorTeachPoint.designer.cs
│          SingleAxisMotorTeachPoint.resx
│
├─mtd-share-lib-mtdcomponent
│  │  ColorLight.cs
│  │  Conveyor.cs
│  │  FailRegion.cs
│  │  FitbitLog.cs
│  │  IO_Component.cs
│  │  MtdButton.cs
│  │  MtdButton.Designer.cs
│  │  MtdButton.resx
│  │  MtdComponent.csproj
│  │  MtdComponent.csproj.user
│  │  MtdComponent.csproj.vspscc
│  │  MtdErrorMsgLabel.cs
│  │  MtdErrorMsgLabel.Designer.cs
│  │  pingme.txt
│  │  RobotIO.cs
│  │  RS232.cs
│  │  SafetySensor.cs
│  │  StyleCop.Cache
│  │  ThreadCommunicationControl.cs
│  │  ThreadCommunicationControl.Designer.cs
│  │  ThreadCommunicationControl.resx
│  │
│  ├─BarcodeReader
│  │  │  BarcodeReader.cs
│  │  │  DataLogicControl.cs
│  │  │  DataLogicControl.Designer.cs
│  │  │  DataLogicControl.resx
│  │  │  DataLogic_BarcodeReader.cs
│  │  │  KeyenceSR2000Control.cs
│  │  │  KeyenceSR2000Control.designer.cs
│  │  │  KeyenceSR2000Control.resx
│  │  │  KeyenceSR2000_Ethernet.cs
│  │  │  KeyenceSR700.cs
│  │  │  KeyenceSR700Control.cs
│  │  │  KeyenceSR700Control.designer.cs
│  │  │  KeyenceSR700Control.resx
│  │  │
│  │  ├─AutoInitial
│  │  │      AutoInitialBarcodeReader.cs
│  │  │
│  │  └─Keyence_SR_SDK
│  │      │  KeyenceImageForm.cs
│  │      │  KeyenceImageForm.designer.cs
│  │      │  KeyenceImageForm.resx
│  │      │  Keyence_SR_SDK_BarcodeReader.cs
│  │      │  Keyence_SR_SDK_Control.cs
│  │      │  Keyence_SR_SDK_Control.designer.cs
│  │      │  Keyence_SR_SDK_Control.resx
│  │      │
│  │      └─SDK
│  │          ├─AnyCPU
│  │          │      Communication.dll
│  │          │      Keyence.AutoID.SDK.dll
│  │          │      VncClientControlCommon.dll
│  │          │
│  │          └─x86
│  │                  Communication.dll
│  │                  Keyence.AutoID.SDK.dll
│  │                  VncClientControlCommon.dll
│  │                  VncClientControlCommonLib.dll
│  │
│  ├─Cylinder
│  │      Cylinder.cs
│  │      Cylinder2In1Out.cs
│  │      Cylinder2In2Out.cs
│  │      Cylinder4In2Out.cs
│  │      CylinderControl.cs
│  │      CylinderControl.Designer.cs
│  │      CylinderControl.resx
│  │      CylinderFactory.cs
│  │      CylinderGroup.cs
│  │
│  ├─DigitalTwinProcClient
│  │      DigitalTwinProcController.cs
│  │      DigitialTwinProcessClient.cs
│  │
│  ├─ForceSensor
│  │      Aobateer.cs
│  │      ForceSensorControl.cs
│  │      ForceSensorControl.designer.cs
│  │      ForceSensorControl.resx
│  │
│  ├─Library
│  │      AdvMotAPI.dll
│  │      AMS.Profile.dll
│  │
│  ├─Nozzle
│  │      Nozzle.cs
│  │      Nozzle2In2Out.cs
│  │      Nozzle2In4Out.cs
│  │      NozzleControl.cs
│  │      NozzleControl.Designer.cs
│  │      NozzleControl.resx
│  │      NozzleFactory.cs
│  │      NozzleGroup.cs
│  │
│  ├─obj
│  │  └─Debug
│  │          MtdComponent.csproj.FileListAbsolute.txt
│  │
│  ├─PressureSensor
│  │      PressureSensor.cs
│  │      PressureSensor1In.cs
│  │      PressureSensor2In.cs
│  │      PressureSensor4In.cs
│  │      PressureSensorFactory.cs
│  │      PressureSensorLabel.cs
│  │      PressureSensorLabel.Designer.cs
│  │      PressureSensorLabel.resx
│  │
│  ├─Properties
│  │      AssemblyInfo.cs
│  │      Resources.Designer.cs
│  │      Resources.resx
│  │      Settings.Designer.cs
│  │      Settings.settings
│  │
│  ├─Resources
│  │      CylinderControl.en-US.resx
│  │      CylinderControl.zh-TW.resx
│  │      DataLogicControl.en-US.resx
│  │      DataLogicControl.zh-TW.resx
│  │      KeyenceSR2000Control.en-US.Designer.cs
│  │      KeyenceSR2000Control.en-US.resx
│  │      KeyenceSR2000Control.zh-TW.resx
│  │      KeyenceSR700Control.en-US.resx
│  │      KeyenceSR700Control.zh-TW.resx
│  │      NozzleControl.en-US.resx
│  │      NozzleControl.zh-TW.resx
│  │      RS232Control.en-US.resx
│  │      RS232Control.zh-TW.resx
│  │
│  ├─RS232
│  │      OT_N5P.cs
│  │      RS232.cs
│  │      RS232Control.cs
│  │      RS232Control.Designer.cs
│  │      RS232Control.resx
│  │
│  └─System.EnterpriseServices.pdb
│      └─45F22BD4C6DF4455B1AA4609D37EB3621
│              System.EnterpriseServices.pdb
│
├─mtd-share-lib-mtdcv
│  │  App.config
│  │  Component.cs
│  │  MsgAnalysis.cs
│  │  MtdCV-README.docx
│  │  MtdCV.csproj
│  │  MtdCV.csproj.vspscc
│  │
│  ├─AutoInitial
│  │      AutoInitialCCD.cs
│  │      AutoInitialImgeProcess.cs
│  │
│  ├─BasicFunctions
│  │  │  BasicImgParameters.cs
│  │  │  BasicImgProcess.cs
│  │  │  ImageConfirmWindow.cs
│  │  │  ImageConfirmWindow.designer.cs
│  │  │  ImageConfirmWindow.resx
│  │  │  SaveLoadImage.cs
│  │  │  Utilities.cs
│  │  │
│  │  ├─1D_Barcode
│  │  │  │  1D_BarcodeInspectForm.cs
│  │  │  │  1D_BarcodeInspectForm.Designer.cs
│  │  │  │  1D_BarcodeInspectForm.resx
│  │  │  │  1D_BarcodeInspectUI.cs
│  │  │  │  1D_BarcodeInspectUI.Designer.cs
│  │  │  │  1D_BarcodeInspectUI.resx
│  │  │  │  1D_BarcodeReaderForm.cs
│  │  │  │  1D_BarcodeReaderForm.Designer.cs
│  │  │  │  1D_BarcodeReaderForm.resx
│  │  │  │  1D_BarcodeReaderUI.cs
│  │  │  │  1D_BarcodeReaderUI.Designer.cs
│  │  │  │  1D_BarcodeReaderUI.resx
│  │  │  │  ExtractCodeRegion.cs
│  │  │  │  Inspect1D_BarcodeParameterUI.cs
│  │  │  │  Inspect1D_BarcodeParameterUI.Designer.cs
│  │  │  │  Inspect1D_BarcodeParameterUI.resx
│  │  │  │  Inspect_1DBarcode.cs
│  │  │  │  Read1D_Barcode.cs
│  │  │  │  Read1D_BarcodeParameterUI.cs
│  │  │  │  Read1D_BarcodeParameterUI.designer.cs
│  │  │  │  Read1D_BarcodeParameterUI.resx
│  │  │  │
│  │  │  └─3rd_Function
│  │  │          IronBarCodeFunction.cs
│  │  │          SpireFunction.cs
│  │  │          ZBarFunction.cs
│  │  │          ZXingFunction.cs
│  │  │
│  │  ├─Alignment
│  │  │      AlignmentFeature.cs
│  │  │
│  │  ├─Brightness
│  │  │      BeightnessSettingForm.cs
│  │  │      BeightnessSettingForm.designer.cs
│  │  │      BeightnessSettingForm.resx
│  │  │      BrightnessAdjust.cs
│  │  │      ImgProcessBCG_UI.cs
│  │  │      ImgProcessBCG_UI.designer.cs
│  │  │      ImgProcessBCG_UI.resx
│  │  │
│  │  ├─BrightParticleCenter
│  │  │      BrightParticleCenterFinder.cs
│  │  │      BrightParticleCenterFinderForm.cs
│  │  │      BrightParticleCenterFinderForm.Designer.cs
│  │  │      BrightParticleCenterFinderForm.resx
│  │  │      ImgProcessBrightParticleCenter.cs
│  │  │      ImgProcessBrightParticleCenter.Designer.cs
│  │  │      ImgProcessBrightParticleCenter.resx
│  │  │
│  │  ├─ContourAnalysis
│  │  │      ContourAnalysis.cs
│  │  │      ContourAnalysisForm.cs
│  │  │      ContourAnalysisForm.Designer.cs
│  │  │      ContourAnalysisForm.resx
│  │  │      ContourAnalysisParameterUI.cs
│  │  │      ContourAnalysisParameterUI.Designer.cs
│  │  │      ContourAnalysisParameterUI.resx
│  │  │      ContourAnalysisUI.cs
│  │  │      ContourAnalysisUI.Designer.cs
│  │  │      ContourAnalysisUI.resx
│  │  │
│  │  ├─DataMatrix
│  │  │      DataMatrixReader.cs
│  │  │      DataMatrixReaderForm.cs
│  │  │      DataMatrixReaderForm.designer.cs
│  │  │      DataMatrixReaderForm.resx
│  │  │      DataMatrixReaderParameterUI.cs
│  │  │      DataMatrixReaderParameterUI.designer.cs
│  │  │      DataMatrixReaderParameterUI.resx
│  │  │      DataMatrixReaderUI.cs
│  │  │      DataMatrixReaderUI.Designer.cs
│  │  │      DataMatrixReaderUI.resx
│  │  │
│  │  ├─DefectInspection
│  │  │      GoldenTemplateComparison.cs
│  │  │      GoldenTemplateComparisonForm.cs
│  │  │      GoldenTemplateComparisonForm.Designer.cs
│  │  │      GoldenTemplateComparisonForm.resx
│  │  │      GoldenTemplateComparisonUI.cs
│  │  │      GoldenTemplateComparisonUI.Designer.cs
│  │  │      GoldenTemplateComparisonUI.resx
│  │  │      GoldenTemplateParamterUI.cs
│  │  │      GoldenTemplateParamterUI.Designer.cs
│  │  │      GoldenTemplateParamterUI.resx
│  │  │
│  │  ├─EdgeDetector
│  │  │      AdvancedEdgeDetector.cs
│  │  │      AdvancedEdgeDetectorParameterUI.cs
│  │  │      AdvancedEdgeDetectorParameterUI.Designer.cs
│  │  │      AdvancedEdgeDetectorParameterUI.resx
│  │  │      EdgeDetectorForm.cs
│  │  │      EdgeDetectorForm.Designer.cs
│  │  │      EdgeDetectorForm.resx
│  │  │      EdgeDetectorUI.cs
│  │  │      EdgeDetectorUI.Designer.cs
│  │  │      EdgeDetectorUI.resx
│  │  │      SimpleEdgeDetector.cs
│  │  │      SimpleEdgeDetectorParameterUI.cs
│  │  │      SimpleEdgeDetectorParameterUI.Designer.cs
│  │  │      SimpleEdgeDetectorParameterUI.resx
│  │  │
│  │  ├─FindCircularEdge
│  │  │      CircularEdgeFinder.cs
│  │  │      CircularEdgeFinderForm.cs
│  │  │      CircularEdgeFinderForm.Designer.cs
│  │  │      CircularEdgeFinderForm.resx
│  │  │      CircularEdgeParameterUI.cs
│  │  │      CircularEdgeParameterUI.designer.cs
│  │  │      CircularEdgeParameterUI.resx
│  │  │      ImgProcessCircularEdge.cs
│  │  │      ImgProcessCircularEdge.designer.cs
│  │  │      ImgProcessCircularEdge.resx
│  │  │
│  │  ├─FindLineEdge
│  │  │      GetLineEndPoint.cs
│  │  │      GetLineStartPoint.cs
│  │  │      ImgProcessLineEdge.cs
│  │  │      ImgProcessLineEdge.designer.cs
│  │  │      ImgProcessLineEdge.resx
│  │  │      LineEdgeFinder.cs
│  │  │      LineEdgeFinderForm.cs
│  │  │      LineEdgeFinderForm.Designer.cs
│  │  │      LineEdgeFinderForm.resx
│  │  │      LineEdgeParameterUI.cs
│  │  │      LineEdgeParameterUI.designer.cs
│  │  │      LineEdgeParameterUI.resx
│  │  │
│  │  ├─Frame
│  │  │      ReferenceFrame.cs
│  │  │      RefFrameControl.cs
│  │  │      RefFrameControl.Designer.cs
│  │  │      RefFrameControl.resx
│  │  │
│  │  ├─GeometricEdgePatternMatch
│  │  │      GeometricEdgeBasedPatternMatcherForm.cs
│  │  │      GeometricEdgeBasedPatternMatcherForm.Designer.cs
│  │  │      GeometricEdgeBasedPatternMatcherForm.resx
│  │  │      GeometricEdgePatternMatcher.cs
│  │  │      GeometricEdgePatternMatchParameterUI.cs
│  │  │      GeometricEdgePatternMatchParameterUI.Designer.cs
│  │  │      GeometricEdgePatternMatchParameterUI.resx
│  │  │      ImgProcessGeometricEdgePatternMatch.cs
│  │  │      ImgProcessGeometricEdgePatternMatch.Designer.cs
│  │  │      ImgProcessGeometricEdgePatternMatch.resx
│  │  │
│  │  ├─GetValue
│  │  │      BuildPointData.cs
│  │  │      GetMaxValue.cs
│  │  │      GetMinValue.cs
│  │  │      GetValue.cs
│  │  │
│  │  ├─GrayLookupTable
│  │  │      GrayLookupTable.cs
│  │  │      GrayLookupTableForm.cs
│  │  │      GrayLookupTableForm.designer.cs
│  │  │      GrayLookupTableForm.resx
│  │  │      ImgProcessGrayLookupTable.cs
│  │  │      ImgProcessGrayLookupTable.designer.cs
│  │  │      ImgProcessGrayLookupTable.resx
│  │  │
│  │  ├─GrayMorthology
│  │  │      GrayMorthology.cs
│  │  │      GrayMorthologyForm.cs
│  │  │      GrayMorthologyForm.designer.cs
│  │  │      GrayMorthologyForm.resx
│  │  │      ImgProcessGrayMorthology.cs
│  │  │      ImgProcessGrayMorthology.designer.cs
│  │  │      ImgProcessGrayMorthology.resx
│  │  │
│  │  ├─HistogramCal
│  │  │      HistogramCal.cs
│  │  │      HistogramCalSettingForm.cs
│  │  │      HistogramCalSettingForm.designer.cs
│  │  │      HistogramCalSettingForm.resx
│  │  │      ImgProcessHistogramCal.cs
│  │  │      ImgProcessHistogramCal.designer.cs
│  │  │      ImgProcessHistogramCal.resx
│  │  │
│  │  ├─ImgSharpness
│  │  │      ImgProcessImgSharpness.cs
│  │  │      ImgProcessImgSharpness.Designer.cs
│  │  │      ImgProcessImgSharpness.resx
│  │  │      ImgSharpness.cs
│  │  │      ImgSharpnessForm.cs
│  │  │      ImgSharpnessForm.Designer.cs
│  │  │      ImgSharpnessForm.resx
│  │  │
│  │  ├─LinesCombination
│  │  │      DistanceOfTwoParallelLines.cs
│  │  │      LineBetweenTwoLine.cs
│  │  │
│  │  ├─LocationFromLineCircle
│  │  │      GetAngle.cs
│  │  │      GetIntersection.cs
│  │  │      PerpendicularLine.cs
│  │  │
│  │  ├─Morthology
│  │  │      ImgProcessMorthology.cs
│  │  │      ImgProcessMorthology.designer.cs
│  │  │      ImgProcessMorthology.resx
│  │  │      Morthology.cs
│  │  │      MorthologyForm.cs
│  │  │      MorthologyForm.designer.cs
│  │  │      MorthologyForm.resx
│  │  │
│  │  ├─MultiPatternMatch
│  │  │      ImgProcessMultiPatternMatch.cs
│  │  │      ImgProcessMultiPatternMatch.Designer.cs
│  │  │      ImgProcessMultiPatternMatch.resx
│  │  │      MultiPatternMatch.cs
│  │  │      MultiPatternMatcherForm.cs
│  │  │      MultiPatternMatcherForm.Designer.cs
│  │  │      MultiPatternMatcherForm.resx
│  │  │
│  │  ├─OCR
│  │  │      ImgProcessOCRReader.cs
│  │  │      ImgProcessOCRReader.Designer.cs
│  │  │      ImgProcessOCRReader.resx
│  │  │      OCRReader.cs
│  │  │      OCRReaderForm.cs
│  │  │      OCRReaderForm.Designer.cs
│  │  │      OCRReaderForm.resx
│  │  │
│  │  ├─ParticleAnalysis
│  │  │      ImgProcessParticleAnalysis.cs
│  │  │      ImgProcessParticleAnalysis.designer.cs
│  │  │      ImgProcessParticleAnalysis.resx
│  │  │      ParticleAnalysis.cs
│  │  │      ParticleAnalysisForm.cs
│  │  │      ParticleAnalysisForm.designer.cs
│  │  │      ParticleAnalysisForm.resx
│  │  │
│  │  ├─ParticleFilter
│  │  │      ImgProcessParticleFilter.cs
│  │  │      ImgProcessParticleFilter.designer.cs
│  │  │      ImgProcessParticleFilter.resx
│  │  │      ParticleFilter.cs
│  │  │      ParticleFilterForm.cs
│  │  │      ParticleFilterForm.designer.cs
│  │  │      ParticleFilterForm.resx
│  │  │
│  │  ├─PatternMatch
│  │  │      ImgProcessPatternMatch.cs
│  │  │      ImgProcessPatternMatch.designer.cs
│  │  │      ImgProcessPatternMatch.resx
│  │  │      PatternMatcher.cs
│  │  │      PatternMatcherForm.cs
│  │  │      PatternMatcherForm.Designer.cs
│  │  │      PatternMatcherForm.resx
│  │  │      PatternMatchParameterUI.cs
│  │  │      PatternMatchParameterUI.designer.cs
│  │  │      PatternMatchParameterUI.resx
│  │  │
│  │  ├─PointsCombination
│  │  │      CenterOfPoints.cs
│  │  │      DistanceOfTwoPoints.cs
│  │  │      EllipseFit.cs
│  │  │      GetPoint.cs
│  │  │      GetRotatedRectangleContourFromFourCorners.cs
│  │  │      LineBuiltByMultiPoints.cs
│  │  │      LineBuiltByTwoPoints.cs
│  │  │
│  │  ├─QRCode
│  │  │      QrCodeReader.cs
│  │  │      QrCodeReaderSettingForm.cs
│  │  │      QrCodeReaderSettingForm.Designer.cs
│  │  │      QrCodeReaderSettingForm.resx
│  │  │      QRReaderParameterUI.cs
│  │  │      QRReaderParameterUI.Designer.cs
│  │  │      QRReaderParameterUI.resx
│  │  │      QRReaderUI.cs
│  │  │      QRReaderUI.Designer.cs
│  │  │      QRReaderUI.resx
│  │  │
│  │  ├─Quantify
│  │  │      ImgProcessQuantify.cs
│  │  │      ImgProcessQuantify.Designer.cs
│  │  │      ImgProcessQuantify.resx
│  │  │      Quantify.cs
│  │  │      QuantifyForm.cs
│  │  │      QuantifyForm.Designer.cs
│  │  │      QuantifyForm.resx
│  │  │      QuantifyParameterUI.cs
│  │  │      QuantifyParameterUI.Designer.cs
│  │  │      QuantifyParameterUI.resx
│  │  │
│  │  ├─Rotate
│  │  │      ImageRotation.cs
│  │  │      ImageRotationSettingForm.cs
│  │  │      ImageRotationSettingForm.Designer.cs
│  │  │      ImageRotationSettingForm.resx
│  │  │      ImgProcessRotation.cs
│  │  │      ImgProcessRotation.Designer.cs
│  │  │      ImgProcessRotation.resx
│  │  │
│  │  ├─SharedMultiPatternMatch
│  │  │      ImgProcessSharedMultiPatternMatch.cs
│  │  │      ImgProcessSharedMultiPatternMatch.Designer.cs
│  │  │      ImgProcessSharedMultiPatternMatch.resx
│  │  │      SharedMultiPatternMatch.cs
│  │  │      SharedMultiPatternMatcherForm.cs
│  │  │      SharedMultiPatternMatcherForm.Designer.cs
│  │  │      SharedMultiPatternMatcherForm.resx
│  │  │
│  │  ├─Threshold
│  │  │      ImgProcessThreshold.cs
│  │  │      ImgProcessThreshold.Designer.cs
│  │  │      ImgProcessThreshold.resx
│  │  │      Threshold.cs
│  │  │      ThresholdForm.cs
│  │  │      ThresholdForm.Designer.cs
│  │  │      ThresholdForm.resx
│  │  │
│  │  └─VarCalculation
│  │          ImgProcessVarCalculation.cs
│  │          ImgProcessVarCalculation.Designer.cs
│  │          ImgProcessVarCalculation.resx
│  │          VarCalculationForm.cs
│  │          VarCalculationForm.Designer.cs
│  │          VarCalculationForm.resx
│  │          varCalculator.cs
│  │          VarCalculatorFor2.cs
│  │
│  ├─CCD_Light
│  │  │  CcdBasicFunctionUI.cs
│  │  │  CcdBasicFunctionUI.designer.cs
│  │  │  CcdBasicFunctionUI.resx
│  │  │  CcdExpTimeUI.cs
│  │  │  CcdExpTimeUI.designer.cs
│  │  │  CcdExpTimeUI.resx
│  │  │  CCD_Light_Modual.cs
│  │  │  LightIntensityUI.cs
│  │  │  LightIntensityUI.designer.cs
│  │  │  LightIntensityUI.resx
│  │  │
│  │  ├─CCD
│  │  │      CameraBase.cs
│  │  │      CameraFunction_UI.cs
│  │  │      HikCamera.cs
│  │  │      PylonCamera_V61.cs
│  │  │      PylonCamera_V62.cs
│  │  │      VirtualCamera.cs
│  │  │
│  │  ├─Lens
│  │  │  │  ComputarLens_Controller.cs
│  │  │  │  LensControlUI.cs
│  │  │  │  LensControlUI.Designer.cs
│  │  │  │  LensControlUI.resx
│  │  │  │
│  │  │  └─ComputarUSB
│  │  │          ConfigVal.cs
│  │  │          DevAddr.cs
│  │  │          LensCtrl.cs
│  │  │          SLABCP2112.cs
│  │  │          UsbCtrl.cs
│  │  │
│  │  └─Light
│  │          LightController.cs
│  │          LightControllerList.cs
│  │          NaroLightController.cs
│  │          OPTController.cs
│  │          OPTControllerAPI.cs
│  │          VirtualLightController.cs
│  │
│  ├─CombinationUse
│  │      TryGroup.cs
│  │
│  ├─lib
│  │      AMS.Profile.dll
│  │      Basler.Pylon.dll
│  │      IronBarCode.dll
│  │      libiconv-2.dll
│  │      libzbar-cil.dll
│  │      libzbar.dll
│  │      MvCameraControl.Net.dll
│  │      NationalInstruments.Common.dll
│  │      NationalInstruments.Vision.Common.dll
│  │      NationalInstruments.Vision.dll
│  │      OPTController.dll
│  │      PylonC.NET.dll
│  │      PylonC.NETSupportLibrary.dll
│  │      Spire.Barcode.dll
│  │      zxing.dll
│  │      zxing.presentation.dll
│  │
│  ├─NIViewer
│  │      NIViewer.cs
│  │      NIViewer.Designer.cs
│  │      NIViewer.resx
│  │
│  ├─obj
│  │  └─Debug
│  │          MtdCV.csproj.FileListAbsolute.txt
│  │
│  ├─ProcessSessionBuilder
│  │      InputConstructorDataForm.cs
│  │      InputConstructorDataForm.Designer.cs
│  │      InputConstructorDataForm.resx
│  │      InputConstructorDataForm_ArrayInput.cs
│  │      InputConstructorDataForm_ArrayInput.Designer.cs
│  │      InputConstructorDataForm_ArrayInput.resx
│  │      ProcessSessionBuilder.cs
│  │      ProcessSessionBuilderUI.cs
│  │      ProcessSessionBuilderUI.Designer.cs
│  │      ProcessSessionBuilderUI.resx
│  │
│  ├─Properties
│  │      AssemblyInfo.cs
│  │      Resources.Designer.cs
│  │      Resources.resx
│  │      Settings.Designer.cs
│  │      Settings.settings
│  │
│  └─Resources
│      │  icon-viewer-back.png
│      │  icon-viewer-expand.png
│      │  icon-viewer-grab.png
│      │  icon-viewer-link.png
│      │  icon-viewer-live.png
│      │  icon-viewer-open.png
│      │  icon-viewer-out.png
│      │  icon-viewer-pause.png
│      │  icon-viewer-save.png
│      │  icon-viewer-snap.png
│      │  icon-viewer-stop.png
│      │  icon-viewer-view.png
│      │
│      └─Language
│              CcdBasicFunctionUI.en-US.resx
│              CcdBasicFunctionUI.zh-TW.resx
│              CcdExpTimeUI.en-US.resx
│              CcdExpTimeUI.zh-TW.resx
│              ProcessSessionBuilderUI.en-US.resx
│              ProcessSessionBuilderUI.zh-TW.resx
│
├─mtd-share-lib-mtdframework
│  │  App.config
│  │  Language.cs
│  │  MtdEquipmentBase.cs
│  │  MtdFormBase.cs
│  │  MtdFormBase.Designer.cs
│  │  MtdFormBase.resx
│  │  MtdFramework.csproj
│  │  MtdFramework.csproj.vspscc
│  │  MtdOpForm.cs
│  │  MtdOpForm.Designer.cs
│  │  MtdOpForm.resx
│  │  pingme.txt
│  │
│  ├─ErrorHandle
│  │      AlarmState.cs
│  │      DigitalTwinErrorServer.cs
│  │      DigitalTwinErrorTcp.cs
│  │      ErrMsg.cs
│  │      ErrMsg.resx
│  │      ErrorTable.cs
│  │
│  ├─iconResource
│  │      .nomedia
│  │      Basic-Lock-icon32.png
│  │      Basic-Unlock-icon32.png
│  │      Home-icon32.png
│  │      Media-Controls-Force-Play-icon48.png
│  │      Media-Controls-Pause-icon48.png
│  │      Media-Controls-Play-icon48.png
│  │      Media-Controls-Stop-icon48.png
│  │      MTD Logo s1.png
│  │      share.png
│  │
│  ├─MachineLamp
│  │      MachineLamp.cs
│  │
│  ├─Microsoft.VisualStudio.HostingProcess.Utilities.pdb
│  │  └─E818BB6BDD1D41909BB8B10668580DF91
│  │          download.error
│  │
│  ├─Microsoft.VisualStudio.HostingProcess.Utilities.Sync.pdb
│  │  └─308547E22C0645C6B63803BB42809D711
│  │          download.error
│  │
│  ├─obj
│  │  └─Debug
│  │          MtdFramework.csproj.FileListAbsolute.txt
│  │
│  ├─PhysicalButton
│  │      PhysicalButton.cs
│  │
│  ├─Properties
│  │      AssemblyInfo.cs
│  │      Resources.Designer.cs
│  │      Resources.resx
│  │      Settings.Designer.cs
│  │      Settings.settings
│  │
│  ├─Resources
│  │      MtdEquipmentBase.en-US.resx
│  │      MtdEquipmentBase.zh-TW.resx
│  │      MtdFormBase.en-US.resx
│  │      MtdFormBase.zh-TW.resx
│  │      MtdOpForm.en-US.resx
│  │      MtdOpForm.zh-TW.resx
│  │
│  ├─System.Data.DataSetExtensions.pdb
│  │  └─829BCF4D794F4F9CB13F1DE6F37FCECC1
│  │          System.Data.DataSetExtensions.pdb
│  │
│  ├─System.EnterpriseServices.pdb
│  │  └─45F22BD4C6DF4455B1AA4609D37EB3621
│  │          System.EnterpriseServices.pdb
│  │
│  └─SystemStateCheck
│          SystemChcek.cs
│
├─mtd-share-lib-mtdlibrary
│  │  app.config
│  │  ConfigBase.cs
│  │  Coordinates.cs
│  │  DateDayNight.cs
│  │  ErrorInfo.cs
│  │  InvokeAction.cs
│  │  MessageLog.cs
│  │  MtdLibrary.csproj
│  │  MtdLibrary.csproj.vspscc
│  │  TimeoutCnt.cs
│  │
│  ├─Athority
│  │      PassWordCheck.cs
│  │      PassWordCheck.designer.cs
│  │      PassWordCheck.resx
│  │
│  ├─AutoInitial
│  │      AutoInit.cs
│  │
│  ├─BasicForm
│  │      AuthorityForm.cs
│  │      AuthorityForm.Designer.cs
│  │      AuthorityForm.resx
│  │      InputBox.cs
│  │      InputBox.designer.cs
│  │      InputBox.resx
│  │      InputTextForm.cs
│  │      InputTextForm.designer.cs
│  │      InputTextForm.resx
│  │      PasswordForm.cs
│  │      PasswordForm.Designer.cs
│  │      PasswordForm.resx
│  │
│  ├─CPK
│  │      CalculationCPK_PPK.cs
│  │      CalculationCPK_UI.cs
│  │      CalculationCPK_UI.Designer.cs
│  │      CalculationCPK_UI.resx
│  │
│  ├─DataProcessing
│  │      CTcounter.cs
│  │      ProductNumberCounter.cs
│  │
│  ├─Judge
│  │      Judge.cs
│  │      ReadConditionsFile.cs
│  │
│  ├─Library
│  │      AMS.Profile.dll
│  │
│  ├─MathMethods
│  │      MathCalculation.cs
│  │
│  ├─Message
│  │      FloatingMessage.cs
│  │      FloatingMessage.resx
│  │
│  ├─MtdInterface
│  │      IDIO.cs
│  │      IMotionTable.cs
│  │      IMtdEquipmentBase.cs
│  │      IRobot.cs
│  │      ISystemCheck.cs
│  │
│  ├─obj
│  │  └─Debug
│  │          MtdLibrary.csproj.FileListAbsolute.txt
│  │
│  ├─Properties
│  │      AssemblyInfo.cs
│  │      Resources.Designer.cs
│  │      Resources.resx
│  │      Settings.Designer.cs
│  │      Settings.settings
│  │
│  └─Resources
│          ErrorInfo.en-US.resx
│          ErrorInfo.zh-TW.resx
│
├─mtd-share-lib-mtdstatemachine
│  │  App.config
│  │  MtdStateMachine.csproj
│  │  MtdStateMachine.csproj.vspscc
│  │
│  ├─Base
│  │      ThreadStateMachine.cs
│  │      ThreadStepRun.cs
│  │      ThreadStepRunUI.cs
│  │      ThreadStepRunUI.designer.cs
│  │      ThreadStepRunUI.resx
│  │
│  ├─Properties
│  │      AssemblyInfo.cs
│  │      Resources.Designer.cs
│  │      Resources.resx
│  │      Settings.Designer.cs
│  │      Settings.settings
│  │
│  └─Resources
│          ThreadStepRunUI.en-US.resx
│          ThreadStepRunUI.zh-TW.resx
│
├─mtd-share-lib-robotuilibrary
│  ├─EpsonRCCode
│  │      DigitalTwin.prg
│  │      ForceMethods.prg
│  │      Main.prg
│  │      PathCheck.prg
│  │      PositionFile.prg
│  │
│  └─RobotUiLibrary
│      ├─.vs
│      │  └─RobotUiLibrary
│      │      └─v14
│      │              .suo
│      │
│      ├─RobotUiLibrary
│      │  │  AMS.Profile.dll
│      │  │  EpsonRobot.cs
│      │  │  EpsonRobot.cs.bak
│      │  │  ForceRelaxSelectionForm.cs
│      │  │  ForceRelaxSelectionForm.Designer.cs
│      │  │  ForceRelaxSelectionForm.resx
│      │  │  NachiRobot.cs
│      │  │  packages.config
│      │  │  RobotBase.cs
│      │  │  RobotPositionAdjusterUI.cs
│      │  │  RobotPositionAdjusterUI.Designer.cs
│      │  │  RobotPositionAdjusterUI.resx
│      │  │  RobotPositionTuner.cs
│      │  │  RobotPositionTunerUI.cs
│      │  │  RobotPositionTunerUI.Designer.cs
│      │  │  RobotPositionTunerUI.resx
│      │  │  RobotProperty.cs
│      │  │  RobotSetting.cs
│      │  │  RobotUIControl.cs
│      │  │  RobotUIControl.Designer.cs
│      │  │  RobotUIControl.resx
│      │  │  RobotUiLibrary.csproj
│      │  │  RobotUiLibrary.csproj.vspscc
│      │  │  TcpIPCommunication.cs
│      │  │  TcpIPCommunication.cs.bak
│      │  │  VirtualRobot.cs
│      │  │
│      │  ├─AutoInitial
│      │  │      AutoInitialRobot.cs
│      │  │
│      │  ├─bin
│      │  │  ├─Debug
│      │  │  │  │  AdvMotAPI.dll
│      │  │  │  │  AdvMotProject.dll
│      │  │  │  │  AdvMotProject.pdb
│      │  │  │  │  AMS.Profile.dll
│      │  │  │  │  Automation.BDaq.dll
│      │  │  │  │  Communication.dll
│      │  │  │  │  IoControl.dll
│      │  │  │  │  IoControl.dll.config
│      │  │  │  │  IoControl.pdb
│      │  │  │  │  Keyence.AutoID.SDK.dll
│      │  │  │  │  MathNet.Numerics.dll
│      │  │  │  │  MathNet.Numerics.xml
│      │  │  │  │  MQTTnet.dll
│      │  │  │  │  MQTTnet.Extensions.ManagedClient.dll
│      │  │  │  │  MQTTnet.Extensions.ManagedClient.xml
│      │  │  │  │  MQTTnet.xml
│      │  │  │  │  MtdComponent.dll
│      │  │  │  │  MtdComponent.pdb
│      │  │  │  │  MtdFramework.dll
│      │  │  │  │  MtdFramework.dll.config
│      │  │  │  │  MtdFramework.pdb
│      │  │  │  │  MtdLibrary.Data.dll
│      │  │  │  │  MtdLibrary.Data.pdb
│      │  │  │  │  MtdLibrary.DisplayControl.Base.dll
│      │  │  │  │  MtdLibrary.DisplayControl.Base.pdb
│      │  │  │  │  MtdLibrary.dll
│      │  │  │  │  MtdLibrary.dll.config
│      │  │  │  │  MtdLibrary.MqttComm.dll
│      │  │  │  │  MtdLibrary.MqttComm.pdb
│      │  │  │  │  MtdLibrary.pdb
│      │  │  │  │  MtdLibrary.Tool.dll
│      │  │  │  │  MtdLibrary.Tool.pdb
│      │  │  │  │  MtdMotorControl.dll
│      │  │  │  │  MtdMotorControl.pdb
│      │  │  │  │  Newtonsoft.Json.dll
│      │  │  │  │  Newtonsoft.Json.xml
│      │  │  │  │  NModbus4.dll
│      │  │  │  │  NModbus4.xml
│      │  │  │  │  RobotMath.dll
│      │  │  │  │  RobotMath.pdb
│      │  │  │  │  RobotUiLibrary.dll
│      │  │  │  │  RobotUiLibrary.pdb
│      │  │  │  │  VncClientControlCommon.dll
│      │  │  │  │  VncClientControlCommonLib.dll
│      │  │  │  │
│      │  │  │  ├─en-US
│      │  │  │  │      MtdComponent.resources.dll
│      │  │  │  │      MtdFramework.resources.dll
│      │  │  │  │      MtdLibrary.resources.dll
│      │  │  │  │      MtdMotorControl.resources.dll
│      │  │  │  │      RobotUiLibrary.resources.dll
│      │  │  │  │
│      │  │  │  └─zh-TW
│      │  │  │          MtdComponent.resources.dll
│      │  │  │          MtdFramework.resources.dll
│      │  │  │          MtdLibrary.resources.dll
│      │  │  │          MtdMotorControl.resources.dll
│      │  │  │          RobotUiLibrary.resources.dll
│      │  │  │
│      │  │  ├─Release
│      │  │  │  │  AdvMotAPI.dll
│      │  │  │  │  AdvMotProject.dll
│      │  │  │  │  AdvMotProject.pdb
│      │  │  │  │  AMS.Profile.dll
│      │  │  │  │  Automation.BDaq.dll
│      │  │  │  │  Communication.dll
│      │  │  │  │  IoControl.dll
│      │  │  │  │  IoControl.pdb
│      │  │  │  │  Keyence.AutoID.SDK.dll
│      │  │  │  │  MathNet.Numerics.dll
│      │  │  │  │  MathNet.Numerics.xml
│      │  │  │  │  MQTTnet.dll
│      │  │  │  │  MQTTnet.Extensions.ManagedClient.dll
│      │  │  │  │  MQTTnet.Extensions.ManagedClient.xml
│      │  │  │  │  MQTTnet.xml
│      │  │  │  │  MtdComponent.dll
│      │  │  │  │  MtdComponent.pdb
│      │  │  │  │  MtdFramework.dll
│      │  │  │  │  MtdFramework.pdb
│      │  │  │  │  MtdLibrary.Data.dll
│      │  │  │  │  MtdLibrary.Data.pdb
│      │  │  │  │  MtdLibrary.DisplayControl.Base.dll
│      │  │  │  │  MtdLibrary.DisplayControl.Base.pdb
│      │  │  │  │  MtdLibrary.dll
│      │  │  │  │  MtdLibrary.MqttComm.dll
│      │  │  │  │  MtdLibrary.MqttComm.pdb
│      │  │  │  │  MtdLibrary.pdb
│      │  │  │  │  MtdLibrary.Tool.dll
│      │  │  │  │  MtdLibrary.Tool.pdb
│      │  │  │  │  MtdMotorControl.dll
│      │  │  │  │  MtdMotorControl.pdb
│      │  │  │  │  Newtonsoft.Json.dll
│      │  │  │  │  Newtonsoft.Json.xml
│      │  │  │  │  RobotMath.dll
│      │  │  │  │  RobotMath.pdb
│      │  │  │  │  RobotUiLibrary.dll
│      │  │  │  │  RobotUiLibrary.pdb
│      │  │  │  │  VncClientControlCommon.dll
│      │  │  │  │  VncClientControlCommonLib.dll
│      │  │  │  │
│      │  │  │  ├─en-US
│      │  │  │  │      MtdComponent.resources.dll
│      │  │  │  │      MtdFramework.resources.dll
│      │  │  │  │      MtdLibrary.resources.dll
│      │  │  │  │      MtdMotorControl.resources.dll
│      │  │  │  │      RobotUiLibrary.resources.dll
│      │  │  │  │
│      │  │  │  └─zh-TW
│      │  │  │          MtdComponent.resources.dll
│      │  │  │          MtdFramework.resources.dll
│      │  │  │          MtdLibrary.resources.dll
│      │  │  │          MtdMotorControl.resources.dll
│      │  │  │          RobotUiLibrary.resources.dll
│      │  │  │
│      │  │  ├─VirtualIO
│      │  │  │  │  AMS.Profile.dll
│      │  │  │  │  MathNet.Numerics.dll
│      │  │  │  │  MathNet.Numerics.xml
│      │  │  │  │  MQTTnet.dll
│      │  │  │  │  MQTTnet.Extensions.ManagedClient.dll
│      │  │  │  │  MQTTnet.Extensions.ManagedClient.xml
│      │  │  │  │  MQTTnet.xml
│      │  │  │  │  MtdLibrary.Data.dll
│      │  │  │  │  MtdLibrary.Data.pdb
│      │  │  │  │  MtdLibrary.DisplayControl.Base.dll
│      │  │  │  │  MtdLibrary.DisplayControl.Base.pdb
│      │  │  │  │  MtdLibrary.dll
│      │  │  │  │  MtdLibrary.dll.config
│      │  │  │  │  MtdLibrary.MqttComm.dll
│      │  │  │  │  MtdLibrary.MqttComm.pdb
│      │  │  │  │  MtdLibrary.pdb
│      │  │  │  │  MtdLibrary.Tool.dll
│      │  │  │  │  MtdLibrary.Tool.pdb
│      │  │  │  │  Newtonsoft.Json.dll
│      │  │  │  │  Newtonsoft.Json.xml
│      │  │  │  │  NModbus4.dll
│      │  │  │  │  NModbus4.xml
│      │  │  │  │  RobotMath.dll
│      │  │  │  │  RobotMath.pdb
│      │  │  │  │  RobotUiLibrary.dll
│      │  │  │  │  RobotUiLibrary.pdb
│      │  │  │  │
│      │  │  │  ├─en-US
│      │  │  │  │      MtdLibrary.resources.dll
│      │  │  │  │      RobotUiLibrary.resources.dll
│      │  │  │  │
│      │  │  │  └─zh-TW
│      │  │  │          MtdLibrary.resources.dll
│      │  │  │          RobotUiLibrary.resources.dll
│      │  │  │
│      │  │  └─x86
│      │  │      ├─Debug
│      │  │      │      AMS.Profile.dll
│      │  │      │      MtdLibrary.dll
│      │  │      │      MtdLibrary.pdb
│      │  │      │      RobotUiLibrary.dll
│      │  │      │      RobotUiLibrary.pdb
│      │  │      │
│      │  │      ├─Release
│      │  │      └─VirtualIO
│      │  │              AMS.Profile.dll
│      │  │              MtdLibrary.dll
│      │  │              MtdLibrary.pdb
│      │  │              RobotUiLibrary.dll
│      │  │              RobotUiLibrary.pdb
│      │  │
│      │  ├─FTP
│      │  │      FtpExtension.cs
│      │  │      FtpWebRequest.cs
│      │  │
│      │  ├─obj
│      │  │  ├─Debug
│      │  │  │  │  .NETFramework,Version=v4.5.2.AssemblyAttributes.cs
│      │  │  │  │  .NETFramework,Version=v4.7.2.AssemblyAttributes.cs
│      │  │  │  │  CoreCompileInputs.cache
│      │  │  │  │  DesignTimeResolveAssemblyReferences.cache
│      │  │  │  │  DesignTimeResolveAssemblyReferencesInput.cache
│      │  │  │  │  RobotUiLibrary.csproj.AssemblyReference.cache
│      │  │  │  │  RobotUiLibrary.csproj.CopyComplete
│      │  │  │  │  RobotUiLibrary.csproj.CoreCompileInputs.cache
│      │  │  │  │  RobotUiLibrary.csproj.FileListAbsolute.txt
│      │  │  │  │  RobotUiLibrary.csproj.GenerateResource.Cache
│      │  │  │  │  RobotUiLibrary.csprojResolveAssemblyReference.cache
│      │  │  │  │  RobotUiLibrary.dll
│      │  │  │  │  RobotUiLibrary.ForceRelaxSelectionForm.resources
│      │  │  │  │  RobotUiLibrary.pdb
│      │  │  │  │  RobotUiLibrary.Resources.RobotUIControl.en-US.resources
│      │  │  │  │  RobotUiLibrary.Resources.RobotUIControl.zh-TW.resources
│      │  │  │  │  RobotUiLibrary.RobotPositionAdjusterUI.resources
│      │  │  │  │  RobotUiLibrary.RobotPositionTunerUI.resources
│      │  │  │  │  RobotUiLibrary.RobotUiControl.resources
│      │  │  │  │  TemporaryGeneratedFile_036C0B5B-1481-4323-8D20-8F5ADCB23D92.cs
│      │  │  │  │  TemporaryGeneratedFile_5937a670-0e60-4077-877b-f7221da3dda1.cs
│      │  │  │  │  TemporaryGeneratedFile_E7A71F73-0F8D-4B9B-B56E-8E70B10BC5D3.cs
│      │  │  │  │
│      │  │  │  ├─en-US
│      │  │  │  │      RobotUiLibrary.resources.dll
│      │  │  │  │
│      │  │  │  ├─TempPE
│      │  │  │  └─zh-TW
│      │  │  │          RobotUiLibrary.resources.dll
│      │  │  │
│      │  │  ├─Release
│      │  │  │  │  .NETFramework,Version=v4.7.2.AssemblyAttributes.cs
│      │  │  │  │  build.force
│      │  │  │  │  DesignTimeResolveAssemblyReferences.cache
│      │  │  │  │  DesignTimeResolveAssemblyReferencesInput.cache
│      │  │  │  │  EpsonRobotClass.RobotPositionTunerUI.resources
│      │  │  │  │  RobotUiLibrary.csproj.AssemblyReference.cache
│      │  │  │  │  RobotUiLibrary.csproj.FileListAbsolute.txt
│      │  │  │  │  RobotUiLibrary.csproj.GenerateResource.Cache
│      │  │  │  │  RobotUiLibrary.csprojResolveAssemblyReference.cache
│      │  │  │  │  RobotUiLibrary.dll
│      │  │  │  │  RobotUiLibrary.ForceRelaxSelectionForm.resources
│      │  │  │  │  RobotUiLibrary.pdb
│      │  │  │  │  RobotUiLibrary.Resources.RobotUIControl.en-US.resources
│      │  │  │  │  RobotUiLibrary.Resources.RobotUIControl.zh-TW.resources
│      │  │  │  │  RobotUiLibrary.RobotPositionAdjusterUI.resources
│      │  │  │  │  RobotUiLibrary.RobotPositionTunerUI.resources
│      │  │  │  │  RobotUiLibrary.RobotUiControl.resources
│      │  │  │  │  TemporaryGeneratedFile_036C0B5B-1481-4323-8D20-8F5ADCB23D92.cs
│      │  │  │  │  TemporaryGeneratedFile_5937a670-0e60-4077-877b-f7221da3dda1.cs
│      │  │  │  │  TemporaryGeneratedFile_E7A71F73-0F8D-4B9B-B56E-8E70B10BC5D3.cs
│      │  │  │  │
│      │  │  │  ├─en-US
│      │  │  │  │      RobotUiLibrary.resources.dll
│      │  │  │  │
│      │  │  │  ├─TempPE
│      │  │  │  └─zh-TW
│      │  │  │          RobotUiLibrary.resources.dll
│      │  │  │
│      │  │  ├─VirtualIO
│      │  │  │  │  .NETFramework,Version=v4.7.2.AssemblyAttributes.cs
│      │  │  │  │  DesignTimeResolveAssemblyReferencesInput.cache
│      │  │  │  │  RobotUiLibrary.csproj.AssemblyReference.cache
│      │  │  │  │  RobotUiLibrary.csproj.CopyComplete
│      │  │  │  │  RobotUiLibrary.csproj.CoreCompileInputs.cache
│      │  │  │  │  RobotUiLibrary.csproj.FileListAbsolute.txt
│      │  │  │  │  RobotUiLibrary.csproj.GenerateResource.cache
│      │  │  │  │  RobotUiLibrary.dll
│      │  │  │  │  RobotUiLibrary.ForceRelaxSelectionForm.resources
│      │  │  │  │  RobotUiLibrary.pdb
│      │  │  │  │  RobotUiLibrary.Resources.RobotUIControl.en-US.resources
│      │  │  │  │  RobotUiLibrary.Resources.RobotUIControl.zh-TW.resources
│      │  │  │  │  RobotUiLibrary.RobotPositionAdjusterUI.resources
│      │  │  │  │  RobotUiLibrary.RobotPositionTunerUI.resources
│      │  │  │  │  RobotUiLibrary.RobotUiControl.resources
│      │  │  │  │  TemporaryGeneratedFile_036C0B5B-1481-4323-8D20-8F5ADCB23D92.cs
│      │  │  │  │  TemporaryGeneratedFile_5937a670-0e60-4077-877b-f7221da3dda1.cs
│      │  │  │  │  TemporaryGeneratedFile_E7A71F73-0F8D-4B9B-B56E-8E70B10BC5D3.cs
│      │  │  │  │
│      │  │  │  ├─en-US
│      │  │  │  │      RobotUiLibrary.resources.dll
│      │  │  │  │
│      │  │  │  ├─TempPE
│      │  │  │  └─zh-TW
│      │  │  │          RobotUiLibrary.resources.dll
│      │  │  │
│      │  │  └─x86
│      │  │      ├─Debug
│      │  │      │  │  .NETFramework,Version=v4.7.2.AssemblyAttributes.cs
│      │  │      │  │  DesignTimeResolveAssemblyReferencesInput.cache
│      │  │      │  │  EpsonRobotClass.RobotPositionTunerUI.resources
│      │  │      │  │  RobotUiLibrary.csproj.FileListAbsolute.txt
│      │  │      │  │  RobotUiLibrary.csproj.GenerateResource.Cache
│      │  │      │  │  RobotUiLibrary.csprojResolveAssemblyReference.cache
│      │  │      │  │  RobotUiLibrary.dll
│      │  │      │  │  RobotUiLibrary.pdb
│      │  │      │  │  RobotUiLibrary.RobotPositionAdjusterUI.resources
│      │  │      │  │  RobotUiLibrary.RobotUiControl.resources
│      │  │      │  │  TemporaryGeneratedFile_036C0B5B-1481-4323-8D20-8F5ADCB23D92.cs
│      │  │      │  │  TemporaryGeneratedFile_5937a670-0e60-4077-877b-f7221da3dda1.cs
│      │  │      │  │  TemporaryGeneratedFile_E7A71F73-0F8D-4B9B-B56E-8E70B10BC5D3.cs
│      │  │      │  │
│      │  │      │  └─TempPE
│      │  │      ├─Release
│      │  │      │      .NETFramework,Version=v4.7.2.AssemblyAttributes.cs
│      │  │      │      RobotUiLibrary.csproj.AssemblyReference.cache
│      │  │      │
│      │  │      └─VirtualIO
│      │  │          │  .NETFramework,Version=v4.7.2.AssemblyAttributes.cs
│      │  │          │  build.force
│      │  │          │  DesignTimeResolveAssemblyReferencesInput.cache
│      │  │          │  EpsonRobotClass.RobotPositionTunerUI.resources
│      │  │          │  RobotUiLibrary.csproj.FileListAbsolute.txt
│      │  │          │  RobotUiLibrary.csproj.GenerateResource.Cache
│      │  │          │  RobotUiLibrary.csprojResolveAssemblyReference.cache
│      │  │          │  RobotUiLibrary.dll
│      │  │          │  RobotUiLibrary.pdb
│      │  │          │  RobotUiLibrary.RobotPositionAdjusterUI.resources
│      │  │          │  RobotUiLibrary.RobotUiControl.resources
│      │  │          │  TemporaryGeneratedFile_036C0B5B-1481-4323-8D20-8F5ADCB23D92.cs
│      │  │          │  TemporaryGeneratedFile_5937a670-0e60-4077-877b-f7221da3dda1.cs
│      │  │          │  TemporaryGeneratedFile_E7A71F73-0F8D-4B9B-B56E-8E70B10BC5D3.cs
│      │  │          │
│      │  │          └─TempPE
│      │  ├─Properties
│      │  │      AssemblyInfo.cs
│      │  │
│      │  ├─Resources
│      │  │      RobotUIControl.en-US.resx
│      │  │      RobotUIControl.zh-TW.resx
│      │  │
│      │  └─RoutePlanner
│      │          PointNodeCreator.cs
│      │          RobotPathManager.cs
│      │          RoutePlanner.cs
│      │
│      └─RobotUITest
│          │  App.config
│          │  Program.cs
│          │  RobotPathCreator.cs
│          │  RobotUITest.csproj
│          │  RobotUI_Example.cs
│          │  RobotUI_Example.Designer.cs
│          │  RobotUI_Example.resx
│          │
│          ├─bin
│          │  ├─Debug
│          │  │      AMS.Profile.dll
│          │  │      MtdLibrary.dll
│          │  │      MtdLibrary.dll.config
│          │  │      MtdLibrary.pdb
│          │  │      RobotUiLibrary.dll
│          │  │      RobotUiLibrary.pdb
│          │  │      RobotUITest.exe
│          │  │      RobotUITest.exe.config
│          │  │      RobotUITest.pdb
│          │  │
│          │  └─Release
│          ├─obj
│          │  ├─Debug
│          │  │  │  .NETFramework,Version=v4.5.2.AssemblyAttributes.cs
│          │  │  │  build.force
│          │  │  │  CoreCompileInputs.cache
│          │  │  │  DesignTimeResolveAssemblyReferencesInput.cache
│          │  │  │  RobotUITest.csproj.AssemblyReference.cache
│          │  │  │  RobotUITest.csproj.FileListAbsolute.txt
│          │  │  │  RobotUITest.csproj.GenerateResource.Cache
│          │  │  │  RobotUITest.csprojResolveAssemblyReference.cache
│          │  │  │  RobotUITest.exe
│          │  │  │  RobotUITest.Form1.resources
│          │  │  │  RobotUITest.pdb
│          │  │  │  RobotUITest.Properties.Resources.resources
│          │  │  │  TemporaryGeneratedFile_036C0B5B-1481-4323-8D20-8F5ADCB23D92.cs
│          │  │  │  TemporaryGeneratedFile_5937a670-0e60-4077-877b-f7221da3dda1.cs
│          │  │  │  TemporaryGeneratedFile_E7A71F73-0F8D-4B9B-B56E-8E70B10BC5D3.cs
│          │  │  │
│          │  │  └─TempPE
│          │  └─Release
│          │          .NETFramework,Version=v4.5.2.AssemblyAttributes.cs
│          │
│          └─Properties
│                  AssemblyInfo.cs
│                  Resources.Designer.cs
│                  Resources.resx
│                  Settings.Designer.cs
│                  Settings.settings
│
├─mtd-share-lib-robotuilibrary_BK
│  ├─EpsonRCCode
│  │      DigitalTwin.prg
│  │      ForceMethods.prg
│  │      Main.prg
│  │      PathCheck.prg
│  │
│  └─RobotUiLibrary
│      ├─.vs
│      │  └─RobotUiLibrary
│      │      └─v14
│      │              .suo
│      │
│      ├─RobotUiLibrary
│      │  │  AMS.Profile.dll
│      │  │  EpsonRobot.cs
│      │  │  EpsonRobot.cs.bak
│      │  │  ForceRelaxSelectionForm.cs
│      │  │  ForceRelaxSelectionForm.Designer.cs
│      │  │  ForceRelaxSelectionForm.resx
│      │  │  NachiRobot.cs
│      │  │  packages.config
│      │  │  RobotBase.cs
│      │  │  RobotPositionAdjusterUI.cs
│      │  │  RobotPositionAdjusterUI.Designer.cs
│      │  │  RobotPositionAdjusterUI.resx
│      │  │  RobotPositionTuner.cs
│      │  │  RobotPositionTunerUI.cs
│      │  │  RobotPositionTunerUI.Designer.cs
│      │  │  RobotPositionTunerUI.resx
│      │  │  RobotProperty.cs
│      │  │  RobotSetting.cs
│      │  │  RobotUIControl.cs
│      │  │  RobotUIControl.Designer.cs
│      │  │  RobotUIControl.resx
│      │  │  RobotUiLibrary.csproj
│      │  │  RobotUiLibrary.csproj.vspscc
│      │  │  TcpIPCommunication.cs
│      │  │  TcpIPCommunication.cs.bak
│      │  │  VirtualRobot.cs
│      │  │
│      │  ├─AutoInitial
│      │  │      AutoInitialRobot.cs
│      │  │
│      │  ├─bin
│      │  │  ├─Debug
│      │  │  │  │  AdvMotAPI.dll
│      │  │  │  │  AdvMotProject.dll
│      │  │  │  │  AdvMotProject.pdb
│      │  │  │  │  AMS.Profile.dll
│      │  │  │  │  Automation.BDaq.dll
│      │  │  │  │  Communication.dll
│      │  │  │  │  IoControl.dll
│      │  │  │  │  IoControl.dll.config
│      │  │  │  │  IoControl.pdb
│      │  │  │  │  Keyence.AutoID.SDK.dll
│      │  │  │  │  MathNet.Numerics.dll
│      │  │  │  │  MathNet.Numerics.xml
│      │  │  │  │  MQTTnet.dll
│      │  │  │  │  MQTTnet.Extensions.ManagedClient.dll
│      │  │  │  │  MQTTnet.Extensions.ManagedClient.xml
│      │  │  │  │  MQTTnet.xml
│      │  │  │  │  MtdComponent.dll
│      │  │  │  │  MtdComponent.pdb
│      │  │  │  │  MtdFramework.dll
│      │  │  │  │  MtdFramework.dll.config
│      │  │  │  │  MtdFramework.pdb
│      │  │  │  │  MtdLibrary.Data.dll
│      │  │  │  │  MtdLibrary.Data.pdb
│      │  │  │  │  MtdLibrary.DisplayControl.Base.dll
│      │  │  │  │  MtdLibrary.DisplayControl.Base.pdb
│      │  │  │  │  MtdLibrary.dll
│      │  │  │  │  MtdLibrary.dll.config
│      │  │  │  │  MtdLibrary.MqttComm.dll
│      │  │  │  │  MtdLibrary.MqttComm.pdb
│      │  │  │  │  MtdLibrary.pdb
│      │  │  │  │  MtdLibrary.Tool.dll
│      │  │  │  │  MtdLibrary.Tool.pdb
│      │  │  │  │  MtdMotorControl.dll
│      │  │  │  │  MtdMotorControl.pdb
│      │  │  │  │  Newtonsoft.Json.dll
│      │  │  │  │  Newtonsoft.Json.xml
│      │  │  │  │  RobotMath.dll
│      │  │  │  │  RobotMath.pdb
│      │  │  │  │  RobotUiLibrary.dll
│      │  │  │  │  RobotUiLibrary.pdb
│      │  │  │  │  VncClientControlCommon.dll
│      │  │  │  │  VncClientControlCommonLib.dll
│      │  │  │  │
│      │  │  │  ├─en-US
│      │  │  │  │      MtdComponent.resources.dll
│      │  │  │  │      MtdFramework.resources.dll
│      │  │  │  │      MtdLibrary.resources.dll
│      │  │  │  │      MtdMotorControl.resources.dll
│      │  │  │  │      RobotUiLibrary.resources.dll
│      │  │  │  │
│      │  │  │  └─zh-TW
│      │  │  │          MtdComponent.resources.dll
│      │  │  │          MtdFramework.resources.dll
│      │  │  │          MtdLibrary.resources.dll
│      │  │  │          MtdMotorControl.resources.dll
│      │  │  │          RobotUiLibrary.resources.dll
│      │  │  │
│      │  │  ├─Release
│      │  │  │      AMS.Profile.dll
│      │  │  │      MtdLibrary.dll
│      │  │  │      MtdLibrary.pdb
│      │  │  │      RobotUiLibrary.dll
│      │  │  │      RobotUiLibrary.pdb
│      │  │  │
│      │  │  ├─VirtualIO
│      │  │  │  │  AdvMotAPI.dll
│      │  │  │  │  AdvMotProject.dll
│      │  │  │  │  AdvMotProject.pdb
│      │  │  │  │  AMS.Profile.dll
│      │  │  │  │  Automation.BDaq.dll
│      │  │  │  │  Communication.dll
│      │  │  │  │  IoControl.dll
│      │  │  │  │  IoControl.dll.config
│      │  │  │  │  IoControl.pdb
│      │  │  │  │  Keyence.AutoID.SDK.dll
│      │  │  │  │  MathNet.Numerics.dll
│      │  │  │  │  MathNet.Numerics.xml
│      │  │  │  │  MQTTnet.dll
│      │  │  │  │  MQTTnet.Extensions.ManagedClient.dll
│      │  │  │  │  MQTTnet.Extensions.ManagedClient.xml
│      │  │  │  │  MQTTnet.xml
│      │  │  │  │  MtdComponent.dll
│      │  │  │  │  MtdComponent.pdb
│      │  │  │  │  MtdFramework.dll
│      │  │  │  │  MtdFramework.dll.config
│      │  │  │  │  MtdFramework.pdb
│      │  │  │  │  MtdLibrary.Data.dll
│      │  │  │  │  MtdLibrary.Data.pdb
│      │  │  │  │  MtdLibrary.DisplayControl.Base.dll
│      │  │  │  │  MtdLibrary.DisplayControl.Base.pdb
│      │  │  │  │  MtdLibrary.dll
│      │  │  │  │  MtdLibrary.dll.config
│      │  │  │  │  MtdLibrary.MqttComm.dll
│      │  │  │  │  MtdLibrary.MqttComm.pdb
│      │  │  │  │  MtdLibrary.pdb
│      │  │  │  │  MtdLibrary.Tool.dll
│      │  │  │  │  MtdLibrary.Tool.pdb
│      │  │  │  │  Newtonsoft.Json.dll
│      │  │  │  │  Newtonsoft.Json.xml
│      │  │  │  │  RobotMath.dll
│      │  │  │  │  RobotMath.pdb
│      │  │  │  │  RobotUiLibrary.dll
│      │  │  │  │  RobotUiLibrary.pdb
│      │  │  │  │  VncClientControlCommon.dll
│      │  │  │  │  VncClientControlCommonLib.dll
│      │  │  │  │
│      │  │  │  ├─en-US
│      │  │  │  │      MtdComponent.resources.dll
│      │  │  │  │      MtdFramework.resources.dll
│      │  │  │  │      MtdLibrary.resources.dll
│      │  │  │  │      RobotUiLibrary.resources.dll
│      │  │  │  │
│      │  │  │  └─zh-TW
│      │  │  │          MtdComponent.resources.dll
│      │  │  │          MtdFramework.resources.dll
│      │  │  │          MtdLibrary.resources.dll
│      │  │  │          RobotUiLibrary.resources.dll
│      │  │  │
│      │  │  └─x86
│      │  │      ├─Debug
│      │  │      │      AMS.Profile.dll
│      │  │      │      MtdLibrary.dll
│      │  │      │      MtdLibrary.pdb
│      │  │      │      RobotUiLibrary.dll
│      │  │      │      RobotUiLibrary.pdb
│      │  │      │
│      │  │      ├─Release
│      │  │      └─VirtualIO
│      │  │              AMS.Profile.dll
│      │  │              MtdLibrary.dll
│      │  │              MtdLibrary.pdb
│      │  │              RobotUiLibrary.dll
│      │  │              RobotUiLibrary.pdb
│      │  │
│      │  ├─FTP
│      │  │      FtpExtension.cs
│      │  │      FtpWebRequest.cs
│      │  │
│      │  ├─obj
│      │  │  ├─Debug
│      │  │  │  │  .NETFramework,Version=v4.7.2.AssemblyAttributes.cs
│      │  │  │  │  CoreCompileInputs.cache
│      │  │  │  │  DesignTimeResolveAssemblyReferences.cache
│      │  │  │  │  DesignTimeResolveAssemblyReferencesInput.cache
│      │  │  │  │  EpsonRobotClass.RobotPositionTunerUI.resources
│      │  │  │  │  RobotUiLibrary.csproj.AssemblyReference.cache
│      │  │  │  │  RobotUiLibrary.csproj.CopyComplete
│      │  │  │  │  RobotUiLibrary.csproj.CoreCompileInputs.cache
│      │  │  │  │  RobotUiLibrary.csproj.FileListAbsolute.txt
│      │  │  │  │  RobotUiLibrary.csproj.GenerateResource.cache
│      │  │  │  │  RobotUiLibrary.csprojResolveAssemblyReference.cache
│      │  │  │  │  RobotUiLibrary.dll
│      │  │  │  │  RobotUiLibrary.ForceRelaxSelectionForm.resources
│      │  │  │  │  RobotUiLibrary.pdb
│      │  │  │  │  RobotUiLibrary.Resources.RobotUIControl.en-US.resources
│      │  │  │  │  RobotUiLibrary.Resources.RobotUIControl.zh-TW.resources
│      │  │  │  │  RobotUiLibrary.RobotPositionAdjusterUI.resources
│      │  │  │  │  RobotUiLibrary.RobotPositionTunerUI.resources
│      │  │  │  │  RobotUiLibrary.RobotUiControl.resources
│      │  │  │  │  TemporaryGeneratedFile_036C0B5B-1481-4323-8D20-8F5ADCB23D92.cs
│      │  │  │  │  TemporaryGeneratedFile_5937a670-0e60-4077-877b-f7221da3dda1.cs
│      │  │  │  │  TemporaryGeneratedFile_E7A71F73-0F8D-4B9B-B56E-8E70B10BC5D3.cs
│      │  │  │  │
│      │  │  │  ├─en-US
│      │  │  │  │      RobotUiLibrary.resources.dll
│      │  │  │  │
│      │  │  │  ├─TempPE
│      │  │  │  └─zh-TW
│      │  │  │          RobotUiLibrary.resources.dll
│      │  │  │
│      │  │  ├─Release
│      │  │  │  │  DesignTimeResolveAssemblyReferences.cache
│      │  │  │  │  DesignTimeResolveAssemblyReferencesInput.cache
│      │  │  │  │  EpsonRobotClass.RobotPositionTunerUI.resources
│      │  │  │  │  RobotUiLibrary.csproj.FileListAbsolute.txt
│      │  │  │  │  RobotUiLibrary.csproj.GenerateResource.Cache
│      │  │  │  │  RobotUiLibrary.csprojResolveAssemblyReference.cache
│      │  │  │  │  RobotUiLibrary.dll
│      │  │  │  │  RobotUiLibrary.pdb
│      │  │  │  │  RobotUiLibrary.RobotPositionAdjusterUI.resources
│      │  │  │  │  RobotUiLibrary.RobotUiControl.resources
│      │  │  │  │  TemporaryGeneratedFile_036C0B5B-1481-4323-8D20-8F5ADCB23D92.cs
│      │  │  │  │  TemporaryGeneratedFile_5937a670-0e60-4077-877b-f7221da3dda1.cs
│      │  │  │  │  TemporaryGeneratedFile_E7A71F73-0F8D-4B9B-B56E-8E70B10BC5D3.cs
│      │  │  │  │
│      │  │  │  └─TempPE
│      │  │  ├─VirtualIO
│      │  │  │  │  .NETFramework,Version=v4.7.2.AssemblyAttributes.cs
│      │  │  │  │  build.force
│      │  │  │  │  DesignTimeResolveAssemblyReferencesInput.cache
│      │  │  │  │  RobotUiLibrary.csproj.AssemblyReference.cache
│      │  │  │  │  RobotUiLibrary.csproj.CopyComplete
│      │  │  │  │  RobotUiLibrary.csproj.CoreCompileInputs.cache
│      │  │  │  │  RobotUiLibrary.csproj.FileListAbsolute.txt
│      │  │  │  │  RobotUiLibrary.csproj.GenerateResource.cache
│      │  │  │  │  RobotUiLibrary.dll
│      │  │  │  │  RobotUiLibrary.pdb
│      │  │  │  │  RobotUiLibrary.Resources.RobotUIControl.en-US.resources
│      │  │  │  │  RobotUiLibrary.Resources.RobotUIControl.zh-TW.resources
│      │  │  │  │  RobotUiLibrary.RobotPositionAdjusterUI.resources
│      │  │  │  │  RobotUiLibrary.RobotPositionTunerUI.resources
│      │  │  │  │  RobotUiLibrary.RobotUiControl.resources
│      │  │  │  │  TemporaryGeneratedFile_036C0B5B-1481-4323-8D20-8F5ADCB23D92.cs
│      │  │  │  │  TemporaryGeneratedFile_5937a670-0e60-4077-877b-f7221da3dda1.cs
│      │  │  │  │  TemporaryGeneratedFile_E7A71F73-0F8D-4B9B-B56E-8E70B10BC5D3.cs
│      │  │  │  │
│      │  │  │  ├─en-US
│      │  │  │  │      RobotUiLibrary.resources.dll
│      │  │  │  │
│      │  │  │  ├─TempPE
│      │  │  │  └─zh-TW
│      │  │  │          RobotUiLibrary.resources.dll
│      │  │  │
│      │  │  └─x86
│      │  │      ├─Debug
│      │  │      │  │  DesignTimeResolveAssemblyReferencesInput.cache
│      │  │      │  │  EpsonRobotClass.RobotPositionTunerUI.resources
│      │  │      │  │  RobotUiLibrary.csproj.FileListAbsolute.txt
│      │  │      │  │  RobotUiLibrary.csproj.GenerateResource.Cache
│      │  │      │  │  RobotUiLibrary.csprojResolveAssemblyReference.cache
│      │  │      │  │  RobotUiLibrary.dll
│      │  │      │  │  RobotUiLibrary.pdb
│      │  │      │  │  RobotUiLibrary.RobotPositionAdjusterUI.resources
│      │  │      │  │  RobotUiLibrary.RobotUiControl.resources
│      │  │      │  │  TemporaryGeneratedFile_036C0B5B-1481-4323-8D20-8F5ADCB23D92.cs
│      │  │      │  │  TemporaryGeneratedFile_5937a670-0e60-4077-877b-f7221da3dda1.cs
│      │  │      │  │  TemporaryGeneratedFile_E7A71F73-0F8D-4B9B-B56E-8E70B10BC5D3.cs
│      │  │      │  │
│      │  │      │  └─TempPE
│      │  │      └─VirtualIO
│      │  │          │  build.force
│      │  │          │  DesignTimeResolveAssemblyReferencesInput.cache
│      │  │          │  EpsonRobotClass.RobotPositionTunerUI.resources
│      │  │          │  RobotUiLibrary.csproj.FileListAbsolute.txt
│      │  │          │  RobotUiLibrary.csproj.GenerateResource.Cache
│      │  │          │  RobotUiLibrary.csprojResolveAssemblyReference.cache
│      │  │          │  RobotUiLibrary.dll
│      │  │          │  RobotUiLibrary.pdb
│      │  │          │  RobotUiLibrary.RobotPositionAdjusterUI.resources
│      │  │          │  RobotUiLibrary.RobotUiControl.resources
│      │  │          │  TemporaryGeneratedFile_036C0B5B-1481-4323-8D20-8F5ADCB23D92.cs
│      │  │          │  TemporaryGeneratedFile_5937a670-0e60-4077-877b-f7221da3dda1.cs
│      │  │          │  TemporaryGeneratedFile_E7A71F73-0F8D-4B9B-B56E-8E70B10BC5D3.cs
│      │  │          │
│      │  │          └─TempPE
│      │  ├─Properties
│      │  │      AssemblyInfo.cs
│      │  │
│      │  ├─Resources
│      │  │      RobotUIControl.en-US.resx
│      │  │      RobotUIControl.zh-TW.resx
│      │  │
│      │  └─RoutePlanner
│      │          PointNodeCreator.cs
│      │          RobotPathManager.cs
│      │          RoutePlanner.cs
│      │
│      └─RobotUITest
│          │  App.config
│          │  Program.cs
│          │  RobotPathCreator.cs
│          │  RobotUITest.csproj
│          │  RobotUI_Example.cs
│          │  RobotUI_Example.Designer.cs
│          │  RobotUI_Example.resx
│          │
│          ├─bin
│          │  └─Debug
│          │          AMS.Profile.dll
│          │          MtdLibrary.dll
│          │          MtdLibrary.dll.config
│          │          MtdLibrary.pdb
│          │          RobotUiLibrary.dll
│          │          RobotUiLibrary.pdb
│          │          RobotUITest.exe
│          │          RobotUITest.exe.config
│          │          RobotUITest.pdb
│          │
│          ├─obj
│          │  └─Debug
│          │      │  build.force
│          │      │  CoreCompileInputs.cache
│          │      │  DesignTimeResolveAssemblyReferencesInput.cache
│          │      │  RobotUITest.csproj.FileListAbsolute.txt
│          │      │  RobotUITest.csproj.GenerateResource.Cache
│          │      │  RobotUITest.csprojResolveAssemblyReference.cache
│          │      │  RobotUITest.exe
│          │      │  RobotUITest.Form1.resources
│          │      │  RobotUITest.pdb
│          │      │  RobotUITest.Properties.Resources.resources
│          │      │  TemporaryGeneratedFile_036C0B5B-1481-4323-8D20-8F5ADCB23D92.cs
│          │      │  TemporaryGeneratedFile_5937a670-0e60-4077-877b-f7221da3dda1.cs
│          │      │  TemporaryGeneratedFile_E7A71F73-0F8D-4B9B-B56E-8E70B10BC5D3.cs
│          │      │
│          │      └─TempPE
│          └─Properties
│                  AssemblyInfo.cs
│                  Resources.Designer.cs
│                  Resources.resx
│                  Settings.Designer.cs
│                  Settings.settings
│
├─MtdEditor.Library.VisionAlignment
│  │  AlignmentLog.cs
│  │  app.config
│  │  MtdVisionAlignment.csproj
│  │  MtdVisionAlignment.csproj.vspscc
│  │  packages.config
│  │
│  ├─Calibration
│  ├─Controller
│  │  │  AbsEyeCalib.cs
│  │  │  AbsEyeHandAlignment.cs
│  │  │  EyeInHandAlignment.cs
│  │  │  EyeToHandAlignment.cs
│  │  │  EyeToTargetAlignment.cs
│  │  │  HandEyeCalibPythonManager.cs
│  │  │  IAlignment.cs
│  │  │
│  │  └─CoordAlign
│  │          EyeInHandCoordinateAlign.cs
│  │
│  ├─Data
│  │      AbsCalibData.cs
│  │      ConvertToString.cs
│  │      EyeCoordData.cs
│  │      EyeInHandAlignCoordData.cs
│  │      EyeInHandData.cs
│  │      EyeToHandData.cs
│  │      EyeToTargetData.cs
│  │      HandEyeData.cs
│  │      MotionPoint.cs
│  │
│  ├─EnumType
│  │      CalculationResult.cs
│  │      Plane.cs
│  │      RotatDirection.cs
│  │      VisionAlignmentType.cs
│  │
│  ├─ExecutePython
│  │  │  ProcessManager.cs
│  │  │  PythonCmdManager.cs
│  │  │
│  │  └─HandEyeCalib
│  │          CameraHandCalib.cs
│  │          CameraHandCalibParameter.cs
│  │          CameraInHandCalib.cs
│  │          CameraToHandCalib.cs
│  │          eCalibBoardType.cs
│  │
│  ├─ImgProcForCalib
│  │      FormVisionCalib.cs
│  │      FormVisionCalib.Designer.cs
│  │      FormVisionCalib.resx
│  │      FormVisionCoordAlign.cs
│  │      FormVisionCoordAlign.Designer.cs
│  │      FormVisionCoordAlign.resx
│  │      ImgProc.cs
│  │      ImgProcStandardMark.cs
│  │
│  ├─Library
│  │      AMS.Profile.dll
│  │      NationalInstruments.Common.dll
│  │      NationalInstruments.Vision.Common.dll
│  │      NationalInstruments.Vision.dll
│  │
│  ├─Properties
│  │      AssemblyInfo.cs
│  │
│  ├─PythonTool
│  │  └─HandEyeCalib
│  │      │  AbsHandEyeCalib.py
│  │      │  CalibEnum.py
│  │      │  Camera.py
│  │      │  Coord.py
│  │      │  EyeInHandCalib.py
│  │      │  EyeToHandCalib.py
│  │      │  HandEyeCalibManager.py
│  │      │  ShowPosition.py
│  │      │  Test_CameraCalib.py
│  │      │
│  │      ├─.idea
│  │      │  │  .gitignore
│  │      │  │  HandEyeCalibPython.iml
│  │      │  │  misc.xml
│  │      │  │  modules.xml
│  │      │  │  workspace.xml
│  │      │  │
│  │      │  └─inspectionProfiles
│  │      │          profiles_settings.xml
│  │      │
│  │      ├─CalibBoard
│  │      │  │  CaptureCalibPattern.py
│  │      │  │  SearchGrids.py
│  │      │  │
│  │      │  └─__pycache__
│  │      │          CaptureCalibPattern.cpython-39.pyc
│  │      │          SearchGrids.cpython-39.pyc
│  │      │
│  │      └─__pycache__
│  │              AbsHandEyeCalib.cpython-39.pyc
│  │              CalibEnum.cpython-39.pyc
│  │              EyeInHandCalib.cpython-39.pyc
│  │              EyeToHandCalib.cpython-39.pyc
│  │
│  └─UserController
│      │  BaseFormLightCamera.cs
│      │  BaseFormLightCamera.designer.cs
│      │  BaseFormLightCamera.resx
│      │  HandEyeImgProcess.cs
│      │  HandEyeImgProcess.designer.cs
│      │  HandEyeImgProcess.resx
│      │  TablePositionUI.cs
│      │  TablePositionUI.designer.cs
│      │  TablePositionUI.resx
│      │  UserControllerDelegate.cs
│      │
│      └─HandEye
│          │  AbsCalibUI.cs
│          │  AbsCalibUI.Designer.cs
│          │  AbsCalibUI.resx
│          │  EyeHandUI.cs
│          │  EyeHandUI.Designer.cs
│          │  EyeHandUI.resx
│          │  FormAddFiducailFeature.cs
│          │  FormAddFiducailFeature.designer.cs
│          │  FormAddFiducailFeature.resx
│          │  FormHandEyeCalibration.cs
│          │  FormHandEyeCalibration.designer.cs
│          │  FormHandEyeCalibration.resx
│          │  FormNewFiducialValue.cs
│          │  FormNewFiducialValue.designer.cs
│          │  FormNewFiducialValue.resx
│          │
│          ├─AutoCalibUI
│          │      AutoEyeHandCalib.cs
│          │      AutoEyeHandCalib.designer.cs
│          │      AutoEyeHandCalib.resx
│          │
│          ├─EyeInHand
│          │  │  EyeInHandUI.cs
│          │  │  EyeInHandUI.designer.cs
│          │  │  EyeInHandUI.resx
│          │  │  FormAddToolOffset.cs
│          │  │  FormAddToolOffset.designer.cs
│          │  │  FormAddToolOffset.resx
│          │  │  FormEyeInHandToolOffsetManager.cs
│          │  │  FormEyeInHandToolOffsetManager.designer.cs
│          │  │  FormEyeInHandToolOffsetManager.resx
│          │  │  FormSetToolOnHand.cs
│          │  │  FormSetToolOnHand.Designer.cs
│          │  │  FormSetToolOnHand.resx
│          │  │
│          │  └─CoordinateAlign
│          │          AddMotionTablePointsUI.cs
│          │          AddMotionTablePointsUI.Designer.cs
│          │          AddMotionTablePointsUI.resx
│          │          FormAddCoodinate.cs
│          │          FormAddCoodinate.designer.cs
│          │          FormAddCoodinate.resx
│          │          FormEyeInHandCoordAlign.cs
│          │          FormEyeInHandCoordAlign.designer.cs
│          │          FormEyeInHandCoordAlign.resx
│          │          FormPhotoAndWorkPointsSetting.cs
│          │          FormPhotoAndWorkPointsSetting.Designer.cs
│          │          FormPhotoAndWorkPointsSetting.resx
│          │
│          └─EyeToTarget
│                  EyeToTargetUI.cs
│                  EyeToTargetUI.Designer.cs
│                  EyeToTargetUI.resx
│                  FormEoatToolManager.cs
│                  FormEoatToolManager.Designer.cs
│                  FormEoatToolManager.resx
│                  FormEyeToTargetCalibration.cs
│                  FormEyeToTargetCalibration.Designer.cs
│                  FormEyeToTargetCalibration.resx
│                  FormSetEOAT.cs
│                  FormSetEOAT.Designer.cs
│                  FormSetEOAT.resx
│
├─MtdElectricCylinder
│  │  AutoInitialElecCylinder.cs
│  │  ElecCylinderFactory.cs
│  │  ElecCylinderTool.cs
│  │  MtdElectricCylinder.csproj
│  │  MtdElectricCylinder.csproj.vspscc
│  │
│  ├─Controller
│  │      ElecCylinderController.cs
│  │
│  ├─Modbus
│  │      AbsCylinderModbus.cs
│  │      ElecCylinderModbus.cs
│  │      IElecCylinderModbus.cs
│  │      VirtualModbus.cs
│  │
│  ├─Properties
│  │      AssemblyInfo.cs
│  │
│  └─UserInterface
│          ElecCylinderUI.cs
│          ElecCylinderUI.Designer.cs
│          ElecCylinderUI.resx
│          FormPoints.cs
│          FormPoints.Designer.cs
│          FormPoints.resx
│          FormSetting.cs
│          FormSetting.Designer.cs
│          FormSetting.resx
│
├─MtdElectricGripper
│  │  AutoInitialGripper.cs
│  │  GripperFactory.cs
│  │  GripperTool.cs
│  │  MtdElectricGripper.csproj
│  │  MtdElectricGripper.csproj.vspscc
│  │
│  ├─Controller
│  │      DigitalTwinGripperPosTcp.cs
│  │      GripperController.cs
│  │
│  ├─Modbus
│  │      AbsGripperModbus.cs
│  │      GripperModbus.cs
│  │      IGripperModbus.cs
│  │      VirtualModbus.cs
│  │
│  ├─Properties
│  │      AssemblyInfo.cs
│  │
│  ├─Resources
│  │  └─Language
│  │          FormGripperPoint.en-US.resx
│  │          FormGripperPoint.zh-TW.resx
│  │          FormSetting.en-US.resx
│  │          FormSetting.zh-TW.resx
│  │          GripperUI.en-US.resx
│  │          GripperUI.zh-TW.resx
│  │
│  └─UserInterface
│          FormGripperPoint.cs
│          FormGripperPoint.Designer.cs
│          FormGripperPoint.resx
│          FormPoints.cs
│          FormPoints.Designer.cs
│          FormPoints.resx
│          FormSetting.cs
│          FormSetting.Designer.cs
│          FormSetting.resx
│          GripperUI.cs
│          GripperUI.Designer.cs
│          GripperUI.resx
│
├─MtdLibrary.Data
│  │  AppConfiguration.cs
│  │  MtdLibrary.Data.csproj
│  │  MtdLibrary.Data.csproj.vspscc
│  │  packages.config
│  │
│  ├─Attributes
│  │      IniSettingAttribute.cs
│  │      MtdXmlAttribute.cs
│  │
│  ├─BasicAndSystem
│  │      BasicDataStructures.cs
│  │      BasicDelegate.cs
│  │      BasicEnum.cs
│  │      ErrorEnum.cs
│  │      ModbusRtuReturnData.cs
│  │      SystemEnum.cs
│  │
│  ├─Error
│  │      ErrInfo.cs
│  │
│  ├─Hradware
│  │  │  GripperData.cs
│  │  │  HardwareEnum.cs
│  │  │  HwReturnData.cs
│  │  │  IniSettingAttribute.cs
│  │  │  IOData.cs
│  │  │  PointXmlData.cs
│  │  │  SerialPortSetting.cs
│  │  │
│  │  ├─ElectricCylinder
│  │  │      ElecCylinderData.cs
│  │  │      ElecCylinderDelegate.cs
│  │  │      ElecCylinderPoint.cs
│  │  │      ElecCylinderSetting.cs
│  │  │
│  │  ├─Gripper
│  │  │      GripperData.cs
│  │  │      GripperDelegate.cs
│  │  │      GripperPoint.cs
│  │  │      GripperReturnData.cs
│  │  │      GripperSetting.cs
│  │  │
│  │  ├─MotionTable
│  │  │      MotionPoint.cs
│  │  │      MotionTableDelegate.cs
│  │  │      MotionTableException.cs
│  │  │      PathStatusData.cs
│  │  │
│  │  └─Motor
│  │          MotionCardSetting.cs
│  │          MotorDelegate.cs
│  │          MotorEnum.cs
│  │          MotorException.cs
│  │          MotorGroupSetting.cs
│  │          MotorIo.cs
│  │          MotorPoint.cs
│  │          MotorSetting.cs
│  │
│  ├─MqttData
│  │  │  MqttEnum.cs
│  │  │
│  │  └─CyberClone
│  │          CyberCloneActionStatusFormat.cs
│  │          CyberCloneAnalogFormat.cs
│  │          CyberCloneConfigFormat.cs
│  │          CyberCloneCoordinationFormat.cs
│  │          CyberCloneDeviceStatusFormat.cs
│  │          CyberCloneDigitalFormat.cs
│  │          CyberCloneEnum.cs
│  │          CyberCloneFiniteStateFormat.cs
│  │          CyberCloneSetting.cs
│  │          CyberCloneTestStatusFormat.cs
│  │          CyberCloneVersionWarningFormat.cs
│  │
│  ├─obj
│  │  └─Debug
│  │          MtdLibrary.Data.csproj.FileListAbsolute.txt
│  │
│  └─Properties
│          AssemblyInfo.cs
│
├─MtdLibrary.DisplayControl.Base
│  │  BaseCtlControl.cs
│  │  Language.cs
│  │  MtdConform.cs
│  │  MtdConform.Designer.cs
│  │  MtdConform.resx
│  │  MtdLibrary.DisplayControl.Base.csproj
│  │  MtdLibrary.DisplayControl.Base.csproj.vspscc
│  │  MtdResourceManager.cs
│  │  MtdUserControlBase.cs
│  │  MtdUserControlBase.Designer.cs
│  │  MtdUserControlBase.resx
│  │  MtdViewFormBase.cs
│  │  MtdViewFormBase.Designer.cs
│  │  MtdViewFormBase.resx
│  │  UserInterfaceTool.cs
│  │
│  ├─BaseControls
│  │      CueProvider.cs
│  │      IBaseControl.cs
│  │      MtdGridviewColumnData.cs
│  │      MtdViewButton.cs
│  │      MtdViewButton.Designer.cs
│  │      MtdViewButton.resx
│  │      MtdViewCheckBox.cs
│  │      MtdViewCheckBox.Designer.cs
│  │      MtdViewCheckedListBox.cs
│  │      MtdViewCheckedListBox.Designer.cs
│  │      MtdViewComboBox.cs
│  │      MtdViewComboBox.Designer.cs
│  │      MtdViewComboBox.resx
│  │      MtdViewDataGridview.cs
│  │      MtdViewDataGridview.Designer.cs
│  │      MtdViewDataGridview.resx
│  │      MtdViewFlowLayoutPanel.cs
│  │      MtdViewFlowLayoutPanel.Designer.cs
│  │      MtdViewFlowLayoutPanel.resx
│  │      MtdViewGroupBox.cs
│  │      MtdViewGroupBox.Designer.cs
│  │      MtdViewGroupBox.resx
│  │      MtdViewLabel.cs
│  │      MtdViewLabel.Designer.cs
│  │      MtdViewLabel.resx
│  │      MtdViewLayoutEmptyItem.cs
│  │      MtdViewLayoutEmptyItem.Designer.cs
│  │      MtdViewLayoutEmptyItem.resx
│  │      MtdViewListbox.cs
│  │      MtdViewListbox.Designer.cs
│  │      MtdViewMenuStrip.cs
│  │      MtdViewMenuStrip.Designer.cs
│  │      MtdViewNumericUpDown.cs
│  │      MtdViewNumericUpDown.Designer.cs
│  │      MtdViewNumericUpDown.resx
│  │      MtdViewOpacityPanel.cs
│  │      MtdViewOpacityPanel.Designer.cs
│  │      MtdViewPanel.cs
│  │      MtdViewPanel.Designer.cs
│  │      MtdViewPanel.resx
│  │      MtdViewPictureBox.cs
│  │      MtdViewPictureBox.Designer.cs
│  │      MtdViewRadioButton.cs
│  │      MtdViewRadioButton.Designer.cs
│  │      MtdViewRichTextBox.cs
│  │      MtdViewRichTextBox.Designer.cs
│  │      MtdViewTabControl.cs
│  │      MtdViewTabControl.Designer.cs
│  │      MtdViewTabControl.resx
│  │      MtdViewTextBox.cs
│  │      MtdViewTextBox.Designer.cs
│  │      MtdViewTextBox.resx
│  │      MtdViewToolStrip.cs
│  │      MtdViewToolStrip.Designer.cs
│  │      MtdViewToolStripItem.cs
│  │      MtdViewToolStripItem.Designer.cs
│  │
│  ├─obj
│  │  └─Debug
│  │          MtdLibrary.DisplayControl.Base.csproj.FileListAbsolute.txt
│  │
│  └─Properties
│          AssemblyInfo.cs
│
├─MtdLibrary.MqttComm
│  │  CyberCloneClientController.cs
│  │  MqttClientPool.cs
│  │  MtdLibrary.MqttComm.csproj
│  │  MtdLibrary.MqttComm.csproj.vspscc
│  │  packages.config
│  │  XmlAndSettingCreater.cs
│  │  XmlValidator.cs
│  │
│  ├─CyberCloneUpload
│  │      AbsCyberCloneUpload.cs
│  │      CyberCloneUploadActionStatus.cs
│  │      CyberCloneUploadAnalog.cs
│  │      CyberCloneUploadConfig.cs
│  │      CyberCloneUploadCoordination.cs
│  │      CyberCloneUploadDeviceStatus.cs
│  │      CyberCloneUploadDigital.cs
│  │      CyberCloneUploadFiniteState.cs
│  │      CyberCloneUploadTestStatus.cs
│  │
│  ├─obj
│  │  └─Debug
│  │          MtdLibrary.MqttComm.csproj.FileListAbsolute.txt
│  │
│  └─Properties
│          AssemblyInfo.cs
│
├─MtdLibrary.Tool
│  │  ExceptionLog.cs
│  │  IpProcessTool.cs
│  │  MtdLibrary.Tool.csproj
│  │  MtdLibrary.Tool.csproj.vspscc
│  │  MtdXmlObject.cs
│  │  packages.config
│  │
│  ├─Extensions
│  │      DataExtensions.cs
│  │      JsonExtension.cs
│  │      MtdModBus.cs
│  │      MtdMqttClient.cs
│  │      MtdRs232Extension.cs
│  │      MtdTaskExtensions.cs
│  │      SymbolExtensions.cs
│  │      XmlExtensions.cs
│  │
│  ├─Ini
│  │      IniCommon.cs
│  │      IniProcess.cs
│  │
│  ├─obj
│  │  └─Debug
│  │          MtdLibrary.Tool.csproj.FileListAbsolute.txt
│  │
│  ├─Properties
│  │      AssemblyInfo.cs
│  │
│  └─TCPSocket
│          AsyncTCPSocket.cs
│          ITCPSocket.cs
│          SyncTCPSocket.cs
│          TCPSocketServer.cs
│          TCPSocketSetting.cs
│          TcpStateObject.cs
│
├─MtdMotionTableControl
│  │  AutoInitialMotionTable.cs
│  │  MotionTableFactory.cs
│  │  MtdMotionTableControl.csproj
│  │  MtdMotionTableControl.csproj.vspscc
│  │
│  ├─Controller
│  │      AbsMotionTableController.cs
│  │      MotorTableController.cs
│  │
│  ├─Properties
│  │      AssemblyInfo.cs
│  │
│  └─UserInterface
│      │  FormEnterPointName.cs
│      │  FormEnterPointName.Designer.cs
│      │  FormEnterPointName.resx
│      │  MotionTableUI.cs
│      │  MotionTableUI.Designer.cs
│      │  MotionTableUI.resx
│      │
│      └─Motor
│              FormMotorSeq.cs
│              FormMotorSeq.Designer.cs
│              FormMotorSeq.resx
│              MotionTableUI_Motor.cs
│              MotionTableUI_Motor.Designer.cs
│              MotionTableUI_Motor.resx
│
├─MtdMotorControl
│  │  AutoInitialMotor.cs
│  │  MotorFactory.cs
│  │  MtdMotorControl.csproj
│  │  MtdMotorControl.csproj.vspscc
│  │
│  ├─Controller
│  │      DigitalTwinMorotPosTcp.cs
│  │      MotorController.cs
│  │      SyncMotorSetting.cs
│  │
│  ├─MotionCard
│  │      AbsMotionCard.cs
│  │      AdvanTechCard.cs
│  │      ICommMotionCard.cs
│  │      IGroupMotionCard.cs
│  │      VCMotionCard.cs
│  │      VirtualCard.cs
│  │
│  ├─Properties
│  │      AssemblyInfo.cs
│  │
│  ├─Resources
│  │  └─Language
│  │          FormGrpMotorSpdSetting.en-US.resx
│  │          FormGrpMotorSpdSetting.zh-TW.resx
│  │          FormMotorGroup.en-US.resx
│  │          FormMotorGroup.zh-TW.resx
│  │          FormMotorPoint.en-US.resx
│  │          FormMotorPoint.zh-TW.resx
│  │          FormMotorSetting.en-US.resx
│  │          FormMotorSetting.zh-TW.resx
│  │          MotorUI.en-US.resx
│  │          MotorUI.zh-TW.resx
│  │          MotorUI_Group.en-US.resx
│  │          MotorUI_Group.zh-TW.resx
│  │
│  └─UserInterface
│      │  FormGrpMotorSpdSetting.cs
│      │  FormGrpMotorSpdSetting.Designer.cs
│      │  FormGrpMotorSpdSetting.resx
│      │  FormMotorGroup.cs
│      │  FormMotorGroup.Designer.cs
│      │  FormMotorGroup.resx
│      │  FormMotorPoint.cs
│      │  FormMotorPoint.Designer.cs
│      │  FormMotorPoint.resx
│      │  FormMotorSetting.cs
│      │  FormMotorSetting.Designer.cs
│      │  FormMotorSetting.resx
│      │  Language.cs
│      │  MotorUI.cs
│      │  MotorUI.Designer.cs
│      │  MotorUI.resx
│      │  MotorUI_Group.cs
│      │  MotorUI_Group.Designer.cs
│      │  MotorUI_Group.resx
│      │
│      └─VirtualUI
│              VirtualMotorUI.cs
│              VirtualMotorUI.Designer.cs
│              VirtualMotorUI.resx
│
└─RobotMath
    │  BasicAlgorithm.cs
    │  DistanceReference.cs
    │  ImagePos.cs
    │  packages.config
    │  RobotMath.csproj
    │  RobotMath.csproj.vspscc
    │  RobotMotionMath.cs
    │  RobotPositionBase.cs
    │  Vector2.cs
    │  Vector3.cs
    │
    └─Properties
            AssemblyInfo.cs
```

由於我從來沒有C#的第三方library，我想?