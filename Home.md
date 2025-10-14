# Simplified Project Directory Structure

Below is a simplified directory structure for the BU18Screw project, focusing on core C# source code, essential configurations, and documentation. I've removed shared libraries (e.g., mtd-share-lib-*) and unnecessary build artifacts, temporary files, and redundant subfolders. The structure emphasizes modularity for the robotic arm control, hardware integration (DI/DO signals, nozzle), and process logic. Configurations are consolidated under `Para/`, and logs/raw data are minimized.

```
BU18Screw/
├── BU18Screw.sln                  # Visual Studio solution file
├── README.md                      # Project documentation
├── .gitignore                     # Git ignore file (as previously generated)
├── BU18Screw/                     # Main project folder
│   ├── BU18Screw.csproj           # Project file
│   ├── Program.cs                 # Entry point
│   ├── App.config                 # Application configuration
│   ├── ScrewForm.cs               # Main UI form for machine control
│   ├── ScrewForm.Designer.cs
│   ├── ScrewForm.resx
│   ├── ScrewMachine.cs            # Core machine logic class
│   ├── Packages.config            # NuGet dependencies
│   ├── AdditionalForms/           # Auxiliary forms
│   │   ├── FormRs232Setting.cs    # RS232 configuration form
│   │   ├── FormRs232Setting.Designer.cs
│   │   ├── FormRs232Setting.resx
│   │   └── FormSelectProductType.cs  # Product selection form
│   ├── AdditionalUserControls/    # Custom UI controls
│   │   ├── ScrewControllerWithScottPlot.cs  # Plotting control for monitoring
│   │   ├── ScrewControllerWithScottPlot.Designer.cs
│   │   └── ScrewControllerWithScottPlot.resx
│   ├── AutoProcess/               # State machines and process logic
│   │   ├── ScrewStateMachine.cs   # Main screw process state machine
│   │   ├── ScrewSignalStateMachine.cs  # Handles DI/DO signals
│   │   ├── ScrewPosCalStateMachine.cs  # Position calculation
│   │   ├── ScrewResultStateMachine.cs  # Result handling
│   │   ├── ChkAssemConnStateMachine.cs  # Assembly connection check
│   │   └── ChkAssemHndshkStateMachine.cs  # Handshake with assembly machine
│   ├── Components/                 # Hardware components
│   │   ├── MachineComponent.cs    # Base hardware component
│   │   ├── MachineConfig.cs       # Hardware configs
│   │   ├── Rs232Extension.cs      # RS232 communication
│   │   └── NozzleControl.cs       # Screw nozzle (2In/2Out DI/DO)
│   └── Para/                      # Consolidated configurations
│       ├── config.ini             # Main config (DI/DO mappings, etc.)
│       ├── IOTable.csv            # IO signal table
│       ├── ErrorTable.csv         # Error codes
│       ├── ScrewDriverSetting.ini # Electric screwdriver settings
│       ├── AlignmentPara/         # Vision/alignment params (simplified)
│       │   └── ScrewAlignment.ini # Alignment features
│       └── EpsonRobot/            # Robot points (product-specific)
│           ├── CARLO.xml          # Example product config
│           └── FRONTIER.xml       # Another product config
└── Docs/                          # Additional docs (optional)
    └── ProjectFlowchart.md        # Flowchart description
```

### Key Simplifications
- **Removed Shared Libs**: No `mtd-share-lib-*` folders; assume core logic is inlined or dependencies are via NuGet.
- **Consolidated Configs**: Merged product-specific paras (e.g., ImgCaptureManager, CalibHelper) into `Para/` with minimal subfolders.
- **No Build/Logs**: Excluded `bin/`, `obj/`, `RawData/Log/` (handled by `.gitignore`).
- **Focused on Core**: Kept essential forms, controls, and process classes for DI/DO handling, nozzle control, and state machines.
- **Size Reduction**: Eliminated redundant backups, images/templates (assume they are generated/loaded runtime), and third-party DLLs (managed via NuGet).

# Project Flowchart

Below is a simplified flowchart describing the core process of the robotic arm screw machine. It's represented using Mermaid syntax for easy rendering (e.g., in GitHub Markdown or tools like Mermaid Live). The flow covers initialization, signal handling (DI/DO), nozzle operations, and error checking.

