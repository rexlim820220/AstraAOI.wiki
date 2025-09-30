### SharedLibraries Project Structure

This is the restructured directory for the SharedLibraries project, designed to simplify the original robot toolkit library, improve SOLID compliance, unify naming conventions, and support NuGet packaging. The structure is organized into six main sub-projects: Core, Hardware, Motion, Vision, Robot, and Framework.

```
SharedLibraries/
│
├── Core/
│   ├── Core.csproj
│   ├── Data/
│   │   ├── BasicDataStructures.cs           # Core data types (e.g., Point, Coordinates)
│   │   ├── ErrorInfo.cs                    # Error data structures
│   │   ├── HardwareData.cs                 # Hardware-specific data (e.g., IOData, MotorPoint)
│   │   └── MqttData.cs                     # MQTT communication data formats
│   ├── Math/
│   │   ├── Vector2.cs                      # 2D vector calculations
│   │   ├── Vector3.cs                      # 3D vector calculations
│   │   └── RobotMotionMath.cs              # Robot-specific math utilities
│   ├── Tools/
│   │   ├── JsonExtensions.cs               # JSON serialization utilities
│   │   ├── XmlExtensions.cs                # XML processing utilities
│   │   ├── TcpSocket.cs                    # TCP communication utilities
│   │   └── MqttClient.cs                   # MQTT communication utilities
│   ├── Properties/
│   │   └── AssemblyInfo.cs
│   ├── docs/
│   │   └── Core.md                         # Documentation for Core module
│   └── tests/
│       └── Core.Tests.csproj               # Unit tests for Core
│
├── Hardware/
│   ├── Hardware.csproj
│   ├── IO/
│   │   ├── Interfaces/
│   │   │   ├── IIOControl.cs               # Interface for I/O operations
│   │   │   └── IIOCard.cs                  # Interface for I/O hardware
│   │   ├── IOControl.cs                    # I/O control logic
│   │   ├── RealIOCard.cs                   # Real I/O hardware implementation
│   │   └── VirtualIOCard.cs                # Virtual I/O for testing
│   ├── Cylinder/
│   │   ├── Interfaces/
│   │   │   └── ICylinderControl.cs         # Interface for cylinder control
│   │   ├── CylinderControl.cs              # Cylinder logic (e.g., 2In2Out)
│   │   └── CylinderFactory.cs              # Factory for creating cylinders
│   ├── Gripper/
│   │   ├── Interfaces/
│   │   │   ├── IGripperControl.cs          # Interface for gripper control
│   │   │   └── IGripperModbus.cs           # Interface for Modbus-based grippers
│   │   ├── GripperControl.cs               # Gripper logic
│   │   └── GripperFactory.cs               # Factory for creating grippers
│   ├── Sensor/
│   │   ├── Interfaces/
│   │   │   └── ISensorControl.cs           # Interface for sensors
│   │   ├── PressureSensor.cs               # Pressure sensor logic
│   │   └── SafetySensor.cs                 # Safety sensor logic
│   ├── Properties/
│   │   └── AssemblyInfo.cs
│   ├── docs/
│   │   └── Hardware.md                     # Documentation for Hardware module
│   └── tests/
│       └── Hardware.Tests.csproj           # Unit tests for Hardware
│
├── Motion/
│   ├── Motion.csproj
│   ├── Interfaces/
│   │   ├── IMotionControl.cs               # Interface for motion control
│   │   ├── IMotionCard.cs                  # Interface for motion cards
│   │   └── IMotionTable.cs                 # Interface for motion tables
│   ├── Motor/
│   │   ├── MotorControl.cs                 # Motor control logic
│   │   ├── MotorFactory.cs                 # Factory for motors
│   │   ├── AdvantechCard.cs                # Advantech motion card
│   │   └── VirtualCard.cs                  # Virtual motion card
│   ├── MotionTable/
│   │   ├── MotionTableControl.cs           # Motion table logic
│   │   └── MotionTableFactory.cs           # Factory for motion tables
│   ├── Properties/
│   │   └── AssemblyInfo.cs
│   ├── docs/
│   │   └── Motion.md                       # Documentation for Motion module
│   └── tests/
│       └── Motion.Tests.csproj             # Unit tests for Motion
│
├── Vision/
│   ├── Vision.csproj
│   ├── Camera/
│   │   ├── Interfaces/
│   │   │   └── ICamera.cs                  # Interface for camera operations
│   │   ├── HikCamera.cs                    # Hikvision camera implementation
│   │   ├── PylonCamera.cs                  # Basler Pylon camera implementation
│   │   └── VirtualCamera.cs                # Virtual camera for testing
│   ├── ImageProcessing/
│   │   ├── BasicImageProcess.cs            # Basic image processing (e.g., brightness, threshold)
│   │   ├── BarcodeReader.cs                # 1D/2D barcode processing
│   │   ├── EdgeDetection.cs                # Edge detection algorithms
│   │   ├── PatternMatching.cs              # Pattern matching algorithms
│   │   └── Calibration/
│   │       ├── HandEyeCalibration.cs       # Hand-eye calibration logic
│   │       └── CoordinateAlignment.cs      # Coordinate alignment logic
│   ├── Properties/
│   │   └── AssemblyInfo.cs
│   ├── docs/
│   │   └── Vision.md                       # Documentation for Vision module
│   └── tests/
│       └── Vision.Tests.csproj             # Unit tests for Vision
│
├── Robot/
│   ├── Robot.csproj
│   ├── Interfaces/
│   │   ├── IRobotControl.cs                # Interface for robot control
│   │   └── IRobotPath.cs                   # Interface for path planning
│   ├── RobotControl/
│   │   ├── EpsonRobot.cs                   # Epson robot implementation
│   │   ├── NachiRobot.cs                   # Nachi robot implementation
│   │   └── VirtualRobot.cs                 # Virtual robot for testing
│   ├── PathPlanning/
│   │   ├── RobotPathManager.cs             # Path planning logic
│   │   └── PointNodeCreator.cs             # Point-based path creation
│   ├── StateMachine/
│   │   ├── ThreadStateMachine.cs           # Thread-based state machine
│   │   └── ThreadStepRun.cs                # Step execution logic
│   ├── Properties/
│   │   └── AssemblyInfo.cs
│   ├── docs/
│   │   └── Robot.md                        # Documentation for Robot module
│   └── tests/
│       └── Robot.Tests.csproj              # Unit tests for Robot
│
├── Framework/
│   ├── Framework.csproj
│   ├── UI/
│   │   ├── BaseControls/
│   │   │   ├── MtdViewButton.cs            # UI button control
│   │   │   ├── MtdViewLabel.cs             # UI label control
│   │   │   └── MtdViewDataGridView.cs      # UI data grid control
│   │   ├── Forms/
│   │   │   ├── MtdFormBase.cs              # Base form for UI
│   │   │   ├── MtdOpForm.cs                # Operation form
│   │   │   └── Language.cs                 # Language support (en-US, zh-TW)
│   │   └── Resources/
│   │       ├── MtdFormBase.en-US.resx      # English resources
│   │       └── MtdFormBase.zh-TW.resx      # Chinese resources
│   ├── ErrorHandling/
│   │   ├── ErrorHandler.cs                 # Error handling logic
│   │   └── ErrorTable.cs                   # Error code definitions
│   ├── SystemState/
│   │   └── SystemCheck.cs                  # System state checking
│   ├── Properties/
│   │   └── AssemblyInfo.cs
│   ├── docs/
│   │   └── Framework.md                    # Documentation for Framework module
│   └── tests/
│       └── Framework.Tests.csproj          # Unit tests for Framework
│
├── docs/
│   ├── README.md                           # Project overview and setup guide
│   ├── GettingStarted.md                   # Guide for using the library
│   └── APIReference.md                    # API documentation
│
├── Directory.Packages.props                # Central package management
├── SharedLibraries.sln                     # Solution file
└── tests/
    └── Integration.Tests.csproj            # Integration tests for combined modules
```

