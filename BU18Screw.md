```
# BU18Screw Robotic Arm Control Project

## Overview
This project is a C# application designed to control a robotic arm for a screw machine assembly process. It integrates with external hardware signals and components to automate screw feeding, positioning, and fastening. Key features include:

- **Input Signals (DI)**: From screw feeder machine, assembly machine, and electric screwdriver controller.
- **Output Signals (DO)**: To assembly machine and electric screwdriver control.
- **Hardware Integration**: Supports screw nozzle (Nozzle), vision alignment for positioning, state machines for process control, and various third-party libraries for motion control, image processing, and communication.
- **Product Variants**: Configurable for different products like CARLO, CARLO-NEXT, ELLINGTON-S, and FRONTIER, with specific alignment and image processing parameters.

The project uses Windows Forms for the UI, integrates with Epson robots, vision systems (e.g., National Instruments Vision, OpenCV), Modbus for hardware communication, MQTT for data exchange, and custom libraries for state management and hardware abstraction.

## Requirements
- **.NET Framework**: 4.7.2 or higher.
- **Development Environment**: Visual Studio 2019 or later.
- **Hardware Dependencies**:
  - Epson Robot (or compatible) for arm control.
  - Cameras (e.g., Basler, Hikvision) for vision alignment.
  - IO Cards (e.g., Advantech) for DI/DO signals.
  - Electric screwdriver and feeder machines with RS232/Modbus support.
  - Screw nozzle hardware.
- **Third-Party Libraries** (via NuGet or included DLLs):
  - MathNet.Numerics
  - MQTTnet
  - Newtonsoft.Json
  - NModbus4
  - OpenCvSharp4
  - ScottPlot (for plotting in UI)
  - SkiaSharp (for graphics)
  - And custom DLLs like AdvMotAPI, MtdCV, MtdFramework, etc. (included in bin/Debug).

## Installation
1. Clone the repository:
   ```
   git clone <repository-url>
   ```
2. Open the solution (`BU18Screw.sln`) in Visual Studio.
3. Restore NuGet packages: Right-click the solution > Restore NuGet Packages.
4. Build the solution: Build > Build Solution.
5. Configure hardware settings in `BU18Screw_Para/Para/config.ini` and product-specific INI files.
6. Run the application from `bin/Debug/BU18Screw.exe`.

## Usage
- **Main Interface**: Launch `ScrewForm.cs` which provides controls for machine operation, product selection, and monitoring.
- **Product Selection**: Use `FormSelectProductType` to choose variants (e.g., CARLO, FRONTIER).
- **Alignment & Vision**: Configured via `AlignmentPara` folders; uses image processing for screw positioning.
- **State Machines**: Handles processes like screw feeding, handshake with assembly machine, and error handling.
- **Logging**: Logs are saved in `BU18Screw_Para/RawData/Log/` for debugging.
- **Configurations**:
  - Edit INI files in `BU18Screw_Para/` for robot points, IO mappings, and image templates.
  - CyberClone settings for MQTT-based data upload.

## Project Structure
- **BU18Screw/**: Core project files, including forms, user controls, and auto-process logic.
  - **AdditionalForm/**: Auxiliary forms like RS232 settings and product selection.
  - **AdditionalUserControl/**: Custom controls for RS232 and plotting.
  - **AdditionalUserInterface/**: Alignment and image processing UIs.
  - **AutoProcess/**: State machines for screw actions, signals, and results.
  - **bin/Debug/**: Compiled binaries, DLLs, and configs (ignored in Git).
  - **CaliHelper/**: Calibration helpers.
  - **Components/**: Machine components like readers and web services.
  - **obj/**: Build artifacts (ignored in Git).
- **BU18Screw_Para/**: Configuration parameters.
  - **AlignmentPara/**: Vision alignment data.
  - **CalibHelperPara/**: Product-specific XML configs.
  - **CyberClone/**: MQTT configurations.
  - **ImgCaptureManager_CameraInHand/**: Image processing sessions per product.
  - **Para/**: Core INI files, IO tables, error tables.
  - **RawData/Log/**: Runtime logs.
- **mtd-share-lib-***/: Shared libraries for components, CV, framework, etc. (modular dependencies).
- **packages/**: NuGet packages (restored automatically).

## Contributing
- Follow standard Git workflow: Branch, commit, PR.
- Update configurations carefully to avoid hardware misalignments.
- Test with virtual modes before real hardware.

## License
Proprietary - For internal use only. Contact the project maintainer for details.

## Contact
For issues or questions, open a Git issue or contact the development team.
```