```mermaid
flowchart TD
    A[Start: Initialize System] --> B[Load Configurations (config.ini, IOTable.csv)]
    B --> C[Product Selection (FormSelectProductType)]
    C --> D[Monitor DI Signals]
    D -->|Screw Feeder Signal| E[Activate Nozzle: DO - Vacuum On (Suck)]
    D -->|Assembly Machine Signals (Connect, Handshake, Safe, Error)| F[Respond DO: Assembly Connect/Handshake/Safe/Error ON]
    D -->|Screwdriver Signals (Complete, Ready, Start)| G[Control DO: Screwdriver Start ON/OFF]
    E --> H[Check DI: Pressure Reached? Warning?]
    H -->|Yes| I[Position Calculation (ScrewPosCalStateMachine)]
    H -->|No/Error| J[Error Handling (ScrewResultStateMachine)]
    I --> K[Robotic Arm Movement (EpsonRobot Points)]
    K --> L[Fasten Screw (ScrewStateMachine)]
    L --> M[Check Result (ScrewResultStateMachine)]
    M -->|Success| N[Release Nozzle: DO - Vacuum Off (Break)]
    M -->|Failure| J
    N --> O[Handshake with Assembly (ChkAssemHndshkStateMachine)]
    O --> P[End Cycle / Reset]
    J --> P[Log Error / Reset]
    P --> D[Loop: Monitor Next Signals]
```

### Flowchart Explanation
- **Initialization**: Load configs and select product.
- **Signal Monitoring**: Continuously check DI from feeder, assembly, and screwdriver.
- **Nozzle Operations**: Control suck/break vacuum via DO; monitor pressure/warning via DI.
- **Core Process**: Position calc, arm movement, fastening, result check.
- **Loop**: Resets after each cycle or error, monitoring for next signals.
- **Error Path**: Branches to handling on failures.

This flowchart captures the hardware communication (4 DI, 4 DO, nozzle 2In/2Out) and state machines as per the goal.

# Issue Markdown for Project Goal

Below is a GitHub-style issue Markdown describing the project goals. You can copy-paste this into a GitHub issue for tracking.

```markdown
# Issue: Develop Simplified C# Robotic Arm Screw Machine Control Project

## Description
Based on the original BU18Screw project template, create a simplified C# application to control a robotic arm for screw assembly. The focus is on hardware communication via specified DI/DO signals and nozzle control, while reducing complexity by excluding shared libraries and unnecessary files.

## Goals
- **Hardware Integration**:
  - **DI Inputs (4)**:
    1. Screw feeder machine signal.
    2. Assembly machine signals (connect, handshake, safe, error).
    3. Electric screwdriver controller signals (lock complete, ready, start).
  - **DO Outputs (4)**:
    1. Assembly machine signals (connect ON, handshake ON, safe ON, error ON).
    2. Control electric screwdriver (start ON/OFF).
  - **Screw Nozzle (Nozzle)**: 2In/2Out – 2 DI (pressure reached, warning); 2 DO (suck vacuum, break vacuum).

- **Core Functionality**:
  - State machines for screw process (feeding, positioning, fastening, result checking).
  - UI for monitoring, product selection, and RS232 settings.
  - Configuration via INI/CSV files for signals, errors, and robot points.
  - Support for product variants (e.g., CARLO, FRONTIER) with simplified alignment params.

- **Simplifications**:
  - Exclude shared libraries (mtd-share-lib-*); inline core logic or use NuGet.
  - Consolidate directories: Core source in `BU18Screw/`, configs in `Para/`.
  - Use .gitignore to exclude binaries, logs, and temps.
  - Implement basic error handling and logging.

## Tasks
- [ ] Set up simplified directory structure as outlined.
- [ ] Implement main form (ScrewForm) and state machines (AutoProcess/).
- [ ] Integrate DI/DO handling in Components/ (e.g., Rs232Extension, NozzleControl).
- [ ] Add product selection and configs for variants.
- [ ] Test signal flows (simulate hardware if needed).
- [ ] Generate flowchart and document in README.md.

## Acceptance Criteria
- Application runs without shared libs.
- Handles all specified DI/DO and nozzle operations.
- Configurable for multiple products.
- Clean repo with no unnecessary files.

## References
- Original project structure (as discussed).
- Flowchart: [Link to flowchart in Docs/].

Assigned to: @developer
Labels: enhancement, hardware-integration
Milestone: v1.0
```