Structure Overview

Core: Core data structures, math utilities, and communication tools (e.g., JSON, XML, MQTT, TCP).
Hardware: I/O, cylinder, gripper, and sensor control with interfaces for extensibility.
Motion: Motor and motion table control, supporting Advantech and virtual cards.
Vision: Camera control and image processing (barcode, edge detection, calibration).
Robot: Robot control (Epson, Nachi) and path planning with state machine support.
Framework: UI controls, forms, error handling, and system state management.
docs: Centralized documentation for each module and project-wide guides.
tests: Unit tests for each module and integration tests for cross-module functionality.

Key Changes

Merged Projects: Consolidated related projects (e.g., mtd-share-lib-motorcontrol, MtdMotionTableControl, MtdMotorControl into Motion).
Unified Naming: Fixed typos (e.g., Beightness → Brightness, Morthology → Morphology) and used PascalCase consistently.
SOLID Compliance: Introduced interfaces (e.g., ICamera, IGripperControl) to reduce coupling and improve extensibility.
Removed Redundancies: Eliminated backup projects (e.g., mtd-share-lib-robotuilibrary_BK), unused files (e.g., pingme.txt), and Python scripts (moved to separate repository if needed).
NuGet Support: Each sub-project is a NuGet package with dependencies defined in .csproj.
Documentation: Added docs folder for each module and project-wide guides.
Testing: Added unit test projects for each module and an integration test project.

