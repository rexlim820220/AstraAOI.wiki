因為操控Basler Pylon的部分已經有其他人寫好了，所以我們應該是不需要「重複發明輪子」。
所有的常用函式庫都會被放在一個叫做`SharedLibrires`的目錄資料夾內。

```
├─AdvMotProject
│  │  AdvMotProject.csproj
│  │  AdvMotProject.csproj.vspscc
│  │  ErrorMsg.cs
│  └─Properties
│       AssemblyInfo.cs
│
├─mtd-share-lib-iocontrol
│  │  app.config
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

│  │  ├─VirtualIO
│  │  │      AdvMotAPI.dll
│  │  │      AdvMotProject.dll
│  │  │      AdvMotProject.pdb
│  │  │      AMS.Profile.dll
│  │  │      Automation.BDaq.dll
│  │  │      IoControl.dll
│  │  │      IoControl.dll.config
│  │  │      IoControl.pdb
│  │  │      MtdLibrary.dll
│  │  │      MtdLibrary.dll.config
│  │  │      MtdLibrary.pdb
│  ├─IOCard
│  │      IOCard.cs
│  │      IOCard_EtherCAT.cs
│  │      RealIOCard.cs
│  │      VirtualIOCard.cs
│  ├─Properties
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
│  └─SingleMotor
│          SingleAxisMotor.cs
│          SingleAxisMotor.designer.cs
│          SingleAxisMotor.resx
│          SingleAxisMotorTeachPoint.cs
│          SingleAxisMotorTeachPoint.designer.cs
│          SingleAxisMotorTeachPoint.resx
│
├─mtd-share-lib-mtdalignment
│  │  App.config
│  │  MtdAlignment-README.docx
│  │  MtdAlignment.csproj
│  │  MtdAlignment.csproj.vspscc
│  │  packages.config
│  │  pingme.txt
│  │
│  ├─Alignment
│  │  │  AlignmentCalculation.cs
│  │  │  CameraToRobotPosition.cs
│  │  │  GoldenPosition.cs
│  │  │  GoldenPositionUI.cs
│  │  │  GoldenPositionUI.Designer.cs
│  │  │  GoldenPositionUI.resx
│  │  │  TableMotionMath.cs
│  │  │
│  │  ├─AlignmentModel
│  │  │      CameraOnRobotLookDownAlignment.cs
│  │  │      ECalCompensationResult.cs
│  │  │      FixCameraLookDownAlignment.cs
│  │  │      FixCameraLookUpAlignment.cs
│  │  │      FixCameraLookUpWithCameraOnRobotLookDown.cs
│  │  │      FixCameraLookUpWithFixCameraLookDown.cs
│  │  │
│  │  ├─AutoInitial
│  │  │      AutoInitialAlignment.cs
│  │  │
│  │  └─Calibration
│  │          CalibrationLocateDots.cs
│  │          CameraOnRobotLookDnCalibUI.cs
│  │          CameraOnRobotLookDnCalibUI.Designer.cs
│  │          CameraOnRobotLookDnCalibUI.resx
│  │          FixedCcdLookDnCalibrationTest.cs
│  │          FixedCcdLookDnCalibrationTest.Designer.cs
│  │          FixedCcdLookDnCalibrationTest.resx
│  │          FixedCcdLookDnCalibUI.cs
│  │          FixedCcdLookDnCalibUI.Designer.cs
│  │          FixedCcdLookDnCalibUI.resx
│  │          FixedCcdLookUpCalibUI.cs
│  │          FixedCcdLookUpCalibUI.Designer.cs
│  │          FixedCcdLookUpCalibUI.resx
│  │          FixedCCD_LookDnRobot.cs
│  │          FixedCCD_LookDnRobot.designer.cs
│  │          FixedCCD_LookDnRobot.resx
│  │          FixedCCD_LookUpRobot.cs
│  │          FixedCCD_LookUpRobot.designer.cs
│  │          FixedCCD_LookUpRobot.resx
│  │          InputToolOffsetForm.cs
│  │          InputToolOffsetForm.Designer.cs
│  │          InputToolOffsetForm.resx
│  │          InverseLShapeVectorGroup.cs
│  │          RobotDotsLocation.cs
│  │          TestCameraOnRobotLookDnCalibUI.cs
│  │          TestCameraOnRobotLookDnCalibUI.Designer.cs
│  │          TestCameraOnRobotLookDnCalibUI.resx
│  │          TestFixedCcdLookDnCalibUI.cs
│  │          TestFixedCcdLookDnCalibUI.Designer.cs
│  │          TestFixedCcdLookDnCalibUI.resx
│  │          TestFixedCcdLookUpCalibUI.cs
│  │          TestFixedCcdLookUpCalibUI.Designer.cs
│  │          TestFixedCcdLookUpCalibUI.resx
│  │          ToolOffsetUI.cs
│  │          ToolOffsetUI.Designer.cs
│  │          ToolOffsetUI.resx
│  │          VisionConfig.cs
│  │
│
├─mtd-share-lib-mtdcomponent
│  │  ColorLight.cs
│  │  Conveyor.cs
│  │  FailRegion.cs
│  │  FitbitLog.cs
│  │  IO_Component.cs
│  │  MtdComponent.csproj
│  │  MtdComponent.csproj.user
│  │  MtdComponent.csproj.vspscc
│  │  pingme.txt
│  │  RobotIO.cs
│  │  RS232.cs
│  │  SafetySensor.cs
│  │  StyleCop.Cache
│  │
│  ├─BarcodeReader
│  │  │  BarcodeReader.cs
│  │  │  KeyenceSR2000Control.cs
│  │  │  KeyenceSR2000Control.designer.cs
│  │  │  KeyenceSR2000Control.resx
│  │  │  KeyenceSR2000_Ethernet.cs
│  │  │  KeyenceSR700.cs
│  │  │  KeyenceSR700Control.cs
│  │  │  KeyenceSR700Control.designer.cs
│  │  │  KeyenceSR700Control.resx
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
├─mtd-share-lib-mtdcv
│  │  App.config
│  │  Component.cs
│  │  MsgAnalysis.cs
│  │  MtdCV-README.docx
│  │  MtdCV.csproj
│  │  MtdCV.csproj.vspscc
│  │
│  ├─.vs
│  │  └─MtdSharedLibraries
│  │      └─v15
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
│  │  │  Utilities.cs
│  │  │  ZBarFunction.cs
│  │  │
│  │  ├─1D_Barcode
│  │  │      1D_BarcodeInspectForm.cs
│  │  │      1D_BarcodeInspectForm.Designer.cs
│  │  │      1D_BarcodeInspectForm.resx
│  │  │      1D_BarcodeInspectUI.cs
│  │  │      1D_BarcodeInspectUI.Designer.cs
│  │  │      1D_BarcodeInspectUI.resx
│  │  │      1D_BarcodeReaderForm.cs
│  │  │      1D_BarcodeReaderForm.Designer.cs
│  │  │      1D_BarcodeReaderForm.resx
│  │  │      1D_BarcodeReaderUI.cs
│  │  │      1D_BarcodeReaderUI.Designer.cs
│  │  │      1D_BarcodeReaderUI.resx
│  │  │      Inspect1D_BarcodeParameterUI.cs
│  │  │      Inspect1D_BarcodeParameterUI.Designer.cs
│  │  │      Inspect1D_BarcodeParameterUI.resx
│  │  │      Inspect_1DBarcode.cs
│  │  │      Read1D_Barcode.cs
│  │  │      Read1D_BarcodeParameterUI.cs
│  │  │      Read1D_BarcodeParameterUI.designer.cs
│  │  │      Read1D_BarcodeParameterUI.resx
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
│  │  ├─LinesCombination
│  │  │      DistanceOfTwoParallelLines.cs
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
│  │          VarCalculator.cs
│  │          VarCalculatorFor2.cs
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
    └─Properties
            AssemblyInfo.cs

```
以下是我透過`findstr`指令找出**可能**和Basler Pylon相機有關的函式庫:
```
PS D:\TY_AXM25_DOE\SharedLibraries> findstr /s /i /n "Pylon" *.cs *.config
mtd-share-lib-mtdalignment\App.config:17:        <assemblyIdentity name="PylonC.NET" publicKeyToken="a77e8471c5919d5a" culture="neutral"/>
mtd-share-lib-mtdalignment\bin\Debug\MtdAlignment.dll.config:17:        <assemblyIdentity name="PylonC.NET" publicKeyToken="a77e8471c5919d5a" culture="neutral"/>
mtd-share-lib-mtdalignment\bin\VirtualIO\MtdAlignment.dll.config:17:        <assemblyIdentity name="PylonC.NET" publicKeyToken="a77e8471c5919d5a" culture="neutral"/>
mtd-share-lib-mtdcv\AutoInitial\AutoInitialCCD.cs:83:                    //Parameters for Pylon transport
mtd-share-lib-mtdcv\AutoInitial\AutoInitialCCD.cs:93:                        case "Pylon":
mtd-share-lib-mtdcv\AutoInitial\AutoInitialCCD.cs:94:                        case "Pylon_V61":
mtd-share-lib-mtdcv\AutoInitial\AutoInitialCCD.cs:95:                            MtdCV.PylonCamera_V61 _pylon_v61 = new MtdCV.PylonCamera_V61(niViewers[_name], camera_equipName, _packageSize);
mtd-share-lib-mtdcv\AutoInitial\AutoInitialCCD.cs:96:                            _pylon_v61.ExposureTimeSet(35000);
mtd-share-lib-mtdcv\AutoInitial\AutoInitialCCD.cs:97:                            cameras.Add(_name, _pylon_v61);
mtd-share-lib-mtdcv\AutoInitial\AutoInitialCCD.cs:99:                        case "Pylon_V62":
mtd-share-lib-mtdcv\AutoInitial\AutoInitialCCD.cs:100:                            MtdCV.PylonCamera_V62 _pylon_v62 = new MtdCV.PylonCamera_V62(niViewers[_name], camera_equipName, _packageSize);
mtd-share-lib-mtdcv\AutoInitial\AutoInitialCCD.cs:101:                            _pylon_v62.ExposureTimeSet(45000);
mtd-share-lib-mtdcv\AutoInitial\AutoInitialCCD.cs:102:                            cameras.Add(_name, _pylon_v62);
mtd-share-lib-mtdcv\CCD_Light\CCD\PylonCamera_V61.cs:8:using PylonC.NET;
mtd-share-lib-mtdcv\CCD_Light\CCD\PylonCamera_V61.cs:9:using PylonC.NETSupportLibrary;
mtd-share-lib-mtdcv\CCD_Light\CCD\PylonCamera_V61.cs:14:    public class PylonCamera_V61:CameraBase
mtd-share-lib-mtdcv\CCD_Light\CCD\PylonCamera_V61.cs:17:        static bool pylonInit = false;
mtd-share-lib-mtdcv\CCD_Light\CCD\PylonCamera_V61.cs:25:        #region Pylon Componemnt
mtd-share-lib-mtdcv\CCD_Light\CCD\PylonCamera_V61.cs:42:        public PylonCamera_V61(NIViewer niViewer, string ccdName, int packetSize = 6000)
mtd-share-lib-mtdcv\CCD_Light\CCD\PylonCamera_V61.cs:48:            if (!pylonInit)
mtd-share-lib-mtdcv\CCD_Light\CCD\PylonCamera_V61.cs:50:                Environment.SetEnvironmentVariable("PYLON_GIGE_HEARTBEAT","1000"/*ms*/);
mtd-share-lib-mtdcv\CCD_Light\CCD\PylonCamera_V61.cs:51:                PylonC.NET.Pylon.Initialize();
mtd-share-lib-mtdcv\CCD_Light\CCD\PylonCamera_V61.cs:52:                pylonInit = true;
mtd-share-lib-mtdcv\CCD_Light\CCD\PylonCamera_V61.cs:149:                    Description = "PylonCamera_Exception",
mtd-share-lib-mtdcv\CCD_Light\CCD\PylonCamera_V62.cs:10:using Basler.Pylon;
mtd-share-lib-mtdcv\CCD_Light\CCD\PylonCamera_V62.cs:17:    public class PylonCamera_V62:CameraBase
mtd-share-lib-mtdcv\CCD_Light\CCD\PylonCamera_V62.cs:21:        static bool pylonInit = false;
mtd-share-lib-mtdcv\CCD_Light\CCD\PylonCamera_V62.cs:29:        #region Pylon Componemnt
mtd-share-lib-mtdcv\CCD_Light\CCD\PylonCamera_V62.cs:36:        public PylonCamera_V62(NIViewer niViewer, string ccdName, int packetSize = 6000)
mtd-share-lib-mtdcv\CCD_Light\CCD\PylonCamera_V62.cs:44:            if (!pylonInit)
mtd-share-lib-mtdcv\CCD_Light\CCD\PylonCamera_V62.cs:46:                Environment.SetEnvironmentVariable("PYLON_GIGE_HEARTBEAT","1000"/*ms*/);
mtd-share-lib-mtdcv\CCD_Light\CCD\PylonCamera_V62.cs:47:                pylonInit = true;
mtd-share-lib-mtdcv\CCD_Light\CCD\PylonCamera_V62.cs:215:            log.MotionLog("Camera", Categories.VISION, "PylonCamera", e.ToString(), false);
```
請你跟我搜尋到的內容，回答以下的問題:
1. 那些.cs檔對我們有幫助?我要怎麼呼叫並引用它們到我的專案裡?
2. 這樣的檔案架構是「完美無瑕」的嗎?我如果要引用這些現成的函示庫，是否需要自己重構，或是直接無腦引用他?
