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



Notes

Language Support: Retained en-US and zh-TW resources in Framework/Resources.
Third-Party Dependencies: External DLLs (e.g., AdvMotAPI.dll, Basler.Pylon.dll) are referenced as NuGet packages or included in a lib folder if proprietary.
Testing: Use xUnit for unit tests and a separate Integration.Tests project for end-to-end scenarios.

This structure is designed to be maintainable, extensible, and ready for NuGet distribution.