NuGet Packaging
Each sub-project (e.g., Core, Hardware) is configured for NuGet packaging:

.csproj includes <Pack>true</Pack> and metadata (version, description).
Dependencies are managed via Directory.Packages.props for consistent versioning.

```
Example .csproj for Vision:<Project Sdk="Microsoft.NET.Sdk">
  <PropertyGroup>
    <TargetFramework>net8.0</TargetFramework>
    <GeneratePackageOnBuild>true</GeneratePackageOnBuild>
    <PackageId>SharedLibraries.Vision</PackageId>
    <Version>1.0.0</Version>
    <Description>Vision processing and camera control library.</Description>
  </PropertyGroup>
  <ItemGroup>
    <PackageReference Include="SharedLibraries.Core" Version="1.0.0" />
  </ItemGroup>
</Project>
```


Notes

Language Support: Retained en-US and zh-TW resources in Framework/Resources.
Third-Party Dependencies: External DLLs (e.g., AdvMotAPI.dll, Basler.Pylon.dll) are referenced as NuGet packages or included in a lib folder if proprietary.
Testing: Use xUnit for unit tests and a separate Integration.Tests project for end-to-end scenarios.

This structure is designed to be maintainable, extensible, and ready for NuGet distribution.

```
AdvMotProject\ErrorMsg.cs:12:        public static string GetErrorMessage(uint errorCode)
AdvMotProject\ErrorMsg.cs:15:            Boolean res = Motion.mAcm_GetErrorMessage(errorCode, ErrorMsg, 100);
mtd-share-lib-iocontrol\IOCard\DigitalTwinDiServer.cs:18:        private const string DEFAULT_ERRORCODE = "0";
mtd-share-lib-iocontrol\IOCard\DigitalTwinDiServer.cs:124:                             + DEFAULT_ERRORCODE;
mtd-share-lib-iocontrol\IOCard\IOCard.cs:30:        public ErrorCode ErrorCode;
mtd-share-lib-iocontrol\IOCard\IOCard.cs:31:        public IOCardErrorEventArgument(int cardIndex, ErrorCode errorCode) {
mtd-share-lib-iocontrol\IOCard\IOCard.cs:33:            ErrorCode = errorCode;
mtd-share-lib-iocontrol\IOCard\IOCard.cs:73:        protected void OnGotError(int cardIndex, ErrorCode errorCode) {
mtd-share-lib-iocontrol\IOCard\IOCard.cs:74:            IOCardGotError?.Invoke(this, new IOCardErrorEventArgument(cardIndex, errorCode));
mtd-share-lib-iocontrol\IOCard\IOCard.cs:88:                ErrorCode errorCode = ReadAllInputPort();
mtd-share-lib-iocontrol\IOCard\IOCard.cs:89:                if (errorCode.Equals(ErrorCode.Success))
mtd-share-lib-iocontrol\IOCard\IOCard.cs:99:                    OnGotError(cardIndex, errorCode);
mtd-share-lib-iocontrol\IOCard\IOCard.cs:112:        private ErrorCode ReadAllInputPort()
mtd-share-lib-iocontrol\IOCard\IOCard.cs:114:            ErrorCode result = ReadAllInputPort(DIValue);
mtd-share-lib-iocontrol\IOCard\IOCard.cs:167:            ErrorCode errorCode = WriteOutputBit(ioData.Port, ioData.Bit, state);
mtd-share-lib-iocontrol\IOCard\IOCard.cs:168:            if (!errorCode.Equals(ErrorCode.Success)) {
mtd-share-lib-iocontrol\IOCard\IOCard.cs:169:                OnGotError(cardIndex, errorCode);
mtd-share-lib-iocontrol\IOCard\IOCard.cs:173:        public abstract ErrorCode WriteOutputBit(byte port, int index, bool onoff);
mtd-share-lib-iocontrol\IOCard\IOCard.cs:174:        public abstract ErrorCode ReadOutputPort(byte port, out byte value);
mtd-share-lib-iocontrol\IOCard\IOCard.cs:175:        public abstract ErrorCode ReadOutputBit(byte port, int index, out bool onoff);
mtd-share-lib-iocontrol\IOCard\IOCard.cs:183:        public abstract ErrorCode ReadAllOutputPort(byte[] value);
mtd-share-lib-iocontrol\IOCard\IOCard.cs:184:        public abstract ErrorCode ReadAllInputPort(byte[] value);
mtd-share-lib-iocontrol\IOCard\IOCard.cs:185:        public abstract ErrorCode ReadInputPort(byte port, out byte value);
mtd-share-lib-iocontrol\IOCard\IOCard.cs:187:        public abstract ErrorCode ReadInputBit(byte port, int index, out bool onoff);
mtd-share-lib-iocontrol\IOCard\IOCard.cs:257:                ErrorCode errorCode_DI = ReadAllInputPort();
mtd-share-lib-iocontrol\IOCard\IOCard.cs:272:                ErrorCode errorCode_DO = ReadAllOutputPort(DOValue);
mtd-share-lib-iocontrol\IOCard\IOCard.cs:287:                    string msg =  DateTime.Now.ToString("yyyy-MM-dd HH:mm:ss.fff")  + "\t" +"Card#" + this.cardIndex + "\t" + "DI_State:" + errorCode_DI + "\t" + "DI_Value:" + DI_str + "\t" + "DO_State:" + errorCode_DO + "\t" + "DO_Value:" + DO_str +"\n\r";
mtd-share-lib-iocontrol\IOCard\IOCard_EtherCAT.cs:68:        public override Automation.BDaq.ErrorCode ReadAllInputPort(byte[] value)
mtd-share-lib-iocontrol\IOCard\IOCard_EtherCAT.cs:72:            if (res == (int)Automation.BDaq.ErrorCode.Success)
mtd-share-lib-iocontrol\IOCard\IOCard_EtherCAT.cs:73:                return Automation.BDaq.ErrorCode.Success;
mtd-share-lib-iocontrol\IOCard\IOCard_EtherCAT.cs:74:            return Automation.BDaq.ErrorCode.WarningIntrNotAvailable;
mtd-share-lib-iocontrol\IOCard\IOCard_EtherCAT.cs:84:        public override Automation.BDaq.ErrorCode ReadInputBit(byte port, int index, out bool onoff)
mtd-share-lib-iocontrol\IOCard\IOCard_EtherCAT.cs:89:            if (res == (uint)Automation.BDaq.ErrorCode.Success)
mtd-share-lib-iocontrol\IOCard\IOCard_EtherCAT.cs:90:                return Automation.BDaq.ErrorCode.Success;
mtd-share-lib-iocontrol\IOCard\IOCard_EtherCAT.cs:91:            return Automation.BDaq.ErrorCode.WarningIntrNotAvailable;
mtd-share-lib-iocontrol\IOCard\IOCard_EtherCAT.cs:94:        public override Automation.BDaq.ErrorCode ReadInputPort(byte port, out byte value)
mtd-share-lib-iocontrol\IOCard\IOCard_EtherCAT.cs:99:            if (res == (uint)Automation.BDaq.ErrorCode.Success)
mtd-share-lib-iocontrol\IOCard\IOCard_EtherCAT.cs:100:                return Automation.BDaq.ErrorCode.Success;
mtd-share-lib-iocontrol\IOCard\IOCard_EtherCAT.cs:101:            return Automation.BDaq.ErrorCode.WarningIntrNotAvailable;
mtd-share-lib-iocontrol\IOCard\IOCard_EtherCAT.cs:104:        public override Automation.BDaq.ErrorCode ReadAllOutputPort(byte[] value)
mtd-share-lib-iocontrol\IOCard\IOCard_EtherCAT.cs:108:            if (res == (int)Automation.BDaq.ErrorCode.Success)
mtd-share-lib-iocontrol\IOCard\IOCard_EtherCAT.cs:109:                return Automation.BDaq.ErrorCode.Success;
mtd-share-lib-iocontrol\IOCard\IOCard_EtherCAT.cs:110:            return Automation.BDaq.ErrorCode.WarningIntrNotAvailable;
mtd-share-lib-iocontrol\IOCard\IOCard_EtherCAT.cs:112:        public override Automation.BDaq.ErrorCode ReadOutputBit(byte port, int index, out bool onoff)
mtd-share-lib-iocontrol\IOCard\IOCard_EtherCAT.cs:117:            if (res == (int)Automation.BDaq.ErrorCode.Success)
mtd-share-lib-iocontrol\IOCard\IOCard_EtherCAT.cs:118:                return Automation.BDaq.ErrorCode.Success;
mtd-share-lib-iocontrol\IOCard\IOCard_EtherCAT.cs:119:            return Automation.BDaq.ErrorCode.WarningIntrNotAvailable;
mtd-share-lib-iocontrol\IOCard\IOCard_EtherCAT.cs:122:        public override Automation.BDaq.ErrorCode ReadOutputPort(byte port, out byte value)
mtd-share-lib-iocontrol\IOCard\IOCard_EtherCAT.cs:127:            if (res == (int)Automation.BDaq.ErrorCode.Success)
mtd-share-lib-iocontrol\IOCard\IOCard_EtherCAT.cs:128:                return Automation.BDaq.ErrorCode.Success;
mtd-share-lib-iocontrol\IOCard\IOCard_EtherCAT.cs:129:            return Automation.BDaq.ErrorCode.WarningIntrNotAvailable;
mtd-share-lib-iocontrol\IOCard\IOCard_EtherCAT.cs:132:        public override Automation.BDaq.ErrorCode WriteOutputBit(byte port, int index, bool onoff)
mtd-share-lib-iocontrol\IOCard\IOCard_EtherCAT.cs:139:            if (res == (uint)Automation.BDaq.ErrorCode.Success)
mtd-share-lib-iocontrol\IOCard\IOCard_EtherCAT.cs:140:                return Automation.BDaq.ErrorCode.Success;
mtd-share-lib-iocontrol\IOCard\IOCard_EtherCAT.cs:141:            return Automation.BDaq.ErrorCode.WarningIntrNotAvailable;
mtd-share-lib-iocontrol\IOCard\IOCard_EtherCAT.cs:180:                    if (Result != (uint)Advantech.Motion.ErrorCode.SUCCESS)
mtd-share-lib-iocontrol\IOCard\IOCard_EtherCAT.cs:201:                    if (Result != (uint)Advantech.Motion.ErrorCode.SUCCESS)
mtd-share-lib-iocontrol\IOCard\IOCard_EtherCAT.cs:211:                if (Result != (uint)Advantech.Motion.ErrorCode.SUCCESS)
mtd-share-lib-iocontrol\IOCard\IOCard_EtherCAT.cs:228:            if (Result != (int)Advantech.Motion.ErrorCode.SUCCESS)
mtd-share-lib-iocontrol\IOCard\RealIOCard.cs:79:        public ErrorCode WriteOutputPort(byte port, byte value) {
mtd-share-lib-iocontrol\IOCard\RealIOCard.cs:83:        public override ErrorCode WriteOutputBit(byte port, int index, bool onoff) {
mtd-share-lib-iocontrol\IOCard\RealIOCard.cs:88:            ErrorCode errCode = daqDO.Write(port, value);
mtd-share-lib-iocontrol\IOCard\RealIOCard.cs:93:        public override ErrorCode ReadOutputPort(byte port, out byte value) {
mtd-share-lib-iocontrol\IOCard\RealIOCard.cs:97:        public override ErrorCode ReadOutputBit(byte port, int index, out bool onoff) {
mtd-share-lib-iocontrol\IOCard\RealIOCard.cs:99:            ErrorCode errorCode = daqDO.Read(port, out value);
mtd-share-lib-iocontrol\IOCard\RealIOCard.cs:101:            return errorCode;
mtd-share-lib-iocontrol\IOCard\RealIOCard.cs:112:        public override ErrorCode ReadAllInputPort(byte[] value) {
mtd-share-lib-iocontrol\IOCard\RealIOCard.cs:116:        public override ErrorCode ReadAllOutputPort(byte[] value)
mtd-share-lib-iocontrol\IOCard\RealIOCard.cs:121:        public override ErrorCode ReadInputPort(byte port, out byte value) {
mtd-share-lib-iocontrol\IOCard\RealIOCard.cs:125:        public override ErrorCode ReadInputBit(byte port, int index, out bool onoff) {
mtd-share-lib-iocontrol\IOCard\RealIOCard.cs:127:            ErrorCode error;
mtd-share-lib-iocontrol\IOCard\VirtualIOCard.cs:35:        public override ErrorCode WriteOutputBit(byte port, int index, bool onoff) {
mtd-share-lib-iocontrol\IOCard\VirtualIOCard.cs:36:            ErrorCode errCode = ErrorCode.Success;
mtd-share-lib-iocontrol\IOCard\VirtualIOCard.cs:46:        public override ErrorCode ReadOutputPort(byte port, out byte value) {
mtd-share-lib-iocontrol\IOCard\VirtualIOCard.cs:50:            return ErrorCode.Success;
mtd-share-lib-iocontrol\IOCard\VirtualIOCard.cs:57:        public override ErrorCode ReadOutputBit(byte port, int index, out bool onoff) {
mtd-share-lib-iocontrol\IOCard\VirtualIOCard.cs:59:            return ErrorCode.Success;
mtd-share-lib-iocontrol\IOCard\VirtualIOCard.cs:62:        public override ErrorCode ReadAllInputPort(byte[] value) {
mtd-share-lib-iocontrol\IOCard\VirtualIOCard.cs:64:            return ErrorCode.Success;
mtd-share-lib-iocontrol\IOCard\VirtualIOCard.cs:66:        public override ErrorCode ReadAllOutputPort(byte[] value)
mtd-share-lib-iocontrol\IOCard\VirtualIOCard.cs:69:            return ErrorCode.Success;
mtd-share-lib-iocontrol\IOCard\VirtualIOCard.cs:72:        public override ErrorCode ReadInputPort(byte port, out byte value) {
mtd-share-lib-iocontrol\IOCard\VirtualIOCard.cs:76:        public override ErrorCode ReadInputBit(byte port, int index, out bool onoff) {
mtd-share-lib-iocontrol\IOCardCollection.cs:17:        private void OnIOCardGotError(int cardIndex, ErrorCode errorCode) {
mtd-share-lib-iocontrol\IOCardCollection.cs:19:                IOCardGotError(this, new IOCardErrorEventArgument(cardIndex, errorCode));
mtd-share-lib-iocontrol\IOCardCollection.cs:54:            OnIOCardGotError(e.CardIndex, e.ErrorCode);
mtd-share-lib-motorcontrol\MotionCard.cs:59:                        } else if (result = errCode.Equals((uint)(uint)ErrorCode.SUCCESS)) {
mtd-share-lib-motorcontrol\MotionCard.cs:68:                        if (result = errCode.Equals((uint)ErrorCode.SUCCESS)) {
mtd-share-lib-motorcontrol\MotionCard.cs:77:                        if (result = errCode.Equals((uint)ErrorCode.SUCCESS)) {
mtd-share-lib-motorcontrol\MotionCard.cs:87:                            if (!(result = errCode.Equals((uint)ErrorCode.SUCCESS))) {
mtd-share-lib-motorcontrol\MotionCard.cs:130:            if (!(result = errCode.Equals((uint)ErrorCode.SUCCESS))) {
mtd-share-lib-motorcontrol\MotorControl.cs:121:            if (!(result = errCode.Equals((uint)ErrorCode.SUCCESS))) {
mtd-share-lib-motorcontrol\MotorControl.cs:131:            if (!(result = errCode.Equals((uint)ErrorCode.SUCCESS))) {
mtd-share-lib-motorcontrol\MotorControl.cs:235:            if (!(result = errCode.Equals((uint)ErrorCode.SUCCESS))) {
mtd-share-lib-motorcontrol\MotorControl.cs:245:            if (!(result = errCode.Equals((uint)ErrorCode.SUCCESS))) {
mtd-share-lib-motorcontrol\MotorControl.cs:268:                if (!(result = errCode.Equals((uint)ErrorCode.SUCCESS)))
mtd-share-lib-motorcontrol\MotorControl.cs:296:            if (!(result = errCode.Equals((uint)ErrorCode.SUCCESS))) {
mtd-share-lib-motorcontrol\MotorControl.cs:304:            return errCode.Equals((uint)ErrorCode.SUCCESS);
mtd-share-lib-motorcontrol\MotorControl.cs:312:            if (!(result = errCode.Equals((uint)ErrorCode.SUCCESS))) {
mtd-share-lib-motorcontrol\MotorControl.cs:330:            if (!(result = errCode.Equals((uint)ErrorCode.SUCCESS))) {
mtd-share-lib-motorcontrol\MotorControl.cs:358:            if (!(result = errCode.Equals((uint)ErrorCode.SUCCESS))) {
mtd-share-lib-motorcontrol\MotorControl.cs:369:            if (!(result = errCode.Equals((uint)ErrorCode.SUCCESS))) {
mtd-share-lib-motorcontrol\MotorControl.cs:401:            if (!(result = errCode.Equals((uint)ErrorCode.SUCCESS))) {
mtd-share-lib-motorcontrol\MotorControl.cs:438:            if (!(result = errCode.Equals((uint)ErrorCode.SUCCESS))) {
```