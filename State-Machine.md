以下的專案目錄中的檔案:

```
PS D:\axm\TY_AXM25_DOE> tree /F
列出磁碟區 新增磁碟區 的資料夾 PATH
磁碟區序號為 9C13-CF64
D:.
│  TY_AXM25_DOE.sln
│
├─packages
│  └─MathNet.Numerics.4.1.0
│      │  .signature.p7s
│      │  MathNet.Numerics.4.1.0.nupkg
│      │
│      └─lib
│          ├─net40
│          │      MathNet.Numerics.dll
│          │      MathNet.Numerics.xml
│          │
│          ├─netstandard1.3
│          │      MathNet.Numerics.dll
│          │      MathNet.Numerics.xml
│          │
│          └─netstandard2.0
│                  MathNet.Numerics.dll
│                  MathNet.Numerics.xml
│
├─SharedLibraries
│  ├─AdvMotProject
│  │  │  AdvMotProject.csproj
│  │  │  AdvMotProject.csproj.vspscc
│  │  │  ErrorMsg.cs
│  │  │
│  │  ├─bin
│  │  │  ├─Debug
│  │  │  │      AdvMotAPI.dll
│  │  │  │      AdvMotProject.dll
│  │  │  │      AdvMotProject.pdb
│  │  │  │
│  │  │  └─Release
│  │  │          AdvMotAPI.dll
│  │  │          AdvMotProject.dll
│  │  │          AdvMotProject.pdb
│  │  │
│  │  ├─lib
│  │  │      AdvMotAPI.dll
│  │  │      Automation.BDaq.dll
│  │  │
│  │  ├─obj
│  │  │  ├─Debug
│  │  │  │  │  .NETFramework,Version=v4.5.2.AssemblyAttributes.cs
│  │  │  │  │  .NETFramework,Version=v4.7.2.AssemblyAttributes.cs
│  │  │  │  │  AdvMotProject.csproj.CopyComplete
│  │  │  │  │  AdvMotProject.csproj.FileListAbsolute.txt
│  │  │  │  │  AdvMotProject.dll
│  │  │  │  │  AdvMotProject.pdb
│  │  │  │  │
│  │  │  │  └─TempPE
│  │  │  └─Release
│  │  │          AdvMotProject.csproj.FileListAbsolute.txt
│  │  │          AdvMotProject.dll
│  │  │          AdvMotProject.pdb
│  │  │
│  │  └─Properties
│  │          AssemblyInfo.cs
│  │
│  ├─mtd-share-lib-iocontrol
│  │  │  app.config
│  │  │  InputLabel.cs
│  │  │  InputLabel.Designer.cs
│  │  │  InputLabel.resx
│  │  │  IOCardCollection.cs
│  │  │  IOControl.cs
│  │  │  IoControl.csproj
│  │  │  IoControl.csproj.vspscc
│  │  │  IOTable.cs
│  │  │  OutputButton.cs
│  │  │  OutputButton.Designer.cs
│  │  │  OutputButton.resx
│  │  │  OutputCheckBox.cs
│  │  │  OutputCheckBox.Designer.cs
│  │  │  OutputCheckBox.resx
│  │  │
│  │  ├─.vs
│  │  │  └─IoControl
│  │  │      └─v14
│  │  │              .suo
│  │  │
│  │  ├─bin
│  │  │  ├─Debug
│  │  │  │      AdvMotAPI.dll
│  │  │  │      AdvMotProject.dll
│  │  │  │      AdvMotProject.pdb
│  │  │  │      AMS.Profile.dll
│  │  │  │      Automation.BDaq.dll
│  │  │  │      IoControl.dll
│  │  │  │      IoControl.dll.config
│  │  │  │      IoControl.pdb
│  │  │  │      MtdLibrary.dll
│  │  │  │      MtdLibrary.dll.config
│  │  │  │      MtdLibrary.pdb
│  │  │  │
│  │  │  ├─Release
│  │  │  │      Automation.BDaq.dll
│  │  │  │      IoControl.dll
│  │  │  │      IoControl.dll.config
│  │  │  │      IoControl.pdb
│  │  │  │
│  │  │  ├─VirtualIO
│  │  │  │      AdvMotAPI.dll
│  │  │  │      AdvMotProject.dll
│  │  │  │      AdvMotProject.pdb
│  │  │  │      AMS.Profile.dll
│  │  │  │      Automation.BDaq.dll
│  │  │  │      IoControl.dll
│  │  │  │      IoControl.dll.config
│  │  │  │      IoControl.pdb
│  │  │  │      MtdLibrary.dll
│  │  │  │      MtdLibrary.dll.config
│  │  │  │      MtdLibrary.pdb
│  │  │  │
│  │  │  └─x86
│  │  │      ├─Debug
│  │  │      │      Automation.BDaq.dll
│  │  │      │      IoControl.dll
│  │  │      │      IoControl.dll.config
│  │  │      │      IoControl.pdb
│  │  │      │
│  │  │      └─VirtualIO
│  │  │              AdvMotAPI.dll
│  │  │              AdvMotProject.dll
│  │  │              AdvMotProject.pdb
│  │  │              AMS.Profile.dll
│  │  │              Automation.BDaq.dll
│  │  │              IoControl.dll
│  │  │              IoControl.dll.config
│  │  │              IoControl.pdb
│  │  │              MtdLibrary.dll
│  │  │              MtdLibrary.dll.config
│  │  │              MtdLibrary.pdb
│  │  │
│  │  ├─IOCard
│  │  │      IOCard.cs
│  │  │      IOCard_EtherCAT.cs
│  │  │      RealIOCard.cs
│  │  │      VirtualIOCard.cs
│  │  │
│  │  ├─lib
│  │  │      AdvMotAPI.dll
│  │  │      Automation.BDaq.dll
│  │  │
│  │  ├─obj
│  │  │  ├─Debug
│  │  │  │  │  .NETFramework,Version=v4.5.2.AssemblyAttributes.cs
│  │  │  │  │  .NETFramework,Version=v4.7.2.AssemblyAttributes.cs
│  │  │  │  │  IoControl.csproj.CopyComplete
│  │  │  │  │  IoControl.csproj.FileListAbsolute.txt
│  │  │  │  │  IoControl.dll
│  │  │  │  │  IoControl.InputLabel.resources
│  │  │  │  │  IoControl.OutputButton.resources
│  │  │  │  │  IoControl.OutputCheckBox.resources
│  │  │  │  │  IoControl.pdb
│  │  │  │  │  IoControl.Properties.Resources.resources
│  │  │  │  │  IoControl.VirtualDioForm.resources
│  │  │  │  │
│  │  │  │  └─TempPE
│  │  │  │          Properties.Resources.Designer.cs.dll
│  │  │  │
│  │  │  ├─Release
│  │  │  │  │  IoControl.csproj.FileListAbsolute.txt
│  │  │  │  │  IoControl.dll
│  │  │  │  │  IoControl.InputLabel.resources
│  │  │  │  │  IoControl.OutputButton.resources
│  │  │  │  │  IoControl.OutputCheckBox.resources
│  │  │  │  │  IoControl.pdb
│  │  │  │  │  IoControl.Properties.Resources.resources
│  │  │  │  │  IoControl.VirtualDioForm.resources
│  │  │  │  │
│  │  │  │  └─TempPE
│  │  │  │          Properties.Resources.Designer.cs.dll
│  │  │  │
│  │  │  ├─VirtualIO
│  │  │  │  │  .NETFramework,Version=v4.5.2.AssemblyAttributes.cs
│  │  │  │  │  .NETFramework,Version=v4.7.2.AssemblyAttributes.cs
│  │  │  │  │  IoControl.csproj.CopyComplete
│  │  │  │  │  IoControl.csproj.FileListAbsolute.txt
│  │  │  │  │  IoControl.dll
│  │  │  │  │  IoControl.InputLabel.resources
│  │  │  │  │  IoControl.OutputButton.resources
│  │  │  │  │  IoControl.OutputCheckBox.resources
│  │  │  │  │  IoControl.pdb
│  │  │  │  │  IoControl.Properties.Resources.resources
│  │  │  │  │  IoControl.VirtualDioForm.resources
│  │  │  │  │
│  │  │  │  └─TempPE
│  │  │  │          Properties.Resources.Designer.cs.dll
│  │  │  │
│  │  │  └─x86
│  │  │      ├─Debug
│  │  │      │  │  IoControl.csproj.FileListAbsolute.txt
│  │  │      │  │  IoControl.dll
│  │  │      │  │  IoControl.InputLabel.resources
│  │  │      │  │  IoControl.OutputButton.resources
│  │  │      │  │  IoControl.OutputCheckBox.resources
│  │  │      │  │  IoControl.pdb
│  │  │      │  │  IoControl.Properties.Resources.resources
│  │  │      │  │  IoControl.VirtualDioForm.resources
│  │  │      │  │
│  │  │      │  └─TempPE
│  │  │      │          Properties.Resources.Designer.cs.dll
│  │  │      │
│  │  │      └─VirtualIO
│  │  │          │  IoControl.csproj.FileListAbsolute.txt
│  │  │          │  IoControl.dll
│  │  │          │  IoControl.InputLabel.resources
│  │  │          │  IoControl.OutputButton.resources
│  │  │          │  IoControl.OutputCheckBox.resources
│  │  │          │  IoControl.pdb
│  │  │          │  IoControl.Properties.Resources.resources
│  │  │          │  IoControl.VirtualDioForm.resources
│  │  │          │
│  │  │          └─TempPE
│  │  │                  Properties.Resources.Designer.cs.dll
│  │  │
│  │  ├─Properties
│  │  │      AssemblyInfo.cs
│  │  │      Resources.Designer.cs
│  │  │      Resources.resx
│  │  │      Settings.Designer.cs
│  │  │      Settings.settings
│  │  │
│  │  └─VirtualIO
│  │          VirtualDioForm.cs
│  │          VirtualDioForm.designer.cs
│  │          VirtualDioForm.resx
│  │          VirtualDioModel.cs
│  │          VirtualPresenter.cs
│  │          VirtualViewer.cs
│  │
│  ├─mtd-share-lib-motorcontrol
│  │  │  app.config
│  │  │  Gantry.cs
│  │  │  MotionCard.cs
│  │  │  MotorConfig.cs
│  │  │  MotorControl.cs
│  │  │  MotorControl.csproj
│  │  │  MotorControl.csproj.user
│  │  │  MotorControl.csproj.vspscc
│  │  │  MotorModule.cs
│  │  │  MotorSetting.cs
│  │  │  MotorSetting.designer.cs
│  │  │  MotorSetting.resx
│  │  │  MotorUI.cs
│  │  │  MototControlForm.cs
│  │  │  MototControlForm.Designer.cs
│  │  │  MototControlForm.resx
│  │  │  Program.cs
│  │  │
│  │  ├─bin
│  │  │  ├─Debug
│  │  │  │      AdvMotAPI.dll
│  │  │  │      AMS.Profile.dll
│  │  │  │      MotorControl.dll
│  │  │  │      MotorControl.dll.config
│  │  │  │      MotorControl.pdb
│  │  │  │      MtdLibrary.dll
│  │  │  │      MtdLibrary.dll.config
│  │  │  │      MtdLibrary.pdb
│  │  │  │
│  │  │  ├─Release
│  │  │  │      AdvMotAPI.dll
│  │  │  │      AMS.Profile.dll
│  │  │  │      MotorControl.dll
│  │  │  │      MotorControl.dll.config
│  │  │  │      MotorControl.pdb
│  │  │  │      MtdLibrary.dll
│  │  │  │      MtdLibrary.pdb
│  │  │  │
│  │  │  └─VirtualIO
│  │  │          AdvMotAPI.dll
│  │  │          AMS.Profile.dll
│  │  │          MotorControl.dll
│  │  │          MotorControl.dll.config
│  │  │          MotorControl.pdb
│  │  │          MtdLibrary.dll
│  │  │          MtdLibrary.dll.config
│  │  │          MtdLibrary.pdb
│  │  │
│  │  ├─Library
│  │  │      AdvMotAPI.dll
│  │  │      AMS.Profile.dll
│  │  │
│  │  ├─obj
│  │  │  ├─Debug
│  │  │  │  │  .NETFramework,Version=v4.5.2.AssemblyAttributes.cs
│  │  │  │  │  .NETFramework,Version=v4.7.2.AssemblyAttributes.cs
│  │  │  │  │  MotorControl.csproj.CopyComplete
│  │  │  │  │  MotorControl.csproj.FileListAbsolute.txt
│  │  │  │  │  MotorControl.dll
│  │  │  │  │  MotorControl.MotorSettingUI.resources
│  │  │  │  │  MotorControl.MototControlForm.resources
│  │  │  │  │  MotorControl.pdb
│  │  │  │  │  MotorControl.Properties.Resources.resources
│  │  │  │  │  MotorControl.SingleAxisMotor.resources
│  │  │  │  │  MotorControl.SingleAxisMotorTeachPoint.resources
│  │  │  │  │
│  │  │  │  └─TempPE
│  │  │  │          Properties.Resources.Designer.cs.dll
│  │  │  │
│  │  │  ├─Release
│  │  │  │  │  MotorControl.csproj.FileListAbsolute.txt
│  │  │  │  │  MotorControl.dll
│  │  │  │  │  MotorControl.MotorSettingUI.resources
│  │  │  │  │  MotorControl.MototControlForm.resources
│  │  │  │  │  MotorControl.pdb
│  │  │  │  │  MotorControl.Properties.Resources.resources
│  │  │  │  │  MotorControl.SingleAxisMotor.resources
│  │  │  │  │  MotorControl.SingleAxisMotorTeachPoint.resources
│  │  │  │  │
│  │  │  │  └─TempPE
│  │  │  │          Properties.Resources.Designer.cs.dll
│  │  │  │
│  │  │  ├─VirtualIO
│  │  │  │  │  .NETFramework,Version=v4.5.2.AssemblyAttributes.cs
│  │  │  │  │  MotorControl.csproj.CopyComplete
│  │  │  │  │  MotorControl.csproj.FileListAbsolute.txt
│  │  │  │  │  MotorControl.dll
│  │  │  │  │  MotorControl.MotorSettingUI.resources
│  │  │  │  │  MotorControl.MototControlForm.resources
│  │  │  │  │  MotorControl.pdb
│  │  │  │  │  MotorControl.Properties.Resources.resources
│  │  │  │  │  MotorControl.SingleAxisMotor.resources
│  │  │  │  │  MotorControl.SingleAxisMotorTeachPoint.resources
│  │  │  │  │
│  │  │  │  └─TempPE
│  │  │  │          Properties.Resources.Designer.cs.dll
│  │  │  │
│  │  │  └─x86
│  │  │      └─VirtualIO
│  │  │          │  build.force
│  │  │          │
│  │  │          └─TempPE
│  │  │                  Properties.Resources.Designer.cs.dll
│  │  │
│  │  ├─Properties
│  │  │      AssemblyInfo.cs
│  │  │      Resources.Designer.cs
│  │  │      Resources.resx
│  │  │      Settings.Designer.cs
│  │  │      Settings.settings
│  │  │
│  │  └─SingleMotor
│  │          SingleAxisMotor.cs
│  │          SingleAxisMotor.designer.cs
│  │          SingleAxisMotor.resx
│  │          SingleAxisMotorTeachPoint.cs
│  │          SingleAxisMotorTeachPoint.designer.cs
│  │          SingleAxisMotorTeachPoint.resx
│  │
│  ├─mtd-share-lib-mtdalignment
│  │  │  App.config
│  │  │  MtdAlignment-README.docx
│  │  │  MtdAlignment.csproj
│  │  │  MtdAlignment.csproj.vspscc
│  │  │  packages.config
│  │  │  pingme.txt
│  │  │
│  │  ├─Alignment
│  │  │  │  AlignmentCalculation.cs
│  │  │  │  CameraToRobotPosition.cs
│  │  │  │  GoldenPosition.cs
│  │  │  │  GoldenPositionUI.cs
│  │  │  │  GoldenPositionUI.Designer.cs
│  │  │  │  GoldenPositionUI.resx
│  │  │  │  TableMotionMath.cs
│  │  │  │
│  │  │  ├─AlignmentModel
│  │  │  │      CameraOnRobotLookDownAlignment.cs
│  │  │  │      ECalCompensationResult.cs
│  │  │  │      FixCameraLookDownAlignment.cs
│  │  │  │      FixCameraLookUpAlignment.cs
│  │  │  │      FixCameraLookUpWithCameraOnRobotLookDown.cs
│  │  │  │      FixCameraLookUpWithFixCameraLookDown.cs
│  │  │  │
│  │  │  ├─AutoInitial
│  │  │  │      AutoInitialAlignment.cs
│  │  │  │
│  │  │  └─Calibration
│  │  │          CalibrationLocateDots.cs
│  │  │          CameraOnRobotLookDnCalibUI.cs
│  │  │          CameraOnRobotLookDnCalibUI.Designer.cs
│  │  │          CameraOnRobotLookDnCalibUI.resx
│  │  │          FixedCcdLookDnCalibrationTest.cs
│  │  │          FixedCcdLookDnCalibrationTest.Designer.cs
│  │  │          FixedCcdLookDnCalibrationTest.resx
│  │  │          FixedCcdLookDnCalibUI.cs
│  │  │          FixedCcdLookDnCalibUI.Designer.cs
│  │  │          FixedCcdLookDnCalibUI.resx
│  │  │          FixedCcdLookUpCalibUI.cs
│  │  │          FixedCcdLookUpCalibUI.Designer.cs
│  │  │          FixedCcdLookUpCalibUI.resx
│  │  │          FixedCCD_LookDnRobot.cs
│  │  │          FixedCCD_LookDnRobot.designer.cs
│  │  │          FixedCCD_LookDnRobot.resx
│  │  │          FixedCCD_LookUpRobot.cs
│  │  │          FixedCCD_LookUpRobot.designer.cs
│  │  │          FixedCCD_LookUpRobot.resx
│  │  │          InputToolOffsetForm.cs
│  │  │          InputToolOffsetForm.Designer.cs
│  │  │          InputToolOffsetForm.resx
│  │  │          InverseLShapeVectorGroup.cs
│  │  │          RobotDotsLocation.cs
│  │  │          TestCameraOnRobotLookDnCalibUI.cs
│  │  │          TestCameraOnRobotLookDnCalibUI.Designer.cs
│  │  │          TestCameraOnRobotLookDnCalibUI.resx
│  │  │          TestFixedCcdLookDnCalibUI.cs
│  │  │          TestFixedCcdLookDnCalibUI.Designer.cs
│  │  │          TestFixedCcdLookDnCalibUI.resx
│  │  │          TestFixedCcdLookUpCalibUI.cs
│  │  │          TestFixedCcdLookUpCalibUI.Designer.cs
│  │  │          TestFixedCcdLookUpCalibUI.resx
│  │  │          ToolOffsetUI.cs
│  │  │          ToolOffsetUI.Designer.cs
│  │  │          ToolOffsetUI.resx
│  │  │          VisionConfig.cs
│  │  │
│  │  ├─bin
│  │  │  ├─Debug
│  │  │  │      AMS.Profile.dll
│  │  │  │      Automation.BDaq.dll
│  │  │  │      Basler.Pylon.dll
│  │  │  │      IoControl.dll
│  │  │  │      IoControl.dll.config
│  │  │  │      IoControl.pdb
│  │  │  │      libzbar-cil.dll
│  │  │  │      MathNet.Numerics.dll
│  │  │  │      MtdAlignment.dll
│  │  │  │      MtdAlignment.dll.config
│  │  │  │      MtdAlignment.pdb
│  │  │  │      MtdCV.dll
│  │  │  │      MtdCV.dll.config
│  │  │  │      MtdCV.pdb
│  │  │  │      MtdLibrary.dll
│  │  │  │      MtdLibrary.dll.config
│  │  │  │      MtdLibrary.pdb
│  │  │  │      MvCameraControl.Net.dll
│  │  │  │      NationalInstruments.Common.dll
│  │  │  │      NationalInstruments.Vision.Common.dll
│  │  │  │      NationalInstruments.Vision.dll
│  │  │  │      PylonC.NET.dll
│  │  │  │      PylonC.NETSupportLibrary.dll
│  │  │  │      RobotMath.dll
│  │  │  │      RobotMath.pdb
│  │  │  │      RobotUiLibrary.dll
│  │  │  │      RobotUiLibrary.pdb
│  │  │  │
│  │  │  ├─Release
│  │  │  │      AMS.Profile.dll
│  │  │  │      Automation.BDaq.dll
│  │  │  │      IoControl.dll
│  │  │  │      IoControl.pdb
│  │  │  │      libzbar-cil.dll
│  │  │  │      MtdAlignment.dll
│  │  │  │      MtdAlignment.dll.config
│  │  │  │      MtdAlignment.pdb
│  │  │  │      MtdCV.dll
│  │  │  │      MtdCV.pdb
│  │  │  │      MtdLibrary.dll
│  │  │  │      MtdLibrary.pdb
│  │  │  │      MvCameraControl.Net.dll
│  │  │  │      NationalInstruments.Common.dll
│  │  │  │      NationalInstruments.Vision.Common.dll
│  │  │  │      NationalInstruments.Vision.dll
│  │  │  │      PylonC.NET.dll
│  │  │  │      PylonC.NET.xml
│  │  │  │      PylonC.NETSupportLibrary.dll
│  │  │  │      RobotUiLibrary.dll
│  │  │  │      RobotUiLibrary.pdb
│  │  │  │
│  │  │  └─VirtualIO
│  │  │          AMS.Profile.dll
│  │  │          Basler.Pylon.dll
│  │  │          libzbar-cil.dll
│  │  │          MathNet.Numerics.dll
│  │  │          MtdAlignment.dll
│  │  │          MtdAlignment.dll.config
│  │  │          MtdAlignment.pdb
│  │  │          MtdCV.dll
│  │  │          MtdCV.dll.config
│  │  │          MtdCV.pdb
│  │  │          MtdLibrary.dll
│  │  │          MtdLibrary.dll.config
│  │  │          MtdLibrary.pdb
│  │  │          MvCameraControl.Net.dll
│  │  │          NationalInstruments.Common.dll
│  │  │          NationalInstruments.Vision.Common.dll
│  │  │          NationalInstruments.Vision.dll
│  │  │          PylonC.NET.dll
│  │  │          PylonC.NETSupportLibrary.dll
│  │  │          RobotMath.dll
│  │  │          RobotMath.pdb
│  │  │          RobotUiLibrary.dll
│  │  │          RobotUiLibrary.pdb
│  │  │
│  │  ├─Library
│  │  │      AMS.Profile.dll
│  │  │      NationalInstruments.Common.dll
│  │  │      NationalInstruments.Vision.Acquisition.Imaqdx.dll
│  │  │      NationalInstruments.Vision.Common.dll
│  │  │      NationalInstruments.Vision.dll
│  │  │
│  │  ├─obj
│  │  │  ├─Debug
│  │  │  │  │  .NETFramework,Version=v4.5.2.AssemblyAttributes.cs
│  │  │  │  │  .NETFramework,Version=v4.7.2.AssemblyAttributes.cs
│  │  │  │  │  MtdAlignment.CameraOnRobotLookDnCalibUI.resources
│  │  │  │  │  MtdAlignment.csproj.CopyComplete
│  │  │  │  │  MtdAlignment.csproj.FileListAbsolute.txt
│  │  │  │  │  MtdAlignment.dll
│  │  │  │  │  MtdAlignment.FixCameraLookUpWithFixCameraLookDownTestForm.resources
│  │  │  │  │  MtdAlignment.FixedCcdLookDnCalibrationTest.resources
│  │  │  │  │  MtdAlignment.FixedCcdLookDnCalibUI.resources
│  │  │  │  │  MtdAlignment.FixedCcdLookUpCalibUI.resources
│  │  │  │  │  MtdAlignment.FixedCCD_LookDnRobot.resources
│  │  │  │  │  MtdAlignment.FixedCCD_LookUpRobot.resources
│  │  │  │  │  MtdAlignment.GoldenPositionUI.resources
│  │  │  │  │  MtdAlignment.InputToolOffsetForm.resources
│  │  │  │  │  MtdAlignment.pdb
│  │  │  │  │  MtdAlignment.Properties.Resources.resources
│  │  │  │  │  MtdAlignment.TestCameraOnRobotLookDnCalibUI.resources
│  │  │  │  │  MtdAlignment.TestFixedCcdLookDnCalibUI.resources
│  │  │  │  │  MtdAlignment.TestFixedCcdLookUpCalibUI.resources
│  │  │  │  │  MtdAlignment.ToolOffsetUI.resources
│  │  │  │  │
│  │  │  │  └─TempPE
│  │  │  │          Properties.Resources.Designer.cs.dll
│  │  │  │
│  │  │  ├─Release
│  │  │  │  │  MtdAlignment.CameraOnRobotLookDnCalibUI.resources
│  │  │  │  │  MtdAlignment.csproj.FileListAbsolute.txt
│  │  │  │  │  MtdAlignment.dll
│  │  │  │  │  MtdAlignment.FixCameraLookUpWithFixCameraLookDownTestForm.resources
│  │  │  │  │  MtdAlignment.FixedCcdLookDnCalibrationTest.resources
│  │  │  │  │  MtdAlignment.FixedCcdLookDnCalibUI.resources
│  │  │  │  │  MtdAlignment.FixedCcdLookUpCalibUI.resources
│  │  │  │  │  MtdAlignment.FixedCCD_LookDnRobot.resources
│  │  │  │  │  MtdAlignment.FixedCCD_LookUpRobot.resources
│  │  │  │  │  MtdAlignment.GoldenPositionUI.resources
│  │  │  │  │  MtdAlignment.pdb
│  │  │  │  │  MtdAlignment.Properties.Resources.resources
│  │  │  │  │  MtdAlignment.TestCameraOnRobotLookDnCalibUI.resources
│  │  │  │  │  MtdAlignment.TestFixedCcdLookDnCalibUI.resources
│  │  │  │  │  MtdAlignment.TestFixedCcdLookUpCalibUI.resources
│  │  │  │  │
│  │  │  │  └─TempPE
│  │  │  │          Properties.Resources.Designer.cs.dll
│  │  │  │
│  │  │  ├─VirtualIO
│  │  │  │  │  .NETFramework,Version=v4.7.2.AssemblyAttributes.cs
│  │  │  │  │  MtdAlignment.CameraOnRobotLookDnCalibUI.resources
│  │  │  │  │  MtdAlignment.csproj.CopyComplete
│  │  │  │  │  MtdAlignment.csproj.FileListAbsolute.txt
│  │  │  │  │  MtdAlignment.dll
│  │  │  │  │  MtdAlignment.FixCameraLookUpWithFixCameraLookDownTestForm.resources
│  │  │  │  │  MtdAlignment.FixedCcdLookDnCalibrationTest.resources
│  │  │  │  │  MtdAlignment.FixedCcdLookDnCalibUI.resources
│  │  │  │  │  MtdAlignment.FixedCcdLookUpCalibUI.resources
│  │  │  │  │  MtdAlignment.FixedCCD_LookDnRobot.resources
│  │  │  │  │  MtdAlignment.FixedCCD_LookUpRobot.resources
│  │  │  │  │  MtdAlignment.GoldenPositionUI.resources
│  │  │  │  │  MtdAlignment.InputToolOffsetForm.resources
│  │  │  │  │  MtdAlignment.pdb
│  │  │  │  │  MtdAlignment.Properties.Resources.resources
│  │  │  │  │  MtdAlignment.TestCameraOnRobotLookDnCalibUI.resources
│  │  │  │  │  MtdAlignment.TestFixedCcdLookDnCalibUI.resources
│  │  │  │  │  MtdAlignment.TestFixedCcdLookUpCalibUI.resources
│  │  │  │  │  MtdAlignment.ToolOffsetUI.resources
│  │  │  │  │
│  │  │  │  └─TempPE
│  │  │  │          Properties.Resources.Designer.cs.dll
│  │  │  │
│  │  │  └─x86
│  │  │      └─VirtualIO
│  │  │          │  build.force
│  │  │          │
│  │  │          └─TempPE
│  │  │                  Properties.Resources.Designer.cs.dll
│  │  │
│  │  ├─Properties
│  │  │      AssemblyInfo.cs
│  │  │      Resources.Designer.cs
│  │  │      Resources.resx
│  │  │      Settings.Designer.cs
│  │  │      Settings.settings
│  │  │
│  │  ├─System.Data.DataSetExtensions.pdb
│  │  │  └─B64E4650485F402EB1CFFE7F0A250F9D1
│  │  │          System.Data.DataSetExtensions.pdb
│  │  │
│  │  └─Test
│  │          FixCameraLookUpWithFixCameraLookDownTestForm.cs
│  │          FixCameraLookUpWithFixCameraLookDownTestForm.designer.cs
│  │          FixCameraLookUpWithFixCameraLookDownTestForm.resx
│  │
│  ├─mtd-share-lib-mtdcomponent
│  │  │  ColorLight.cs
│  │  │  Conveyor.cs
│  │  │  FailRegion.cs
│  │  │  FitbitLog.cs
│  │  │  IO_Component.cs
│  │  │  MtdComponent.csproj
│  │  │  MtdComponent.csproj.user
│  │  │  MtdComponent.csproj.vspscc
│  │  │  pingme.txt
│  │  │  RobotIO.cs
│  │  │  RS232.cs
│  │  │  SafetySensor.cs
│  │  │
│  │  ├─BarcodeReader
│  │  │  │  BarcodeReader.cs
│  │  │  │  KeyenceSR2000Control.cs
│  │  │  │  KeyenceSR2000Control.designer.cs
│  │  │  │  KeyenceSR2000Control.resx
│  │  │  │  KeyenceSR2000_Ethernet.cs
│  │  │  │  KeyenceSR700.cs
│  │  │  │  KeyenceSR700Control.cs
│  │  │  │  KeyenceSR700Control.designer.cs
│  │  │  │  KeyenceSR700Control.resx
│  │  │  │
│  │  │  └─Keyence_SR_SDK
│  │  │      │  KeyenceImageForm.cs
│  │  │      │  KeyenceImageForm.designer.cs
│  │  │      │  KeyenceImageForm.resx
│  │  │      │  Keyence_SR_SDK_BarcodeReader.cs
│  │  │      │  Keyence_SR_SDK_Control.cs
│  │  │      │  Keyence_SR_SDK_Control.designer.cs
│  │  │      │  Keyence_SR_SDK_Control.resx
│  │  │      │
│  │  │      └─SDK
│  │  │          ├─AnyCPU
│  │  │          │      Communication.dll
│  │  │          │      Keyence.AutoID.SDK.dll
│  │  │          │      VncClientControlCommon.dll
│  │  │          │
│  │  │          └─x86
│  │  │                  Communication.dll
│  │  │                  Keyence.AutoID.SDK.dll
│  │  │                  VncClientControlCommon.dll
│  │  │                  VncClientControlCommonLib.dll
│  │  │
│  │  ├─bin
│  │  │  ├─Debug
│  │  │  │      AdvMotAPI.dll
│  │  │  │      AdvMotProject.dll
│  │  │  │      AdvMotProject.pdb
│  │  │  │      AMS.Profile.dll
│  │  │  │      Automation.BDaq.dll
│  │  │  │      Communication.dll
│  │  │  │      IoControl.dll
│  │  │  │      IoControl.dll.config
│  │  │  │      IoControl.pdb
│  │  │  │      Keyence.AutoID.SDK.dll
│  │  │  │      MtdComponent.dll
│  │  │  │      MtdComponent.pdb
│  │  │  │      MtdLibrary.dll
│  │  │  │      MtdLibrary.dll.config
│  │  │  │      MtdLibrary.pdb
│  │  │  │      VncClientControlCommon.dll
│  │  │  │      VncClientControlCommonLib.dll
│  │  │  │
│  │  │  ├─Release
│  │  │  │      AdvMotAPI.dll
│  │  │  │      AMS.Profile.dll
│  │  │  │      Automation.BDaq.dll
│  │  │  │      Communication.dll
│  │  │  │      IoControl.dll
│  │  │  │      IoControl.pdb
│  │  │  │      Keyence.AutoID.SDK.dll
│  │  │  │      MtdComponent.dll
│  │  │  │      MtdComponent.pdb
│  │  │  │      MtdLibrary.dll
│  │  │  │      MtdLibrary.pdb
│  │  │  │      VncClientControlCommon.dll
│  │  │  │      VncClientControlCommonLib.dll
│  │  │  │
│  │  │  └─VirtualIO
│  │  │          AdvMotAPI.dll
│  │  │          AdvMotProject.dll
│  │  │          AdvMotProject.pdb
│  │  │          AMS.Profile.dll
│  │  │          Automation.BDaq.dll
│  │  │          Communication.dll
│  │  │          IoControl.dll
│  │  │          IoControl.dll.config
│  │  │          IoControl.pdb
│  │  │          Keyence.AutoID.SDK.dll
│  │  │          MtdComponent.dll
│  │  │          MtdComponent.pdb
│  │  │          MtdLibrary.dll
│  │  │          MtdLibrary.dll.config
│  │  │          MtdLibrary.pdb
│  │  │          VncClientControlCommon.dll
│  │  │          VncClientControlCommonLib.dll
│  │  │
│  │  ├─Cylinder
│  │  │      Cylinder.cs
│  │  │      Cylinder2In1Out.cs
│  │  │      Cylinder2In2Out.cs
│  │  │      Cylinder4In2Out.cs
│  │  │      CylinderControl.cs
│  │  │      CylinderControl.Designer.cs
│  │  │      CylinderControl.resx
│  │  │      CylinderFactory.cs
│  │  │      CylinderGroup.cs
│  │  │
│  │  ├─ForceSensor
│  │  │      Aobateer.cs
│  │  │      ForceSensorControl.cs
│  │  │      ForceSensorControl.designer.cs
│  │  │      ForceSensorControl.resx
│  │  │
│  │  ├─Library
│  │  │      AdvMotAPI.dll
│  │  │      AMS.Profile.dll
│  │  │
│  │  ├─Nozzle
│  │  │      Nozzle.cs
│  │  │      Nozzle1In2Out.cs
│  │  │      Nozzle2In2Out.cs
│  │  │      Nozzle2In4Out.cs
│  │  │      NozzleControl.cs
│  │  │      NozzleControl.Designer.cs
│  │  │      NozzleControl.resx
│  │  │      NozzleFactory.cs
│  │  │      NozzleGroup.cs
│  │  │
│  │  ├─obj
│  │  │  ├─Debug
│  │  │  │  │  .NETFramework,Version=v4.5.2.AssemblyAttributes.cs
│  │  │  │  │  .NETFramework,Version=v4.7.2.AssemblyAttributes.cs
│  │  │  │  │  Keyence_SR_SDK.KeyenceImageForm.resources
│  │  │  │  │  Keyence_SR_SDK.Keyence_SR_SDK_Control.resources
│  │  │  │  │  MtdComponent.csproj.CopyComplete
│  │  │  │  │  MtdComponent.csproj.FileListAbsolute.txt
│  │  │  │  │  MtdComponent.CylinderControl.resources
│  │  │  │  │  MtdComponent.dll
│  │  │  │  │  MtdComponent.ForceSensorControl.resources
│  │  │  │  │  MtdComponent.KeyenceSR2000Control.resources
│  │  │  │  │  MtdComponent.KeyenceSR700Control.resources
│  │  │  │  │  MtdComponent.NozzleControl.resources
│  │  │  │  │  MtdComponent.pdb
│  │  │  │  │  MtdComponent.PressureSensorLabel.resources
│  │  │  │  │  MtdComponent.Properties.Resources.resources
│  │  │  │  │  MtdComponent.RS232Control.resources
│  │  │  │  │
│  │  │  │  └─TempPE
│  │  │  │          Properties.Resources.Designer.cs.dll
│  │  │  │
│  │  │  ├─Release
│  │  │  │  │  Keyence_SR_SDK.KeyenceImageForm.resources
│  │  │  │  │  Keyence_SR_SDK.Keyence_SR_SDK_Control.resources
│  │  │  │  │  MtdComponent.csproj.FileListAbsolute.txt
│  │  │  │  │  MtdComponent.CylinderControl.resources
│  │  │  │  │  MtdComponent.dll
│  │  │  │  │  MtdComponent.ForceSensorControl.resources
│  │  │  │  │  MtdComponent.KeyenceSR2000Control.resources
│  │  │  │  │  MtdComponent.KeyenceSR700Control.resources
│  │  │  │  │  MtdComponent.NozzleControl.resources
│  │  │  │  │  MtdComponent.pdb
│  │  │  │  │  MtdComponent.PressureSensorLabel.resources
│  │  │  │  │  MtdComponent.Properties.Resources.resources
│  │  │  │  │  MtdComponent.RS232Control.resources
│  │  │  │  │
│  │  │  │  └─TempPE
│  │  │  │          Properties.Resources.Designer.cs.dll
│  │  │  │
│  │  │  ├─VirtualIO
│  │  │  │  │  .NETFramework,Version=v4.5.2.AssemblyAttributes.cs
│  │  │  │  │  .NETFramework,Version=v4.7.2.AssemblyAttributes.cs
│  │  │  │  │  Keyence_SR_SDK.KeyenceImageForm.resources
│  │  │  │  │  Keyence_SR_SDK.Keyence_SR_SDK_Control.resources
│  │  │  │  │  MtdComponent.csproj.CopyComplete
│  │  │  │  │  MtdComponent.csproj.FileListAbsolute.txt
│  │  │  │  │  MtdComponent.CylinderControl.resources
│  │  │  │  │  MtdComponent.dll
│  │  │  │  │  MtdComponent.ForceSensorControl.resources
│  │  │  │  │  MtdComponent.KeyenceSR2000Control.resources
│  │  │  │  │  MtdComponent.KeyenceSR700Control.resources
│  │  │  │  │  MtdComponent.NozzleControl.resources
│  │  │  │  │  MtdComponent.pdb
│  │  │  │  │  MtdComponent.PressureSensorLabel.resources
│  │  │  │  │  MtdComponent.Properties.Resources.resources
│  │  │  │  │  MtdComponent.RS232Control.resources
│  │  │  │  │
│  │  │  │  └─TempPE
│  │  │  │          Properties.Resources.Designer.cs.dll
│  │  │  │
│  │  │  └─x86
│  │  │      └─VirtualIO
│  │  │          │  build.force
│  │  │          │
│  │  │          └─TempPE
│  │  │                  Properties.Resources.Designer.cs.dll
│  │  │
│  │  ├─PressureSensor
│  │  │      PressureSensor.cs
│  │  │      PressureSensor1In.cs
│  │  │      PressureSensor2In.cs
│  │  │      PressureSensor4In.cs
│  │  │      PressureSensorFactory.cs
│  │  │      PressureSensorLabel.cs
│  │  │      PressureSensorLabel.Designer.cs
│  │  │      PressureSensorLabel.resx
│  │  │
│  │  ├─Properties
│  │  │      AssemblyInfo.cs
│  │  │      Resources.Designer.cs
│  │  │      Resources.resx
│  │  │      Settings.Designer.cs
│  │  │      Settings.settings
│  │  │
│  │  ├─RS232
│  │  │      OT_N5P.cs
│  │  │      RS232.cs
│  │  │      RS232Control.cs
│  │  │      RS232Control.Designer.cs
│  │  │      RS232Control.resx
│  │  │
│  │  └─System.EnterpriseServices.pdb
│  │      └─45F22BD4C6DF4455B1AA4609D37EB3621
│  │              System.EnterpriseServices.pdb
│  │
│  ├─mtd-share-lib-mtdcv
│  │  │  App.config
│  │  │  Component.cs
│  │  │  MsgAnalysis.cs
│  │  │  MtdCV-README.docx
│  │  │  MtdCV.csproj
│  │  │  MtdCV.csproj.vspscc
│  │  │
│  │  ├─.vs
│  │  │  └─MtdSharedLibraries
│  │  │      └─v15
│  │  │              .suo
│  │  │
│  │  ├─AutoInitial
│  │  │      AutoInitialCCD.cs
│  │  │      AutoInitialImgeProcess.cs
│  │  │
│  │  ├─BasicFunctions
│  │  │  │  BasicImgParameters.cs
│  │  │  │  BasicImgProcess.cs
│  │  │  │  ImageConfirmWindow.cs
│  │  │  │  ImageConfirmWindow.designer.cs
│  │  │  │  ImageConfirmWindow.resx
│  │  │  │  Utilities.cs
│  │  │  │  ZBarFunction.cs
│  │  │  │
│  │  │  ├─1D_Barcode
│  │  │  │      1D_BarcodeInspectForm.cs
│  │  │  │      1D_BarcodeInspectForm.Designer.cs
│  │  │  │      1D_BarcodeInspectForm.resx
│  │  │  │      1D_BarcodeInspectUI.cs
│  │  │  │      1D_BarcodeInspectUI.Designer.cs
│  │  │  │      1D_BarcodeInspectUI.resx
│  │  │  │      1D_BarcodeReaderForm.cs
│  │  │  │      1D_BarcodeReaderForm.Designer.cs
│  │  │  │      1D_BarcodeReaderForm.resx
│  │  │  │      1D_BarcodeReaderUI.cs
│  │  │  │      1D_BarcodeReaderUI.Designer.cs
│  │  │  │      1D_BarcodeReaderUI.resx
│  │  │  │      Inspect1D_BarcodeParameterUI.cs
│  │  │  │      Inspect1D_BarcodeParameterUI.Designer.cs
│  │  │  │      Inspect1D_BarcodeParameterUI.resx
│  │  │  │      Inspect_1DBarcode.cs
│  │  │  │      Read1D_Barcode.cs
│  │  │  │      Read1D_BarcodeParameterUI.cs
│  │  │  │      Read1D_BarcodeParameterUI.designer.cs
│  │  │  │      Read1D_BarcodeParameterUI.resx
│  │  │  │
│  │  │  ├─Alignment
│  │  │  │      AlignmentFeature.cs
│  │  │  │
│  │  │  ├─Brightness
│  │  │  │      BeightnessSettingForm.cs
│  │  │  │      BeightnessSettingForm.designer.cs
│  │  │  │      BeightnessSettingForm.resx
│  │  │  │      BrightnessAdjust.cs
│  │  │  │      ImgProcessBCG_UI.cs
│  │  │  │      ImgProcessBCG_UI.designer.cs
│  │  │  │      ImgProcessBCG_UI.resx
│  │  │  │
│  │  │  ├─BrightParticleCenter
│  │  │  │      BrightParticleCenterFinder.cs
│  │  │  │      BrightParticleCenterFinderForm.cs
│  │  │  │      BrightParticleCenterFinderForm.Designer.cs
│  │  │  │      BrightParticleCenterFinderForm.resx
│  │  │  │      ImgProcessBrightParticleCenter.cs
│  │  │  │      ImgProcessBrightParticleCenter.Designer.cs
│  │  │  │      ImgProcessBrightParticleCenter.resx
│  │  │  │
│  │  │  ├─ContourAnalysis
│  │  │  │      ContourAnalysis.cs
│  │  │  │      ContourAnalysisForm.cs
│  │  │  │      ContourAnalysisForm.Designer.cs
│  │  │  │      ContourAnalysisForm.resx
│  │  │  │      ContourAnalysisParameterUI.cs
│  │  │  │      ContourAnalysisParameterUI.Designer.cs
│  │  │  │      ContourAnalysisParameterUI.resx
│  │  │  │      ContourAnalysisUI.cs
│  │  │  │      ContourAnalysisUI.Designer.cs
│  │  │  │      ContourAnalysisUI.resx
│  │  │  │
│  │  │  ├─DataMatrix
│  │  │  │      DataMatrixReader.cs
│  │  │  │      DataMatrixReaderForm.cs
│  │  │  │      DataMatrixReaderForm.designer.cs
│  │  │  │      DataMatrixReaderForm.resx
│  │  │  │      DataMatrixReaderParameterUI.cs
│  │  │  │      DataMatrixReaderParameterUI.designer.cs
│  │  │  │      DataMatrixReaderParameterUI.resx
│  │  │  │      DataMatrixReaderUI.cs
│  │  │  │      DataMatrixReaderUI.Designer.cs
│  │  │  │      DataMatrixReaderUI.resx
│  │  │  │
│  │  │  ├─DefectInspection
│  │  │  │      GoldenTemplateComparison.cs
│  │  │  │      GoldenTemplateComparisonForm.cs
│  │  │  │      GoldenTemplateComparisonForm.Designer.cs
│  │  │  │      GoldenTemplateComparisonForm.resx
│  │  │  │      GoldenTemplateComparisonUI.cs
│  │  │  │      GoldenTemplateComparisonUI.Designer.cs
│  │  │  │      GoldenTemplateComparisonUI.resx
│  │  │  │      GoldenTemplateParamterUI.cs
│  │  │  │      GoldenTemplateParamterUI.Designer.cs
│  │  │  │      GoldenTemplateParamterUI.resx
│  │  │  │
│  │  │  ├─EdgeDetector
│  │  │  │      AdvancedEdgeDetector.cs
│  │  │  │      AdvancedEdgeDetectorParameterUI.cs
│  │  │  │      AdvancedEdgeDetectorParameterUI.Designer.cs
│  │  │  │      AdvancedEdgeDetectorParameterUI.resx
│  │  │  │      EdgeDetectorForm.cs
│  │  │  │      EdgeDetectorForm.Designer.cs
│  │  │  │      EdgeDetectorForm.resx
│  │  │  │      EdgeDetectorUI.cs
│  │  │  │      EdgeDetectorUI.Designer.cs
│  │  │  │      EdgeDetectorUI.resx
│  │  │  │      SimpleEdgeDetector.cs
│  │  │  │      SimpleEdgeDetectorParameterUI.cs
│  │  │  │      SimpleEdgeDetectorParameterUI.Designer.cs
│  │  │  │      SimpleEdgeDetectorParameterUI.resx
│  │  │  │
│  │  │  ├─FindCircularEdge
│  │  │  │      CircularEdgeFinder.cs
│  │  │  │      CircularEdgeFinderForm.cs
│  │  │  │      CircularEdgeFinderForm.Designer.cs
│  │  │  │      CircularEdgeFinderForm.resx
│  │  │  │      CircularEdgeParameterUI.cs
│  │  │  │      CircularEdgeParameterUI.designer.cs
│  │  │  │      CircularEdgeParameterUI.resx
│  │  │  │      ImgProcessCircularEdge.cs
│  │  │  │      ImgProcessCircularEdge.designer.cs
│  │  │  │      ImgProcessCircularEdge.resx
│  │  │  │
│  │  │  ├─FindLineEdge
│  │  │  │      GetLineEndPoint.cs
│  │  │  │      GetLineStartPoint.cs
│  │  │  │      ImgProcessLineEdge.cs
│  │  │  │      ImgProcessLineEdge.designer.cs
│  │  │  │      ImgProcessLineEdge.resx
│  │  │  │      LineEdgeFinder.cs
│  │  │  │      LineEdgeFinderForm.cs
│  │  │  │      LineEdgeFinderForm.Designer.cs
│  │  │  │      LineEdgeFinderForm.resx
│  │  │  │      LineEdgeParameterUI.cs
│  │  │  │      LineEdgeParameterUI.designer.cs
│  │  │  │      LineEdgeParameterUI.resx
│  │  │  │
│  │  │  ├─Frame
│  │  │  │      ReferenceFrame.cs
│  │  │  │      RefFrameControl.cs
│  │  │  │      RefFrameControl.Designer.cs
│  │  │  │      RefFrameControl.resx
│  │  │  │
│  │  │  ├─GeometricEdgePatternMatch
│  │  │  │      GeometricEdgeBasedPatternMatcherForm.cs
│  │  │  │      GeometricEdgeBasedPatternMatcherForm.Designer.cs
│  │  │  │      GeometricEdgeBasedPatternMatcherForm.resx
│  │  │  │      GeometricEdgePatternMatcher.cs
│  │  │  │      GeometricEdgePatternMatchParameterUI.cs
│  │  │  │      GeometricEdgePatternMatchParameterUI.Designer.cs
│  │  │  │      GeometricEdgePatternMatchParameterUI.resx
│  │  │  │      ImgProcessGeometricEdgePatternMatch.cs
│  │  │  │      ImgProcessGeometricEdgePatternMatch.Designer.cs
│  │  │  │      ImgProcessGeometricEdgePatternMatch.resx
│  │  │  │
│  │  │  ├─GrayLookupTable
│  │  │  │      GrayLookupTable.cs
│  │  │  │      GrayLookupTableForm.cs
│  │  │  │      GrayLookupTableForm.designer.cs
│  │  │  │      GrayLookupTableForm.resx
│  │  │  │      ImgProcessGrayLookupTable.cs
│  │  │  │      ImgProcessGrayLookupTable.designer.cs
│  │  │  │      ImgProcessGrayLookupTable.resx
│  │  │  │
│  │  │  ├─GrayMorthology
│  │  │  │      GrayMorthology.cs
│  │  │  │      GrayMorthologyForm.cs
│  │  │  │      GrayMorthologyForm.designer.cs
│  │  │  │      GrayMorthologyForm.resx
│  │  │  │      ImgProcessGrayMorthology.cs
│  │  │  │      ImgProcessGrayMorthology.designer.cs
│  │  │  │      ImgProcessGrayMorthology.resx
│  │  │  │
│  │  │  ├─HistogramCal
│  │  │  │      HistogramCal.cs
│  │  │  │      HistogramCalSettingForm.cs
│  │  │  │      HistogramCalSettingForm.designer.cs
│  │  │  │      HistogramCalSettingForm.resx
│  │  │  │      ImgProcessHistogramCal.cs
│  │  │  │      ImgProcessHistogramCal.designer.cs
│  │  │  │      ImgProcessHistogramCal.resx
│  │  │  │
│  │  │  ├─LinesCombination
│  │  │  │      DistanceOfTwoParallelLines.cs
│  │  │  │
│  │  │  ├─LocationFromLineCircle
│  │  │  │      GetAngle.cs
│  │  │  │      GetIntersection.cs
│  │  │  │      PerpendicularLine.cs
│  │  │  │
│  │  │  ├─Morthology
│  │  │  │      ImgProcessMorthology.cs
│  │  │  │      ImgProcessMorthology.designer.cs
│  │  │  │      ImgProcessMorthology.resx
│  │  │  │      Morthology.cs
│  │  │  │      MorthologyForm.cs
│  │  │  │      MorthologyForm.designer.cs
│  │  │  │      MorthologyForm.resx
│  │  │  │
│  │  │  ├─MultiPatternMatch
│  │  │  │      ImgProcessMultiPatternMatch.cs
│  │  │  │      ImgProcessMultiPatternMatch.Designer.cs
│  │  │  │      ImgProcessMultiPatternMatch.resx
│  │  │  │      MultiPatternMatch.cs
│  │  │  │      MultiPatternMatcherForm.cs
│  │  │  │      MultiPatternMatcherForm.Designer.cs
│  │  │  │      MultiPatternMatcherForm.resx
│  │  │  │
│  │  │  ├─OCR
│  │  │  │      ImgProcessOCRReader.cs
│  │  │  │      ImgProcessOCRReader.Designer.cs
│  │  │  │      ImgProcessOCRReader.resx
│  │  │  │      OCRReader.cs
│  │  │  │      OCRReaderForm.cs
│  │  │  │      OCRReaderForm.Designer.cs
│  │  │  │      OCRReaderForm.resx
│  │  │  │
│  │  │  ├─ParticleAnalysis
│  │  │  │      ImgProcessParticleAnalysis.cs
│  │  │  │      ImgProcessParticleAnalysis.designer.cs
│  │  │  │      ImgProcessParticleAnalysis.resx
│  │  │  │      ParticleAnalysis.cs
│  │  │  │      ParticleAnalysisForm.cs
│  │  │  │      ParticleAnalysisForm.designer.cs
│  │  │  │      ParticleAnalysisForm.resx
│  │  │  │
│  │  │  ├─ParticleFilter
│  │  │  │      ImgProcessParticleFilter.cs
│  │  │  │      ImgProcessParticleFilter.designer.cs
│  │  │  │      ImgProcessParticleFilter.resx
│  │  │  │      ParticleFilter.cs
│  │  │  │      ParticleFilterForm.cs
│  │  │  │      ParticleFilterForm.designer.cs
│  │  │  │      ParticleFilterForm.resx
│  │  │  │
│  │  │  ├─PatternMatch
│  │  │  │      ImgProcessPatternMatch.cs
│  │  │  │      ImgProcessPatternMatch.designer.cs
│  │  │  │      ImgProcessPatternMatch.resx
│  │  │  │      PatternMatcher.cs
│  │  │  │      PatternMatcherForm.cs
│  │  │  │      PatternMatcherForm.Designer.cs
│  │  │  │      PatternMatcherForm.resx
│  │  │  │      PatternMatchParameterUI.cs
│  │  │  │      PatternMatchParameterUI.designer.cs
│  │  │  │      PatternMatchParameterUI.resx
│  │  │  │
│  │  │  ├─PointsCombination
│  │  │  │      CenterOfPoints.cs
│  │  │  │      DistanceOfTwoPoints.cs
│  │  │  │      EllipseFit.cs
│  │  │  │      GetPoint.cs
│  │  │  │      GetRotatedRectangleContourFromFourCorners.cs
│  │  │  │      LineBuiltByMultiPoints.cs
│  │  │  │      LineBuiltByTwoPoints.cs
│  │  │  │
│  │  │  ├─QRCode
│  │  │  │      QrCodeReader.cs
│  │  │  │      QrCodeReaderSettingForm.cs
│  │  │  │      QrCodeReaderSettingForm.Designer.cs
│  │  │  │      QrCodeReaderSettingForm.resx
│  │  │  │      QRReaderParameterUI.cs
│  │  │  │      QRReaderParameterUI.Designer.cs
│  │  │  │      QRReaderParameterUI.resx
│  │  │  │      QRReaderUI.cs
│  │  │  │      QRReaderUI.Designer.cs
│  │  │  │      QRReaderUI.resx
│  │  │  │
│  │  │  ├─Quantify
│  │  │  │      ImgProcessQuantify.cs
│  │  │  │      ImgProcessQuantify.Designer.cs
│  │  │  │      ImgProcessQuantify.resx
│  │  │  │      Quantify.cs
│  │  │  │      QuantifyForm.cs
│  │  │  │      QuantifyForm.Designer.cs
│  │  │  │      QuantifyForm.resx
│  │  │  │      QuantifyParameterUI.cs
│  │  │  │      QuantifyParameterUI.Designer.cs
│  │  │  │      QuantifyParameterUI.resx
│  │  │  │
│  │  │  ├─Rotate
│  │  │  │      ImageRotation.cs
│  │  │  │      ImageRotationSettingForm.cs
│  │  │  │      ImageRotationSettingForm.Designer.cs
│  │  │  │      ImageRotationSettingForm.resx
│  │  │  │      ImgProcessRotation.cs
│  │  │  │      ImgProcessRotation.Designer.cs
│  │  │  │      ImgProcessRotation.resx
│  │  │  │
│  │  │  ├─SharedMultiPatternMatch
│  │  │  │      ImgProcessSharedMultiPatternMatch.cs
│  │  │  │      ImgProcessSharedMultiPatternMatch.Designer.cs
│  │  │  │      ImgProcessSharedMultiPatternMatch.resx
│  │  │  │      SharedMultiPatternMatch.cs
│  │  │  │      SharedMultiPatternMatcherForm.cs
│  │  │  │      SharedMultiPatternMatcherForm.Designer.cs
│  │  │  │      SharedMultiPatternMatcherForm.resx
│  │  │  │
│  │  │  ├─Threshold
│  │  │  │      ImgProcessThreshold.cs
│  │  │  │      ImgProcessThreshold.Designer.cs
│  │  │  │      ImgProcessThreshold.resx
│  │  │  │      Threshold.cs
│  │  │  │      ThresholdForm.cs
│  │  │  │      ThresholdForm.Designer.cs
│  │  │  │      ThresholdForm.resx
│  │  │  │
│  │  │  └─VarCalculation
│  │  │          ImgProcessVarCalculation.cs
│  │  │          ImgProcessVarCalculation.Designer.cs
│  │  │          ImgProcessVarCalculation.resx
│  │  │          VarCalculationForm.cs
│  │  │          VarCalculationForm.Designer.cs
│  │  │          VarCalculationForm.resx
│  │  │          VarCalculator.cs
│  │  │          VarCalculatorFor2.cs
│  │  │
│  │  ├─bin
│  │  │  ├─Debug
│  │  │  │      AMS.Profile.dll
│  │  │  │      Basler.Pylon.dll
│  │  │  │      libiconv-2.dll
│  │  │  │      libzbar-cil.dll
│  │  │  │      libzbar.dll
│  │  │  │      MtdCV.dll
│  │  │  │      MtdCV.dll.config
│  │  │  │      MtdCV.pdb
│  │  │  │      MtdLibrary.dll
│  │  │  │      MtdLibrary.dll.config
│  │  │  │      MtdLibrary.pdb
│  │  │  │      MvCameraControl.Net.dll
│  │  │  │      NationalInstruments.Common.dll
│  │  │  │      NationalInstruments.Vision.Common.dll
│  │  │  │      NationalInstruments.Vision.dll
│  │  │  │      PylonC.NET.dll
│  │  │  │      PylonC.NETSupportLibrary.dll
│  │  │  │
│  │  │  ├─Release
│  │  │  │      AMS.Profile.dll
│  │  │  │      Automation.BDaq.dll
│  │  │  │      IoControl.dll
│  │  │  │      IoControl.pdb
│  │  │  │      libzbar-cil.dll
│  │  │  │      MtdCV.dll
│  │  │  │      MtdCV.dll.config
│  │  │  │      MtdCV.pdb
│  │  │  │      MtdLibrary.dll
│  │  │  │      MtdLibrary.pdb
│  │  │  │      MvCameraControl.Net.dll
│  │  │  │      NationalInstruments.Common.dll
│  │  │  │      NationalInstruments.Vision.Common.dll
│  │  │  │      NationalInstruments.Vision.dll
│  │  │  │      PylonC.NET.dll
│  │  │  │      PylonC.NET.xml
│  │  │  │      PylonC.NETSupportLibrary.dll
│  │  │  │
│  │  │  └─VirtualIO
│  │  │          AMS.Profile.dll
│  │  │          Basler.Pylon.dll
│  │  │          libiconv-2.dll
│  │  │          libzbar-cil.dll
│  │  │          libzbar.dll
│  │  │          MtdCV.dll
│  │  │          MtdCV.dll.config
│  │  │          MtdCV.pdb
│  │  │          MtdLibrary.dll
│  │  │          MtdLibrary.dll.config
│  │  │          MtdLibrary.pdb
│  │  │          MvCameraControl.Net.dll
│  │  │          NationalInstruments.Common.dll
│  │  │          NationalInstruments.Common.Native.dll
│  │  │          NationalInstruments.MStudioCLM.dll
│  │  │          NationalInstruments.NiLmClientDLL.dll
│  │  │          NationalInstruments.Vision.Common.dll
│  │  │          NationalInstruments.Vision.dll
│  │  │          PylonC.NET.dll
│  │  │          PylonC.NETSupportLibrary.dll
│  │  │
│  │  ├─CCD_Light
│  │  │  │  CcdBasicFunctionUI.cs
│  │  │  │  CcdBasicFunctionUI.designer.cs
│  │  │  │  CcdBasicFunctionUI.resx
│  │  │  │  CcdExpTimeUI.cs
│  │  │  │  CcdExpTimeUI.designer.cs
│  │  │  │  CcdExpTimeUI.resx
│  │  │  │  CCD_Light_Modual.cs
│  │  │  │  LightIntensityUI.cs
│  │  │  │  LightIntensityUI.designer.cs
│  │  │  │  LightIntensityUI.resx
│  │  │  │
│  │  │  ├─CCD
│  │  │  │      CameraBase.cs
│  │  │  │      CameraFunction_UI.cs
│  │  │  │      HikCamera.cs
│  │  │  │      PylonCamera_V61.cs
│  │  │  │      PylonCamera_V62.cs
│  │  │  │      VirtualCamera.cs
│  │  │  │
│  │  │  └─Light
│  │  │          LightController.cs
│  │  │          LightControllerList.cs
│  │  │          NaroLightController.cs
│  │  │          OPTController.cs
│  │  │          OPTControllerAPI.cs
│  │  │          VirtualLightController.cs
│  │  │
│  │  ├─CombinationUse
│  │  │      TryGroup.cs
│  │  │
│  │  ├─lib
│  │  │      AMS.Profile.dll
│  │  │      Basler.Pylon.dll
│  │  │      libiconv-2.dll
│  │  │      libzbar-cil.dll
│  │  │      libzbar.dll
│  │  │      MvCameraControl.Net.dll
│  │  │      NationalInstruments.Common.dll
│  │  │      NationalInstruments.Vision.Common.dll
│  │  │      NationalInstruments.Vision.dll
│  │  │      OPTController.dll
│  │  │      PylonC.NET.dll
│  │  │      PylonC.NETSupportLibrary.dll
│  │  │
│  │  ├─NIViewer
│  │  │      NIViewer.cs
│  │  │      NIViewer.Designer.cs
│  │  │      NIViewer.resx
│  │  │
│  │  ├─obj
│  │  │  ├─Debug
│  │  │  │  │  .NETFramework,Version=v4.5.2.AssemblyAttributes.cs
│  │  │  │  │  .NETFramework,Version=v4.7.2.AssemblyAttributes.cs
│  │  │  │  │  MtdCV.AdvancedEdgeDetectorParameterUI.resources
│  │  │  │  │  MtdCV.BasicFunctions.Frame.RefFrameControl.resources
│  │  │  │  │  MtdCV.BeightnessSettingForm.resources
│  │  │  │  │  MtdCV.BrightParticleCenterFinderForm.resources
│  │  │  │  │  MtdCV.CcdBasicFunctionUI.resources
│  │  │  │  │  MtdCV.CcdExpTimeUI.resources
│  │  │  │  │  MtdCV.CircularEdgeFinderForm.resources
│  │  │  │  │  MtdCV.CircularEdgeParameterUI.resources
│  │  │  │  │  MtdCV.ContourAnalysisForm.resources
│  │  │  │  │  MtdCV.ContourAnalysisParameterUI.resources
│  │  │  │  │  MtdCV.ContourAnalysisUI.resources
│  │  │  │  │  MtdCV.csproj.CopyComplete
│  │  │  │  │  MtdCV.csproj.FileListAbsolute.txt
│  │  │  │  │  MtdCV.DataMatrixReaderForm.resources
│  │  │  │  │  MtdCV.DataMatrixReaderParameterUI.resources
│  │  │  │  │  MtdCV.DataMatrixReaderUI.resources
│  │  │  │  │  MtdCV.dll
│  │  │  │  │  MtdCV.EdgeDetectorForm.resources
│  │  │  │  │  MtdCV.EdgeDetectorUI.resources
│  │  │  │  │  MtdCV.GeometricEdgeBasedPatternMatcherForm.resources
│  │  │  │  │  MtdCV.GeometricEdgePatternMatchParameterUI.resources
│  │  │  │  │  MtdCV.GoldenTemplateComparisonForm.resources
│  │  │  │  │  MtdCV.GoldenTemplateComparisonUI.resources
│  │  │  │  │  MtdCV.GoldenTemplateParamterUI.resources
│  │  │  │  │  MtdCV.GrayLookupTableForm.resources
│  │  │  │  │  MtdCV.GrayMorthologyForm.resources
│  │  │  │  │  MtdCV.HistogramCalSettingForm.resources
│  │  │  │  │  MtdCV.ImageConfirmWindow.resources
│  │  │  │  │  MtdCV.ImageProcessGrayMorthology.resources
│  │  │  │  │  MtdCV.ImageRotationSettingForm.resources
│  │  │  │  │  MtdCV.ImgProcessBCG_UI.resources
│  │  │  │  │  MtdCV.ImgProcessBrightParticleCenter.resources
│  │  │  │  │  MtdCV.ImgProcessEdgeBasic_Circle.resources
│  │  │  │  │  MtdCV.ImgProcessEdgeBasic_Line.resources
│  │  │  │  │  MtdCV.ImgProcessGeometricEdgePatternMatch.resources
│  │  │  │  │  MtdCV.ImgProcessGrayLookupTable.resources
│  │  │  │  │  MtdCV.ImgProcessHistogramCal.resources
│  │  │  │  │  MtdCV.ImgProcessMorthology.resources
│  │  │  │  │  MtdCV.ImgProcessMultiPatternMatch.resources
│  │  │  │  │  MtdCV.ImgProcessOCRReader.resources
│  │  │  │  │  MtdCV.ImgProcessParticleAnalysis.resources
│  │  │  │  │  MtdCV.ImgProcessParticleFilter.resources
│  │  │  │  │  MtdCV.ImgProcessPatternMatch.resources
│  │  │  │  │  MtdCV.ImgProcessQuantify.resources
│  │  │  │  │  MtdCV.ImgProcessRotation.resources
│  │  │  │  │  MtdCV.ImgProcessSharedMultiPatternMatch.resources
│  │  │  │  │  MtdCV.ImgProcessThreshold.resources
│  │  │  │  │  MtdCV.ImgProcessVarCalculation.resources
│  │  │  │  │  MtdCV.InputConstructorDataForm.resources
│  │  │  │  │  MtdCV.InputConstructorDataForm_ArrayInput.resources
│  │  │  │  │  MtdCV.Inspect1D_BarcodeParameterUI.resources
│  │  │  │  │  MtdCV.LightIntensityUI.resources
│  │  │  │  │  MtdCV.LineEdgeFinderForm.resources
│  │  │  │  │  MtdCV.LineEdgeParameterUI.resources
│  │  │  │  │  MtdCV.MorthologyForm.resources
│  │  │  │  │  MtdCV.MultiPatternMatcherForm.resources
│  │  │  │  │  MtdCV.NIViewer.resources
│  │  │  │  │  MtdCV.OCRReaderForm.resources
│  │  │  │  │  MtdCV.ParticleAnalysisForm.resources
│  │  │  │  │  MtdCV.ParticleFilterForm.resources
│  │  │  │  │  MtdCV.PatternMatcherForm.resources
│  │  │  │  │  MtdCV.PatternMatchParameterUI.resources
│  │  │  │  │  MtdCV.pdb
│  │  │  │  │  MtdCV.ProcessSessionBuilderUI.resources
│  │  │  │  │  MtdCV.Properties.Resources.resources
│  │  │  │  │  MtdCV.QrCodeReaderSettingForm.resources
│  │  │  │  │  MtdCV.QRReaderParameterUI.resources
│  │  │  │  │  MtdCV.QRReaderUI.resources
│  │  │  │  │  MtdCV.QuantifyForm.resources
│  │  │  │  │  MtdCV.QuantifyParameterUI.resources
│  │  │  │  │  MtdCV.Read1D_BarcodeParameterUI.resources
│  │  │  │  │  MtdCV.SharedMultiPatternMatcherForm.resources
│  │  │  │  │  MtdCV.SimpleEdgeDetectorParameterUI.resources
│  │  │  │  │  MtdCV.ThresholdForm.resources
│  │  │  │  │  MtdCV.VarCalculationForm.resources
│  │  │  │  │  MtdCV._1D_BarcodeInspectForm.resources
│  │  │  │  │  MtdCV._1D_BarcodeInspectUI.resources
│  │  │  │  │  MtdCV._1D_BarcodeReaderForm.resources
│  │  │  │  │  MtdCV._1D_BarcodeReaderUI.resources
│  │  │  │  │
│  │  │  │  └─TempPE
│  │  │  │          Properties.Resources.Designer.cs.dll
│  │  │  │
│  │  │  ├─Release
│  │  │  │  │  MtdCV.AdvancedEdgeDetectorParameterUI.resources
│  │  │  │  │  MtdCV.BasicFunctions.Frame.RefFrameControl.resources
│  │  │  │  │  MtdCV.BeightnessSettingForm.resources
│  │  │  │  │  MtdCV.CcdBasicFunctionUI.resources
│  │  │  │  │  MtdCV.CcdExpTimeUI.resources
│  │  │  │  │  MtdCV.CircularEdgeFinderForm.resources
│  │  │  │  │  MtdCV.CircularEdgeParameterUI.resources
│  │  │  │  │  MtdCV.ContourAnalysisForm.resources
│  │  │  │  │  MtdCV.ContourAnalysisParameterUI.resources
│  │  │  │  │  MtdCV.ContourAnalysisUI.resources
│  │  │  │  │  MtdCV.csproj.FileListAbsolute.txt
│  │  │  │  │  MtdCV.DataMatrixReaderForm.resources
│  │  │  │  │  MtdCV.DataMatrixReaderParameterUI.resources
│  │  │  │  │  MtdCV.DataMatrixReaderUI.resources
│  │  │  │  │  MtdCV.dll
│  │  │  │  │  MtdCV.EdgeDetectorForm.resources
│  │  │  │  │  MtdCV.EdgeDetectorUI.resources
│  │  │  │  │  MtdCV.GeometricEdgeBasedPatternMatcherForm.resources
│  │  │  │  │  MtdCV.GeometricEdgePatternMatchParameterUI.resources
│  │  │  │  │  MtdCV.GoldenTemplateComparisonForm.resources
│  │  │  │  │  MtdCV.GoldenTemplateComparisonUI.resources
│  │  │  │  │  MtdCV.GoldenTemplateParamterUI.resources
│  │  │  │  │  MtdCV.ImageConfirmWindow.resources
│  │  │  │  │  MtdCV.ImgProcessBCG_UI.resources
│  │  │  │  │  MtdCV.ImgProcessEdgeBasic_Circle.resources
│  │  │  │  │  MtdCV.ImgProcessEdgeBasic_Line.resources
│  │  │  │  │  MtdCV.ImgProcessGeometricEdgePatternMatch.resources
│  │  │  │  │  MtdCV.ImgProcessPatternMatch.resources
│  │  │  │  │  MtdCV.ImgProcessQuantify.resources
│  │  │  │  │  MtdCV.ImgProcessThreshold.resources
│  │  │  │  │  MtdCV.InputConstructorDataForm.resources
│  │  │  │  │  MtdCV.InputConstructorDataForm_ArrayInput.resources
│  │  │  │  │  MtdCV.Inspect1D_BarcodeParameterUI.resources
│  │  │  │  │  MtdCV.LightIntensityUI.resources
│  │  │  │  │  MtdCV.LineEdgeFinderForm.resources
│  │  │  │  │  MtdCV.LineEdgeParameterUI.resources
│  │  │  │  │  MtdCV.NIViewer.resources
│  │  │  │  │  MtdCV.PatternMatcherForm.resources
│  │  │  │  │  MtdCV.PatternMatchParameterUI.resources
│  │  │  │  │  MtdCV.pdb
│  │  │  │  │  MtdCV.ProcessSessionBuilderUI.resources
│  │  │  │  │  MtdCV.Properties.Resources.resources
│  │  │  │  │  MtdCV.QrCodeReaderSettingForm.resources
│  │  │  │  │  MtdCV.QRReaderParameterUI.resources
│  │  │  │  │  MtdCV.QRReaderUI.resources
│  │  │  │  │  MtdCV.QuantifyForm.resources
│  │  │  │  │  MtdCV.QuantifyParameterUI.resources
│  │  │  │  │  MtdCV.Read1D_BarcodeParameterUI.resources
│  │  │  │  │  MtdCV.SimpleEdgeDetectorParameterUI.resources
│  │  │  │  │  MtdCV.ThresholdForm.resources
│  │  │  │  │  MtdCV._1D_BarcodeInspectForm.resources
│  │  │  │  │  MtdCV._1D_BarcodeInspectUI.resources
│  │  │  │  │  MtdCV._1D_BarcodeReaderForm.resources
│  │  │  │  │  MtdCV._1D_BarcodeReaderUI.resources
│  │  │  │  │
│  │  │  │  └─TempPE
│  │  │  │          Properties.Resources.Designer.cs.dll
│  │  │  │
│  │  │  ├─VirtualIO
│  │  │  │  │  .NETFramework,Version=v4.5.2.AssemblyAttributes.cs
│  │  │  │  │  .NETFramework,Version=v4.7.2.AssemblyAttributes.cs
│  │  │  │  │  MtdCV.AdvancedEdgeDetectorParameterUI.resources
│  │  │  │  │  MtdCV.BasicFunctions.Frame.RefFrameControl.resources
│  │  │  │  │  MtdCV.BeightnessSettingForm.resources
│  │  │  │  │  MtdCV.BrightParticleCenterFinderForm.resources
│  │  │  │  │  MtdCV.CcdBasicFunctionUI.resources
│  │  │  │  │  MtdCV.CcdExpTimeUI.resources
│  │  │  │  │  MtdCV.CircularEdgeFinderForm.resources
│  │  │  │  │  MtdCV.CircularEdgeParameterUI.resources
│  │  │  │  │  MtdCV.ContourAnalysisForm.resources
│  │  │  │  │  MtdCV.ContourAnalysisParameterUI.resources
│  │  │  │  │  MtdCV.ContourAnalysisUI.resources
│  │  │  │  │  MtdCV.csproj.CopyComplete
│  │  │  │  │  MtdCV.csproj.FileListAbsolute.txt
│  │  │  │  │  MtdCV.DataMatrixReaderForm.resources
│  │  │  │  │  MtdCV.DataMatrixReaderParameterUI.resources
│  │  │  │  │  MtdCV.DataMatrixReaderUI.resources
│  │  │  │  │  MtdCV.dll
│  │  │  │  │  MtdCV.EdgeDetectorForm.resources
│  │  │  │  │  MtdCV.EdgeDetectorUI.resources
│  │  │  │  │  MtdCV.GeometricEdgeBasedPatternMatcherForm.resources
│  │  │  │  │  MtdCV.GeometricEdgePatternMatchParameterUI.resources
│  │  │  │  │  MtdCV.GoldenTemplateComparisonForm.resources
│  │  │  │  │  MtdCV.GoldenTemplateComparisonUI.resources
│  │  │  │  │  MtdCV.GoldenTemplateParamterUI.resources
│  │  │  │  │  MtdCV.GrayLookupTableForm.resources
│  │  │  │  │  MtdCV.GrayMorthologyForm.resources
│  │  │  │  │  MtdCV.HistogramCalSettingForm.resources
│  │  │  │  │  MtdCV.ImageConfirmWindow.resources
│  │  │  │  │  MtdCV.ImageProcessGrayMorthology.resources
│  │  │  │  │  MtdCV.ImageRotationSettingForm.resources
│  │  │  │  │  MtdCV.ImgProcessBCG_UI.resources
│  │  │  │  │  MtdCV.ImgProcessBrightParticleCenter.resources
│  │  │  │  │  MtdCV.ImgProcessEdgeBasic_Circle.resources
│  │  │  │  │  MtdCV.ImgProcessEdgeBasic_Line.resources
│  │  │  │  │  MtdCV.ImgProcessGeometricEdgePatternMatch.resources
│  │  │  │  │  MtdCV.ImgProcessGrayLookupTable.resources
│  │  │  │  │  MtdCV.ImgProcessHistogramCal.resources
│  │  │  │  │  MtdCV.ImgProcessMorthology.resources
│  │  │  │  │  MtdCV.ImgProcessMultiPatternMatch.resources
│  │  │  │  │  MtdCV.ImgProcessOCRReader.resources
│  │  │  │  │  MtdCV.ImgProcessParticleAnalysis.resources
│  │  │  │  │  MtdCV.ImgProcessParticleFilter.resources
│  │  │  │  │  MtdCV.ImgProcessPatternMatch.resources
│  │  │  │  │  MtdCV.ImgProcessQuantify.resources
│  │  │  │  │  MtdCV.ImgProcessRotation.resources
│  │  │  │  │  MtdCV.ImgProcessSharedMultiPatternMatch.resources
│  │  │  │  │  MtdCV.ImgProcessThreshold.resources
│  │  │  │  │  MtdCV.ImgProcessVarCalculation.resources
│  │  │  │  │  MtdCV.InputConstructorDataForm.resources
│  │  │  │  │  MtdCV.InputConstructorDataForm_ArrayInput.resources
│  │  │  │  │  MtdCV.Inspect1D_BarcodeParameterUI.resources
│  │  │  │  │  MtdCV.LightIntensityUI.resources
│  │  │  │  │  MtdCV.LineEdgeFinderForm.resources
│  │  │  │  │  MtdCV.LineEdgeParameterUI.resources
│  │  │  │  │  MtdCV.MorthologyForm.resources
│  │  │  │  │  MtdCV.MultiPatternMatcherForm.resources
│  │  │  │  │  MtdCV.NIViewer.resources
│  │  │  │  │  MtdCV.OCRReaderForm.resources
│  │  │  │  │  MtdCV.ParticleAnalysisForm.resources
│  │  │  │  │  MtdCV.ParticleFilterForm.resources
│  │  │  │  │  MtdCV.PatternMatcherForm.resources
│  │  │  │  │  MtdCV.PatternMatchParameterUI.resources
│  │  │  │  │  MtdCV.pdb
│  │  │  │  │  MtdCV.ProcessSessionBuilderUI.resources
│  │  │  │  │  MtdCV.Properties.Resources.resources
│  │  │  │  │  MtdCV.QrCodeReaderSettingForm.resources
│  │  │  │  │  MtdCV.QRReaderParameterUI.resources
│  │  │  │  │  MtdCV.QRReaderUI.resources
│  │  │  │  │  MtdCV.QuantifyForm.resources
│  │  │  │  │  MtdCV.QuantifyParameterUI.resources
│  │  │  │  │  MtdCV.Read1D_BarcodeParameterUI.resources
│  │  │  │  │  MtdCV.SharedMultiPatternMatcherForm.resources
│  │  │  │  │  MtdCV.SimpleEdgeDetectorParameterUI.resources
│  │  │  │  │  MtdCV.ThresholdForm.resources
│  │  │  │  │  MtdCV.VarCalculationForm.resources
│  │  │  │  │  MtdCV._1D_BarcodeInspectForm.resources
│  │  │  │  │  MtdCV._1D_BarcodeInspectUI.resources
│  │  │  │  │  MtdCV._1D_BarcodeReaderForm.resources
│  │  │  │  │  MtdCV._1D_BarcodeReaderUI.resources
│  │  │  │  │
│  │  │  │  └─TempPE
│  │  │  │          Properties.Resources.Designer.cs.dll
│  │  │  │
│  │  │  └─x86
│  │  │      └─VirtualIO
│  │  │          │  build.force
│  │  │          │
│  │  │          └─TempPE
│  │  │                  Properties.Resources.Designer.cs.dll
│  │  │
│  │  ├─ProcessSessionBuilder
│  │  │      InputConstructorDataForm.cs
│  │  │      InputConstructorDataForm.Designer.cs
│  │  │      InputConstructorDataForm.resx
│  │  │      InputConstructorDataForm_ArrayInput.cs
│  │  │      InputConstructorDataForm_ArrayInput.Designer.cs
│  │  │      InputConstructorDataForm_ArrayInput.resx
│  │  │      ProcessSessionBuilder.cs
│  │  │      ProcessSessionBuilderUI.cs
│  │  │      ProcessSessionBuilderUI.Designer.cs
│  │  │      ProcessSessionBuilderUI.resx
│  │  │
│  │  ├─Properties
│  │  │      AssemblyInfo.cs
│  │  │      Resources.Designer.cs
│  │  │      Resources.resx
│  │  │      Settings.Designer.cs
│  │  │      Settings.settings
│  │  │
│  │  └─Resources
│  │          icon-viewer-back.png
│  │          icon-viewer-expand.png
│  │          icon-viewer-grab.png
│  │          icon-viewer-link.png
│  │          icon-viewer-live.png
│  │          icon-viewer-open.png
│  │          icon-viewer-out.png
│  │          icon-viewer-pause.png
│  │          icon-viewer-save.png
│  │          icon-viewer-snap.png
│  │          icon-viewer-stop.png
│  │          icon-viewer-view.png
│  │
│  ├─mtd-share-lib-mtdframework
│  │  │  App.config
│  │  │  MtdEquipmentBase.cs
│  │  │  MtdFormBase.cs
│  │  │  MtdFormBase.Designer.cs
│  │  │  MtdFormBase.resx
│  │  │  MtdFramework.csproj
│  │  │  MtdFramework.csproj.vspscc
│  │  │  pingme.txt
│  │  │
│  │  ├─bin
│  │  │  ├─Debug
│  │  │  │      AdvMotAPI.dll
│  │  │  │      AdvMotProject.dll
│  │  │  │      AdvMotProject.pdb
│  │  │  │      AMS.Profile.dll
│  │  │  │      Automation.BDaq.dll
│  │  │  │      Communication.dll
│  │  │  │      IoControl.dll
│  │  │  │      IoControl.dll.config
│  │  │  │      IoControl.pdb
│  │  │  │      Keyence.AutoID.SDK.dll
│  │  │  │      MtdComponent.dll
│  │  │  │      MtdComponent.pdb
│  │  │  │      MtdFramework.dll
│  │  │  │      MtdFramework.dll.config
│  │  │  │      MtdFramework.pdb
│  │  │  │      MtdLibrary.dll
│  │  │  │      MtdLibrary.dll.config
│  │  │  │      MtdLibrary.pdb
│  │  │  │      VncClientControlCommon.dll
│  │  │  │      VncClientControlCommonLib.dll
│  │  │  │
│  │  │  └─Release
│  │  │          AMS.Profile.dll
│  │  │          Automation.BDaq.dll
│  │  │          Communication.dll
│  │  │          IoControl.dll
│  │  │          IoControl.pdb
│  │  │          Keyence.AutoID.SDK.dll
│  │  │          MtdComponent.dll
│  │  │          MtdComponent.pdb
│  │  │          MtdFramework.dll
│  │  │          MtdFramework.dll.config
│  │  │          MtdFramework.pdb
│  │  │          MtdLibrary.dll
│  │  │          MtdLibrary.pdb
│  │  │          VncClientControlCommon.dll
│  │  │          VncClientControlCommonLib.dll
│  │  │
│  │  ├─ErrorHandle
│  │  │      AlarmState.cs
│  │  │      ErrMsg.cs
│  │  │      ErrMsg.resx
│  │  │      ErrorTable.cs
│  │  │
│  │  ├─iconResource
│  │  │      .nomedia
│  │  │      Basic-Lock-icon32.png
│  │  │      Basic-Unlock-icon32.png
│  │  │      Home-icon32.png
│  │  │      Media-Controls-Force-Play-icon48.png
│  │  │      Media-Controls-Pause-icon48.png
│  │  │      Media-Controls-Play-icon48.png
│  │  │      Media-Controls-Stop-icon48.png
│  │  │      MTD Logo s1.png
│  │  │      share.png
│  │  │
│  │  ├─MachineLamp
│  │  │      MachineLamp.cs
│  │  │
│  │  ├─Microsoft.VisualStudio.HostingProcess.Utilities.pdb
│  │  │  └─E818BB6BDD1D41909BB8B10668580DF91
│  │  │          download.error
│  │  │
│  │  ├─Microsoft.VisualStudio.HostingProcess.Utilities.Sync.pdb
│  │  │  └─308547E22C0645C6B63803BB42809D711
│  │  │          download.error
│  │  │
│  │  ├─obj
│  │  │  ├─Debug
│  │  │  │  │  .NETFramework,Version=v4.5.2.AssemblyAttributes.cs
│  │  │  │  │  .NETFramework,Version=v4.7.2.AssemblyAttributes.cs
│  │  │  │  │  MtdFramework.csproj.CopyComplete
│  │  │  │  │  MtdFramework.csproj.FileListAbsolute.txt
│  │  │  │  │  MtdFramework.dll
│  │  │  │  │  MtdFramework.ErrMsg.resources
│  │  │  │  │  MtdFramework.MtdFormBase.resources
│  │  │  │  │  MtdFramework.pdb
│  │  │  │  │  MtdFramework.Properties.Resources.resources
│  │  │  │  │
│  │  │  │  └─TempPE
│  │  │  │          Properties.Resources.Designer.cs.dll
│  │  │  │
│  │  │  ├─Release
│  │  │  │  │  MtdFramework.csproj.FileListAbsolute.txt
│  │  │  │  │  MtdFramework.dll
│  │  │  │  │  MtdFramework.ErrMsg.resources
│  │  │  │  │  MtdFramework.MtdFormBase.resources
│  │  │  │  │  MtdFramework.pdb
│  │  │  │  │  MtdFramework.Properties.Resources.resources
│  │  │  │  │
│  │  │  │  └─TempPE
│  │  │  │          Properties.Resources.Designer.cs.dll
│  │  │  │
│  │  │  ├─VirtualIO
│  │  │  │  │  .NETFramework,Version=v4.5.2.AssemblyAttributes.cs
│  │  │  │  │  .NETFramework,Version=v4.7.2.AssemblyAttributes.cs
│  │  │  │  │  MtdFramework.csproj.FileListAbsolute.txt
│  │  │  │  │  MtdFramework.ErrMsg.resources
│  │  │  │  │  MtdFramework.MtdFormBase.resources
│  │  │  │  │  MtdFramework.Properties.Resources.resources
│  │  │  │  │
│  │  │  │  └─TempPE
│  │  │  │          Properties.Resources.Designer.cs.dll
│  │  │  │
│  │  │  └─x86
│  │  │      └─VirtualIO
│  │  │          │  build.force
│  │  │          │
│  │  │          └─TempPE
│  │  │                  Properties.Resources.Designer.cs.dll
│  │  │
│  │  ├─PhysicalButton
│  │  │      PhysicalButton.cs
│  │  │
│  │  ├─Properties
│  │  │      AssemblyInfo.cs
│  │  │      Resources.Designer.cs
│  │  │      Resources.resx
│  │  │      Settings.Designer.cs
│  │  │      Settings.settings
│  │  │
│  │  ├─System.Data.DataSetExtensions.pdb
│  │  │  └─829BCF4D794F4F9CB13F1DE6F37FCECC1
│  │  │          System.Data.DataSetExtensions.pdb
│  │  │
│  │  ├─System.EnterpriseServices.pdb
│  │  │  └─45F22BD4C6DF4455B1AA4609D37EB3621
│  │  │          System.EnterpriseServices.pdb
│  │  │
│  │  └─SystemStateCheck
│  │          SystemChcek.cs
│  │
│  ├─mtd-share-lib-mtdlibrary
│  │  │  app.config
│  │  │  ConfigBase.cs
│  │  │  Coordinates.cs
│  │  │  DateDayNight.cs
│  │  │  ErrorInfo.cs
│  │  │  ExceptionLog.cs
│  │  │  IniCommon.cs
│  │  │  InvokeAction.cs
│  │  │  MessageLog.cs
│  │  │  MtdLibrary.csproj
│  │  │  MtdLibrary.csproj.vspscc
│  │  │  TimeoutCnt.cs
│  │  │
│  │  ├─.vs
│  │  │  └─MtdLibrary
│  │  │      └─v15
│  │  │              .suo
│  │  │
│  │  ├─Athority
│  │  │      PassWordCheck.cs
│  │  │      PassWordCheck.designer.cs
│  │  │      PassWordCheck.resx
│  │  │
│  │  ├─AutoInitial
│  │  │      AutoInit.cs
│  │  │
│  │  ├─BasicForm
│  │  │      AuthorityForm.cs
│  │  │      AuthorityForm.Designer.cs
│  │  │      AuthorityForm.resx
│  │  │      InputBox.cs
│  │  │      InputBox.designer.cs
│  │  │      InputBox.resx
│  │  │      PasswordForm.cs
│  │  │      PasswordForm.Designer.cs
│  │  │      PasswordForm.resx
│  │  │
│  │  ├─bin
│  │  │  ├─Debug
│  │  │  │      AMS.Profile.dll
│  │  │  │      MtdLibrary.dll
│  │  │  │      MtdLibrary.dll.config
│  │  │  │      MtdLibrary.pdb
│  │  │  │
│  │  │  ├─Release
│  │  │  │      AMS.Profile.dll
│  │  │  │      MtdLibrary.dll
│  │  │  │      MtdLibrary.dll.config
│  │  │  │      MtdLibrary.pdb
│  │  │  │
│  │  │  └─VirtualIO
│  │  │          AMS.Profile.dll
│  │  │          MtdLibrary.dll
│  │  │          MtdLibrary.dll.config
│  │  │          MtdLibrary.pdb
│  │  │
│  │  ├─CPK
│  │  │      CalculationCPK_PPK.cs
│  │  │      CalculationCPK_UI.cs
│  │  │      CalculationCPK_UI.Designer.cs
│  │  │      CalculationCPK_UI.resx
│  │  │
│  │  ├─DataProcessing
│  │  │      CTcounter.cs
│  │  │      ProductNumberCounter.cs
│  │  │
│  │  ├─Judge
│  │  │      Judge.cs
│  │  │      ReadConditionsFile.cs
│  │  │
│  │  ├─Library
│  │  │      AMS.Profile.dll
│  │  │
│  │  ├─MathMethods
│  │  │      MathCalculation.cs
│  │  │
│  │  ├─Message
│  │  │      FloatingMessage.cs
│  │  │      FloatingMessage.resx
│  │  │
│  │  ├─MtdInterface
│  │  │      IDIO.cs
│  │  │      IRobot.cs
│  │  │
│  │  ├─obj
│  │  │  ├─Debug
│  │  │  │  │  .NETFramework,Version=v4.5.2.AssemblyAttributes.cs
│  │  │  │  │  .NETFramework,Version=v4.7.2.AssemblyAttributes.cs
│  │  │  │  │  Measurement.CalculationCPK_UI.resources
│  │  │  │  │  MtdLibrary.AuthorityForm.resources
│  │  │  │  │  MtdLibrary.csproj.CopyComplete
│  │  │  │  │  MtdLibrary.csproj.FileListAbsolute.txt
│  │  │  │  │  MtdLibrary.dll
│  │  │  │  │  MtdLibrary.FloatingMessage.resources
│  │  │  │  │  MtdLibrary.PassWordCheck.resources
│  │  │  │  │  MtdLibrary.PasswordForm.resources
│  │  │  │  │  MtdLibrary.pdb
│  │  │  │  │  MtdLibrary.Properties.Resources.resources
│  │  │  │  │
│  │  │  │  └─TempPE
│  │  │  │          Properties.Resources.Designer.cs.dll
│  │  │  │
│  │  │  ├─Release
│  │  │  │  │  Measurement.CalculationCPK_UI.resources
│  │  │  │  │  MtdLibrary.AuthorityForm.resources
│  │  │  │  │  MtdLibrary.csproj.FileListAbsolute.txt
│  │  │  │  │  MtdLibrary.dll
│  │  │  │  │  MtdLibrary.FloatingMessage.resources
│  │  │  │  │  MtdLibrary.PassWordCheck.resources
│  │  │  │  │  MtdLibrary.PasswordForm.resources
│  │  │  │  │  MtdLibrary.pdb
│  │  │  │  │  MtdLibrary.Properties.Resources.resources
│  │  │  │  │
│  │  │  │  └─TempPE
│  │  │  │          Properties.Resources.Designer.cs.dll
│  │  │  │
│  │  │  ├─VirtualIO
│  │  │  │  │  .NETFramework,Version=v4.5.2.AssemblyAttributes.cs
│  │  │  │  │  .NETFramework,Version=v4.7.2.AssemblyAttributes.cs
│  │  │  │  │  Measurement.CalculationCPK_UI.resources
│  │  │  │  │  MtdLibrary.AuthorityForm.resources
│  │  │  │  │  MtdLibrary.csproj.CopyComplete
│  │  │  │  │  MtdLibrary.csproj.FileListAbsolute.txt
│  │  │  │  │  MtdLibrary.dll
│  │  │  │  │  MtdLibrary.FloatingMessage.resources
│  │  │  │  │  MtdLibrary.PassWordCheck.resources
│  │  │  │  │  MtdLibrary.PasswordForm.resources
│  │  │  │  │  MtdLibrary.pdb
│  │  │  │  │  MtdLibrary.Properties.Resources.resources
│  │  │  │  │
│  │  │  │  └─TempPE
│  │  │  │          Properties.Resources.Designer.cs.dll
│  │  │  │
│  │  │  └─x86
│  │  │      └─VirtualIO
│  │  │          └─TempPE
│  │  │                  Properties.Resources.Designer.cs.dll
│  │  │
│  │  └─Properties
│  │          AssemblyInfo.cs
│  │          Resources.Designer.cs
│  │          Resources.resx
│  │          Settings.Designer.cs
│  │          Settings.settings
│  │
│  ├─mtd-share-lib-mtdstatemachine
│  │  │  App.config
│  │  │  MtdStateMachine.csproj
│  │  │  MtdStateMachine.csproj.vspscc
│  │  │
│  │  ├─.vs
│  │  │  └─MtdStateMachine
│  │  │      └─v15
│  │  │              .suo
│  │  │
│  │  ├─Base
│  │  │      ThreadStateMachine.cs
│  │  │      ThreadStepRun.cs
│  │  │      ThreadStepRunUI.cs
│  │  │      ThreadStepRunUI.designer.cs
│  │  │      ThreadStepRunUI.resx
│  │  │
│  │  ├─bin
│  │  │  ├─Debug
│  │  │  │      AdvMotAPI.dll
│  │  │  │      AdvMotProject.dll
│  │  │  │      AdvMotProject.pdb
│  │  │  │      AMS.Profile.dll
│  │  │  │      Automation.BDaq.dll
│  │  │  │      Communication.dll
│  │  │  │      IoControl.dll
│  │  │  │      IoControl.dll.config
│  │  │  │      IoControl.pdb
│  │  │  │      Keyence.AutoID.SDK.dll
│  │  │  │      MtdComponent.dll
│  │  │  │      MtdComponent.pdb
│  │  │  │      MtdFramework.dll
│  │  │  │      MtdFramework.dll.config
│  │  │  │      MtdFramework.pdb
│  │  │  │      MtdLibrary.dll
│  │  │  │      MtdLibrary.dll.config
│  │  │  │      MtdLibrary.pdb
│  │  │  │      MtdStateMachine.dll
│  │  │  │      MtdStateMachine.dll.config
│  │  │  │      MtdStateMachine.pdb
│  │  │  │      VncClientControlCommon.dll
│  │  │  │      VncClientControlCommonLib.dll
│  │  │  │
│  │  │  └─Release
│  │  │          AMS.Profile.dll
│  │  │          Automation.BDaq.dll
│  │  │          Communication.dll
│  │  │          IoControl.dll
│  │  │          IoControl.pdb
│  │  │          Keyence.AutoID.SDK.dll
│  │  │          MtdComponent.dll
│  │  │          MtdComponent.pdb
│  │  │          MtdFramework.dll
│  │  │          MtdFramework.pdb
│  │  │          MtdLibrary.dll
│  │  │          MtdLibrary.pdb
│  │  │          MtdStateMachine.dll
│  │  │          MtdStateMachine.dll.config
│  │  │          MtdStateMachine.pdb
│  │  │          VncClientControlCommon.dll
│  │  │          VncClientControlCommonLib.dll
│  │  │
│  │  ├─obj
│  │  │  ├─Debug
│  │  │  │  │  .NETFramework,Version=v4.5.2.AssemblyAttributes.cs
│  │  │  │  │  .NETFramework,Version=v4.7.2.AssemblyAttributes.cs
│  │  │  │  │  AutoProcess.ThreadStepRunUI.resources
│  │  │  │  │  MtdStateMachine.csproj.CopyComplete
│  │  │  │  │  MtdStateMachine.csproj.FileListAbsolute.txt
│  │  │  │  │  MtdStateMachine.dll
│  │  │  │  │  MtdStateMachine.pdb
│  │  │  │  │  MtdStateMachine.Properties.Resources.resources
│  │  │  │  │
│  │  │  │  └─TempPE
│  │  │  │          Properties.Resources.Designer.cs.dll
│  │  │  │
│  │  │  ├─Release
│  │  │  │      AutoProcess.ThreadStepRunUI.resources
│  │  │  │      MtdStateMachine.csproj.FileListAbsolute.txt
│  │  │  │      MtdStateMachine.dll
│  │  │  │      MtdStateMachine.pdb
│  │  │  │      MtdStateMachine.Properties.Resources.resources
│  │  │  │
│  │  │  ├─VirtualIO
│  │  │  │      .NETFramework,Version=v4.5.2.AssemblyAttributes.cs
│  │  │  │      .NETFramework,Version=v4.7.2.AssemblyAttributes.cs
│  │  │  │      AutoProcess.ThreadStepRunUI.resources
│  │  │  │      MtdStateMachine.csproj.FileListAbsolute.txt
│  │  │  │      MtdStateMachine.Properties.Resources.resources
│  │  │  │
│  │  │  └─x86
│  │  │      └─VirtualIO
│  │  │              build.force
│  │  │
│  │  └─Properties
│  │          AssemblyInfo.cs
│  │          Resources.Designer.cs
│  │          Resources.resx
│  │          Settings.Designer.cs
│  │          Settings.settings
│  │
│  ├─mtd-share-lib-robotuilibrary
│  │  ├─EpsonRCCode
│  │  │      Main.prg
│  │  │
│  │  └─RobotUiLibrary
│  │      ├─.vs
│  │      │  └─RobotUiLibrary
│  │      │      └─v14
│  │      │              .suo
│  │      │
│  │      ├─RobotUiLibrary
│  │      │  │  AMS.Profile.dll
│  │      │  │  EpsonRobot.cs
│  │      │  │  NachiRobot.cs
│  │      │  │  packages.config
│  │      │  │  RobotPositionAdjusterUI.cs
│  │      │  │  RobotPositionAdjusterUI.Designer.cs
│  │      │  │  RobotPositionAdjusterUI.resx
│  │      │  │  RobotPositionTuner.cs
│  │      │  │  RobotPositionTunerUI.cs
│  │      │  │  RobotPositionTunerUI.Designer.cs
│  │      │  │  RobotPositionTunerUI.resx
│  │      │  │  RobotUIControl.cs
│  │      │  │  RobotUIControl.Designer.cs
│  │      │  │  RobotUIControl.resx
│  │      │  │  RobotUiLibrary.csproj
│  │      │  │  RobotUiLibrary.csproj.vspscc
│  │      │  │  TcpIPCommunication.cs
│  │      │  │
│  │      │  ├─AutoInital
│  │      │  │      AutoInitailRobot.cs
│  │      │  │
│  │      │  ├─AutoInitial
│  │      │  │      AutoInitialRobot.cs
│  │      │  │
│  │      │  ├─bin
│  │      │  │  ├─Debug
│  │      │  │  │      AMS.Profile.dll
│  │      │  │  │      MathNet.Numerics.dll
│  │      │  │  │      MtdLibrary.dll
│  │      │  │  │      MtdLibrary.dll.config
│  │      │  │  │      MtdLibrary.pdb
│  │      │  │  │      RobotMath.dll
│  │      │  │  │      RobotMath.pdb
│  │      │  │  │      RobotUiLibrary.dll
│  │      │  │  │      RobotUiLibrary.pdb
│  │      │  │  │
│  │      │  │  ├─Release
│  │      │  │  │      AMS.Profile.dll
│  │      │  │  │      MtdLibrary.dll
│  │      │  │  │      MtdLibrary.pdb
│  │      │  │  │      RobotUiLibrary.dll
│  │      │  │  │      RobotUiLibrary.pdb
│  │      │  │  │
│  │      │  │  ├─VirtualIO
│  │      │  │  │      AMS.Profile.dll
│  │      │  │  │      MathNet.Numerics.dll
│  │      │  │  │      MtdLibrary.dll
│  │      │  │  │      MtdLibrary.dll.config
│  │      │  │  │      MtdLibrary.pdb
│  │      │  │  │      RobotMath.dll
│  │      │  │  │      RobotMath.pdb
│  │      │  │  │      RobotUiLibrary.dll
│  │      │  │  │      RobotUiLibrary.pdb
│  │      │  │  │
│  │      │  │  └─x86
│  │      │  │      ├─Debug
│  │      │  │      │      AMS.Profile.dll
│  │      │  │      │      MtdLibrary.dll
│  │      │  │      │      MtdLibrary.pdb
│  │      │  │      │      RobotUiLibrary.dll
│  │      │  │      │      RobotUiLibrary.pdb
│  │      │  │      │
│  │      │  │      └─VirtualIO
│  │      │  │              AMS.Profile.dll
│  │      │  │              MtdLibrary.dll
│  │      │  │              MtdLibrary.pdb
│  │      │  │              RobotUiLibrary.dll
│  │      │  │              RobotUiLibrary.pdb
│  │      │  │
│  │      │  ├─FTP
│  │      │  │      FtpExtension.cs
│  │      │  │      FtpWebRequest.cs
│  │      │  │
│  │      │  ├─obj
│  │      │  │  ├─Debug
│  │      │  │  │  │  .NETFramework,Version=v4.5.2.AssemblyAttributes.cs
│  │      │  │  │  │  .NETFramework,Version=v4.7.2.AssemblyAttributes.cs
│  │      │  │  │  │  EpsonRobotClass.RobotPositionTunerUI.resources
│  │      │  │  │  │  RobotUiLibrary.csproj.CopyComplete
│  │      │  │  │  │  RobotUiLibrary.csproj.FileListAbsolute.txt
│  │      │  │  │  │  RobotUiLibrary.dll
│  │      │  │  │  │  RobotUiLibrary.pdb
│  │      │  │  │  │  RobotUiLibrary.RobotPositionAdjusterUI.resources
│  │      │  │  │  │  RobotUiLibrary.RobotUiControl.resources
│  │      │  │  │  │
│  │      │  │  │  └─TempPE
│  │      │  │  ├─Release
│  │      │  │  │      EpsonRobotClass.RobotPositionTunerUI.resources
│  │      │  │  │      RobotUiLibrary.csproj.FileListAbsolute.txt
│  │      │  │  │      RobotUiLibrary.dll
│  │      │  │  │      RobotUiLibrary.pdb
│  │      │  │  │      RobotUiLibrary.RobotPositionAdjusterUI.resources
│  │      │  │  │      RobotUiLibrary.RobotUiControl.resources
│  │      │  │  │
│  │      │  │  ├─VirtualIO
│  │      │  │  │      .NETFramework,Version=v4.5.2.AssemblyAttributes.cs
│  │      │  │  │      .NETFramework,Version=v4.7.2.AssemblyAttributes.cs
│  │      │  │  │      EpsonRobotClass.RobotPositionTunerUI.resources
│  │      │  │  │      RobotUiLibrary.csproj.CopyComplete
│  │      │  │  │      RobotUiLibrary.csproj.FileListAbsolute.txt
│  │      │  │  │      RobotUiLibrary.dll
│  │      │  │  │      RobotUiLibrary.pdb
│  │      │  │  │      RobotUiLibrary.RobotPositionAdjusterUI.resources
│  │      │  │  │      RobotUiLibrary.RobotUiControl.resources
│  │      │  │  │
│  │      │  │  └─x86
│  │      │  │      ├─Debug
│  │      │  │      │      EpsonRobotClass.RobotPositionTunerUI.resources
│  │      │  │      │      RobotUiLibrary.csproj.FileListAbsolute.txt
│  │      │  │      │      RobotUiLibrary.dll
│  │      │  │      │      RobotUiLibrary.pdb
│  │      │  │      │      RobotUiLibrary.RobotPositionAdjusterUI.resources
│  │      │  │      │      RobotUiLibrary.RobotUiControl.resources
│  │      │  │      │
│  │      │  │      └─VirtualIO
│  │      │  │              build.force
│  │      │  │              EpsonRobotClass.RobotPositionTunerUI.resources
│  │      │  │              RobotUiLibrary.csproj.FileListAbsolute.txt
│  │      │  │              RobotUiLibrary.dll
│  │      │  │              RobotUiLibrary.pdb
│  │      │  │              RobotUiLibrary.RobotPositionAdjusterUI.resources
│  │      │  │              RobotUiLibrary.RobotUiControl.resources
│  │      │  │
│  │      │  ├─Properties
│  │      │  │      AssemblyInfo.cs
│  │      │  │
│  │      │  └─RoutePlanner
│  │      │          PointNodeCreator.cs
│  │      │          RobotPathManager.cs
│  │      │          RoutePlanner.cs
│  │      │
│  │      └─RobotUITest
│  │          │  App.config
│  │          │  Program.cs
│  │          │  RobotPathCreator.cs
│  │          │  RobotUITest.csproj
│  │          │  RobotUI_Example.cs
│  │          │  RobotUI_Example.Designer.cs
│  │          │  RobotUI_Example.resx
│  │          │
│  │          ├─bin
│  │          │  └─Debug
│  │          │          AMS.Profile.dll
│  │          │          MtdLibrary.dll
│  │          │          MtdLibrary.dll.config
│  │          │          MtdLibrary.pdb
│  │          │          RobotUiLibrary.dll
│  │          │          RobotUiLibrary.pdb
│  │          │          RobotUITest.exe
│  │          │          RobotUITest.exe.config
│  │          │          RobotUITest.pdb
│  │          │
│  │          ├─obj
│  │          │  └─Debug
│  │          │          build.force
│  │          │          RobotUITest.csproj.FileListAbsolute.txt
│  │          │          RobotUITest.exe
│  │          │          RobotUITest.Form1.resources
│  │          │          RobotUITest.pdb
│  │          │          RobotUITest.Properties.Resources.resources
│  │          │
│  │          └─Properties
│  │                  AssemblyInfo.cs
│  │                  Resources.Designer.cs
│  │                  Resources.resx
│  │                  Settings.Designer.cs
│  │                  Settings.settings
│  │
│  └─RobotMath
│      │  BasicAlgorithm.cs
│      │  DistanceReference.cs
│      │  ImagePos.cs
│      │  packages.config
│      │  RobotMath.csproj
│      │  RobotMath.csproj.vspscc
│      │  RobotMotionMath.cs
│      │  RobotPositionBase.cs
│      │  Vector2.cs
│      │  Vector3.cs
│      │
│      ├─bin
│      │  └─Debug
│      │          MathNet.Numerics.dll
│      │          RobotMath.dll
│      │          RobotMath.pdb
│      │
│      ├─obj
│      │  ├─Debug
│      │  │  │  .NETFramework,Version=v4.5.2.AssemblyAttributes.cs
│      │  │  │  .NETFramework,Version=v4.7.2.AssemblyAttributes.cs
│      │  │  │  RobotMath.csproj.FileListAbsolute.txt
│      │  │  │  RobotMath.dll
│      │  │  │  RobotMath.pdb
│      │  │  │
│      │  │  └─TempPE
│      │  └─Release
│      └─Properties
│              AssemblyInfo.cs
│
└─TY_AXM25_DOE
    │  App.config
    │  AXM25Machine.cs
    │  Program.cs
    │  TY_AXM25Form.cs
    │  TY_AXM25Form.Designer.cs
    │  TY_AXM25Form.resx
    │  TY_AXM25_DOE.csproj
    │
    ├─AutoProcess
    │  │  ThreadCommunicationControl.cs
    │  │  ThreadCommunicationControl.Designer.cs
    │  │  ThreadCommunicationControl.resx
    │  │  ThreadCommunicationVar.cs
    │  │
    │  └─StateMachine
    │          StateMachine_Robot.cs
    │
    ├─bin
    │  └─Debug
    │      │  AdvMotAPI.dll
    │      │  AdvMotProject.dll
    │      │  AdvMotProject.pdb
    │      │  AMS.Profile.dll
    │      │  Automation.BDaq.dll
    │      │  Basler.Pylon.dll
    │      │  Communication.dll
    │      │  ErrorTable.csv
    │      │  IoControl.dll
    │      │  IoControl.dll.config
    │      │  IoControl.pdb
    │      │  Keyence.AutoID.SDK.dll
    │      │  libzbar-cil.dll
    │      │  MathNet.Numerics.dll
    │      │  MtdAlignment.dll
    │      │  MtdAlignment.dll.config
    │      │  MtdAlignment.pdb
    │      │  MtdComponent.dll
    │      │  MtdComponent.pdb
    │      │  MtdCV.dll
    │      │  MtdCV.dll.config
    │      │  MtdCV.pdb
    │      │  MtdFramework.dll
    │      │  MtdFramework.dll.config
    │      │  MtdFramework.pdb
    │      │  MtdLibrary.dll
    │      │  MtdLibrary.dll.config
    │      │  MtdLibrary.pdb
    │      │  MtdStateMachine.dll
    │      │  MtdStateMachine.dll.config
    │      │  MtdStateMachine.pdb
    │      │  MvCameraControl.Net.dll
    │      │  NationalInstruments.Common.dll
    │      │  NationalInstruments.Vision.Common.dll
    │      │  NationalInstruments.Vision.dll
    │      │  PylonC.NET.dll
    │      │  PylonC.NETSupportLibrary.dll
    │      │  RobotMath.dll
    │      │  RobotMath.pdb
    │      │  RobotUiLibrary.dll
    │      │  RobotUiLibrary.pdb
    │      │  TY_AXM25_DOE.exe
    │      │  TY_AXM25_DOE.exe.config
    │      │  TY_AXM25_DOE.pdb
    │      │  TY_AXM25_DOE.vshost.exe
    │      │  TY_AXM25_DOE.vshost.exe.config
    │      │  TY_AXM25_DOE.vshost.exe.manifest
    │      │  VncClientControlCommon.dll
    │      │  VncClientControlCommonLib.dll
    │      │
    │      ├─en-US
    │      │      MtdComponent.resources.dll
    │      │      MtdCV.resources.dll
    │      │      MtdFramework.resources.dll
    │      │      MtdStateMachine.resources.dll
    │      │      RobotUiLibrary.resources.dll
    │      │      TY_AXM25_DOE.resources.dll
    │      │
    │      ├─RawData
    │      │  ├─BigDataTestLog
    │      │  │      2025-10-09_16-09-53-14.log
    │      │  │      2025-10-09_16-09-59-74.log
    │      │  │      2025-10-09_16-11-23-19.log
    │      │  │      2025-10-09_16-11-29-45.log
    │      │  │
    │      │  ├─Log
    │      │  │  └─2025-10
    │      │  ├─TestLog
    │      │  │      2025-10-09_16-09-53-14.log
    │      │  │      2025-10-09_16-09-59-74.log
    │      │  │      2025-10-09_16-11-23-19.log
    │      │  │      2025-10-09_16-11-29-45.log
    │      │  │
    │      │  └─TestResult
    │      └─zh-TW
    │              MtdComponent.resources.dll
    │              MtdCV.resources.dll
    │              MtdFramework.resources.dll
    │              MtdStateMachine.resources.dll
    │              RobotUiLibrary.resources.dll
    │              TY_AXM25_DOE.resources.dll
    │
    ├─IO
    │      MachineComponent.cs
    │
    ├─MachineConfig
    │      MachineConfig.cs
    │
    ├─obj
    │  ├─Debug
    │  │  │  .NETFramework,Version=v4.7.2.AssemblyAttributes.cs
    │  │  │  AutoProcess.ThreadCommunicationControl.resources
    │  │  │  TY_AXM25_DOE.csproj.CopyComplete
    │  │  │  TY_AXM25_DOE.csproj.FileListAbsolute.txt
    │  │  │  TY_AXM25_DOE.csproj.TY_AXM25_DOE.exe.config
    │  │  │  TY_AXM25_DOE.exe
    │  │  │  TY_AXM25_DOE.exe.config
    │  │  │  TY_AXM25_DOE.pdb
    │  │  │  TY_AXM25_DOE.Properties.Resources.resources
    │  │  │  TY_AXM25_DOE.Resources.Language.TY_AXM25Form.en-US.resources
    │  │  │  TY_AXM25_DOE.Resources.Language.TY_AXM25Form.zh-TW.resources
    │  │  │  TY_AXM25_DOE.TY_AXM25Form.resources
    │  │  │
    │  │  ├─en-US
    │  │  │      TY_AXM25_DOE.resources.dll
    │  │  │
    │  │  ├─TempPE
    │  │  │      Resources.Language.TY_AXM25Form.Designer.cs.dll
    │  │  │
    │  │  └─zh-TW
    │  │          TY_AXM25_DOE.resources.dll
    │  │
    │  └─Release
    │          .NETFramework,Version=v4.7.2.AssemblyAttributes.cs
    │          build.force
    │
    ├─Properties
    │      AssemblyInfo.cs
    │      Resources.Designer.cs
    │      Resources.resx
    │      Settings.Designer.cs
    │      Settings.settings
    │
    └─Resources
        └─Language
                TY_AXM25Form.zh-TW.resx

```

有哪些是「就算刪掉也不會影響專案建置與執行」的?我在Windows的powershell在當前目錄，有什麼指令可以透過正規表示法迅速有效的刪掉他們?
