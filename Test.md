其實，我需要你調整一下Test裡面的專案架構。再參考了前輩給我的專案目錄後，我發現他的AdditionalForm(與Test同層級的資料夾)底下應該維持這樣的檔案即可:

```
PS D:\astra_aoi> tree /F
列出磁碟區 新增磁碟區 的資料夾 PATH
磁碟區序號為 9C13-CF64
D:.
│  .gitignore
│  .gitlab-ci.yml
│  AstraAOI.sln
│  global.json
│  README.md
│
└─AstraAOI
    │  AstraAOI.csproj
    │  Program.cs
    │
    ├─AutoProcessIntegration
    │      AutoProcessIntegration.csproj
    │      Class1.cs
    │
    ├─CameraControl
    │      BaslerAdapter.cs
    │      ICameraController.cs
    │
    ├─Classification
    │      Class1.cs
    │      Classification.csproj
    │
    ├─DefectDetection
    │      Class1.cs
    │      DefectDetection.csproj
    │
    ├─ImageProcessing
    │      Class1.cs
    │      ImageProcessing.csproj
    │
    ├─Logging
    │      Class1.cs
    │      Logging.csproj
    │
    ├─Resources
    │      Class1.cs
    │      Resources.csproj
    │
    └─Tests
        │  BaslerAdapterTests.cs
        │  TestProject.csproj
        │  Tests.csproj
        │  UnitTest1.cs
        │
        └─obj
                project.assets.json
                project.nuget.cache
                TestProject.csproj.nuget.dgspec.json
                TestProject.csproj.nuget.g.props
                TestProject.csproj.nuget.g.targets

PS D:\astra_aoi> cd ..
PS D:\> cd .\TY_AXM25_DOE\
PS D:\TY_AXM25_DOE> tree /F
列出磁碟區 新增磁碟區 的資料夾 PATH
磁碟區序號為 9C13-CF64
D:.
│  .gitignore
│  .gitlab-ci.yml
│  README.md
│  TY_AXM25_DOE.sln
│
├─.vs
│  │  slnx.sqlite
│  │
│  └─TY_AXM25_DOE
│      ├─v14
│      └─v16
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
    │          StateMachine_Clamp.cs
    │          StateMachine_Robot.cs
    │
    ├─bin
    │  ├─Debug
    │  │  │  AdvMotAPI.dll
    │  │  │  AdvMotProject.dll
    │  │  │  AdvMotProject.pdb
    │  │  │  AMS.Profile.dll
    │  │  │  Automation.BDaq.dll
    │  │  │  Basler.Pylon.dll
    │  │  │  Communication.dll
    │  │  │  IoControl.dll
    │  │  │  IoControl.dll.config
    │  │  │  IoControl.pdb
    │  │  │  Keyence.AutoID.SDK.dll
    │  │  │  libzbar-cil.dll
    │  │  │  MathNet.Numerics.dll
    │  │  │  MtdAlignment.dll
    │  │  │  MtdAlignment.dll.config
    │  │  │  MtdAlignment.pdb
    │  │  │  MtdComponent.dll
    │  │  │  MtdComponent.pdb
    │  │  │  MtdCV.dll
    │  │  │  MtdCV.dll.config
    │  │  │  MtdCV.pdb
    │  │  │  MtdFramework.dll
    │  │  │  MtdFramework.dll.config
    │  │  │  MtdFramework.pdb
    │  │  │  MtdLibrary.dll
    │  │  │  MtdLibrary.dll.config
    │  │  │  MtdLibrary.pdb
    │  │  │  MtdStateMachine.dll
    │  │  │  MtdStateMachine.dll.config
    │  │  │  MtdStateMachine.pdb
    │  │  │  MvCameraControl.Net.dll
    │  │  │  NationalInstruments.Common.dll
    │  │  │  NationalInstruments.Vision.Common.dll
    │  │  │  NationalInstruments.Vision.dll
    │  │  │  PylonC.NET.dll
    │  │  │  PylonC.NETSupportLibrary.dll
    │  │  │  RobotMath.dll
    │  │  │  RobotMath.pdb
    │  │  │  RobotUiLibrary.dll
    │  │  │  RobotUiLibrary.pdb
    │  │  │  TY_AXM25_DOE.exe
    │  │  │  TY_AXM25_DOE.exe.config
    │  │  │  TY_AXM25_DOE.pdb
    │  │  │  TY_AXM25_DOE.vshost.exe
    │  │  │  TY_AXM25_DOE.vshost.exe.config
    │  │  │  TY_AXM25_DOE.vshost.exe.manifest
    │  │  │  VncClientControlCommon.dll
    │  │  │  VncClientControlCommonLib.dll
    │  │  │
    │  │  ├─en-US
    │  │  │      MtdComponent.resources.dll
    │  │  │      MtdCV.resources.dll
    │  │  │      MtdFramework.resources.dll
    │  │  │      MtdStateMachine.resources.dll
    │  │  │      RobotUiLibrary.resources.dll
    │  │  │      TY_AXM25_DOE.resources.dll
    │  │  │
    │  │  ├─RawData
    │  │  │  ├─BigDataTestLog
    │  │  │  │      2025-09-03_15-23-25-66.log
    │  │  │  │      2025-09-03_15-26-33-29.log
    │  │  │  │      2025-09-03_15-31-33-52.log
    │  │  │  │      2025-09-03_15-41-45-07.log
    │  │  │  │      2025-09-03_15-42-24-81.log
    │  │  │  │      2025-09-03_15-45-02-46.log
    │  │  │  │      2025-09-03_15-47-30-01.log
    │  │  │  │      2025-09-03_15-48-58-34.log
    │  │  │  │      2025-09-03_15-49-06-32.log
    │  │  │  │      2025-09-03_15-50-55-94.log
    │  │  │  │      2025-09-03_15-51-33-53.log
    │  │  │  │      2025-09-03_15-57-43-67.log
    │  │  │  │      2025-09-03_15-58-12-90.log
    │  │  │  │      2025-09-03_15-58-20-80.log
    │  │  │  │      2025-09-03_15-58-48-34.log
    │  │  │  │      2025-09-03_15-58-59-24.log
    │  │  │  │      2025-09-03_15-59-07-03.log
    │  │  │  │      2025-09-03_16-00-02-11.log
    │  │  │  │      2025-09-03_16-10-36-31.log
    │  │  │  │      2025-09-03_16-16-26-69.log
    │  │  │  │      2025-09-04_11-50-52-04.log
    │  │  │  │      2025-09-04_11-51-00-89.log
    │  │  │  │      2025-09-04_11-51-04-02.log
    │  │  │  │      2025-09-04_11-51-11-04.log
    │  │  │  │      2025-09-04_11-51-26-83.log
    │  │  │  │      2025-09-04_16-30-37-31.log
    │  │  │  │      2025-09-04_16-30-52-53.log
    │  │  │  │      2025-09-05_10-39-21-14.log
    │  │  │  │      2025-09-05_10-39-40-96.log
    │  │  │  │      2025-09-05_10-40-43-14.log
    │  │  │  │      2025-09-05_11-45-17-36.log
    │  │  │  │      2025-09-05_11-45-54-63.log
    │  │  │  │      2025-09-05_11-46-02-20.log
    │  │  │  │
    │  │  │  ├─Log
    │  │  │  │  └─2024-12
    │  │  │  ├─TestLog
    │  │  │  │      2025-09-03_15-23-25-66.log
    │  │  │  │      2025-09-03_15-26-33-29.log
    │  │  │  │      2025-09-03_15-31-33-52.log
    │  │  │  │      2025-09-03_15-41-45-07.log
    │  │  │  │      2025-09-03_15-42-24-81.log
    │  │  │  │      2025-09-03_15-45-02-46.log
    │  │  │  │      2025-09-03_15-47-30-01.log
    │  │  │  │      2025-09-03_15-48-58-34.log
    │  │  │  │      2025-09-03_15-49-06-32.log
    │  │  │  │      2025-09-03_15-50-55-94.log
    │  │  │  │      2025-09-03_15-51-33-53.log
    │  │  │  │      2025-09-03_15-57-43-67.log
    │  │  │  │      2025-09-03_15-58-12-90.log
    │  │  │  │      2025-09-03_15-58-20-80.log
    │  │  │  │      2025-09-03_15-58-48-34.log
    │  │  │  │      2025-09-03_15-58-59-24.log
    │  │  │  │      2025-09-03_15-59-07-03.log
    │  │  │  │      2025-09-03_16-00-02-11.log
    │  │  │  │      2025-09-03_16-10-36-31.log
    │  │  │  │      2025-09-03_16-16-26-69.log
    │  │  │  │      2025-09-04_11-50-52-04.log
    │  │  │  │      2025-09-04_11-51-00-89.log
    │  │  │  │      2025-09-04_11-51-04-02.log
    │  │  │  │      2025-09-04_11-51-11-04.log
    │  │  │  │      2025-09-04_11-51-26-83.log
    │  │  │  │      2025-09-04_16-30-37-31.log
    │  │  │  │      2025-09-04_16-30-52-53.log
    │  │  │  │      2025-09-05_10-39-21-14.log
    │  │  │  │      2025-09-05_10-39-40-96.log
    │  │  │  │      2025-09-05_10-40-43-14.log
    │  │  │  │      2025-09-05_11-45-17-36.log
    │  │  │  │      2025-09-05_11-45-54-63.log
    │  │  │  │      2025-09-05_11-46-02-20.log
    │  │  │  │
    │  │  │  └─TestResult
    │  │  └─zh-TW
    │  │          MtdComponent.resources.dll
    │  │          MtdCV.resources.dll
    │  │          MtdFramework.resources.dll
    │  │          MtdStateMachine.resources.dll
    │  │          RobotUiLibrary.resources.dll
    │  │          TY_AXM25_DOE.resources.dll
    │  │
    │  └─Release
    ├─Connected Services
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
    │  │  │  DesignTimeResolveAssemblyReferences.cache
    │  │  │  DesignTimeResolveAssemblyReferencesInput.cache
    │  │  │  TemporaryGeneratedFile_036C0B5B-1481-4323-8D20-8F5ADCB23D92.cs
    │  │  │  TemporaryGeneratedFile_5937a670-0e60-4077-877b-f7221da3dda1.cs
    │  │  │  TemporaryGeneratedFile_E7A71F73-0F8D-4B9B-B56E-8E70B10BC5D3.cs
    │  │  │  TY_AXM25_DOE.csproj.AssemblyReference.cache
    │  │  │  TY_AXM25_DOE.csproj.CopyComplete
    │  │  │  TY_AXM25_DOE.csproj.CoreCompileInputs.cache
    │  │  │  TY_AXM25_DOE.csproj.FileListAbsolute.txt
    │  │  │  TY_AXM25_DOE.csproj.GenerateResource.cache
    │  │  │  TY_AXM25_DOE.csproj.TY_AXM25_DOE.exe.config
    │  │  │  TY_AXM25_DOE.csprojResolveAssemblyReference.cache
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
    │      │  .NETFramework,Version=v4.7.2.AssemblyAttributes.cs
    │      │  build.force
    │      │  DesignTimeResolveAssemblyReferencesInput.cache
    │      │  TY_AXM25_DOE.csproj.AssemblyReference.cache
    │      │
    │      └─TempPE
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