## Feature: Implement Buzzer Notification and Robot Handoff for Blocked Location C

### Summary

This feature implements an automated process to handle an item blockage at **Location C** by introducing a new state machine (`StateMachine_Buzzer.cs`) responsible for safety notification (buzzer/lights) and utilizing **MQTT communication** to pause the robot's cycle until the block is cleared by an operator.

### Technical Details

The solution involves two main components:

#### 1. StateMachine\_Buzzer.cs (New Implementation)

A new state machine, **`StateMachine_Buzzer.cs`**, is introduced to manage the operator notification sequence independently.

* **Logic Flow:**
    * **`CheckLocationC`**: Checks the state of `machineComponent.LocationC_Sensor`.
    * **`NotifyOperator`**: If a part is detected at Location C, this state is entered.
        * Sets the **Yellow Safety Light** (`Safety_YellowLight`) to **ON** and the Green Light to **OFF**.
        * Implements a **pulsing buzzer** logic (300ms ON / 300ms OFF) for up to 60 seconds (100 cycles).
        * Continuously monitors `LocationC_Sensor`.
        * If the sensor turns **OFF** (item cleared) within 60 seconds:
            * Turns the **Buzzer OFF** and the **Yellow Light OFF**.
            * Sets the **Green Safety Light** to **ON**.
            * Publishes an **MQTT message** to the topic **`location_c_cleared`** to notify the robot to resume.
            * Transitions back to `CheckLocationC`.
        * If the 60-second timeout is reached:
            * Turns the **Buzzer and Yellow Light OFF**.
            * Turns the **Red Safety Light** to **ON**.
            * Transitions to **`TimeoutError`** (`R0306: 位置 C 物品移除超時`).

* **Error Handling:**
    * **`ErrorState_Buzzer.TimeoutError`**: Triggers a system error (`R0306`). The operator can select **Retry** to clear the Red Light and return to the auto sequence.

#### 2. StateMachine\_Robot.cs (Modification)

The robot state machine is modified to integrate with the new notification system.

* **MQTT Subscription:**
    * The constructor must be updated to subscribe to the **`location_c_cleared`** MQTT topic.
    * Upon receiving the message, if the robot is currently in the waiting state (`State_Robot.WaitForObjectAtA`), it will transition to the next step (`State_Robot.MoveToPickUpA`).

    ```csharp
    mqttClient = new MqttClient("mqtt_server_url"); // Assuming MQTT server URL
    mqttClient.Connect();
    mqttClient.Subscribe("location_c_cleared", (sender, e) =>
    {
        if (autoState == State_Robot.WaitForObjectAtA)
        {
            GoToNewAutoState(State_Robot.MoveToPickUpA);
        }
    });
    ```

* **`CheckLocationC` State Update:**
    * If `LocationC_Sensor` is **true** (blocked):
        * The robot should call a method (e.g., `equipment.NotifyOperatorToRemoveItem()`) to trigger the buzzer state machine (or directly set a flag/state for the buzzer state machine to enter `CheckLocationC`).
        * The robot must move back to a safe position (e.g., `PositionA`).
        * The robot state machine must then transition and be **stalled** in the **`WaitForObjectAtA`** state, waiting for the MQTT resume message.

### Acceptance Criteria

* **Robot Behavior:** When an item is present at Location C, the robot stops its current cycle, returns to a safe position, and pauses in the `WaitForObjectAtA` state.
* **Buzzer/Light Behavior:** The buzzer and yellow light sequence must start (300ms on/off), and the robot remains paused.
* **Resume Logic:** When the item is removed from Location C, the buzzer stops, lights are reset (Green ON), the **`location_c_cleared`** MQTT message is published, and the robot immediately resumes its cycle by moving out of `WaitForObjectAtA`.
* **Timeout:** If the item is not removed within 60 seconds, the buzzer state machine must halt, turn on the red light, and enter the `TimeoutError` (`R0306`).

### Code Changes Required

* **New File:** `StateMachine_Buzzer.cs` (as provided in the description).
* **Modified File:** `StateMachine_Robot.cs` (Add MQTT subscription and update `CheckLocationC` logic).
* **Configuration Files:** Ensure `ErrorTable.csv` contains `R0305` (Robot Gripper Error) and `R0306` (Buzzer Timeout Error).

### Verification Steps

1.  **MQTT Connectivity:** Verify both state machines connect to the MQTT server (`"mqtt_server_url"`).
2.  **Notification Test:** Manually place an item at Location C to trigger the robot pause and the buzzer sequence. Verify the yellow light is ON and the buzzer pulses.
3.  **Resume Test:** Remove the item from Location C. Verify the buzzer stops, the yellow light turns OFF, the green light turns ON, and the robot resumes its cycle from the waiting state.
4.  **Timeout Test:** Trigger the notification, wait 60 seconds, and confirm the system enters the `R0306` error state with the red light ON.
5.  **Error Retry Test:** Confirm the retry logic for `R0306` clears the red light and allows the buzzer state machine to return to the auto sequence.

---

### Suggested Git Commit Message

```
PS D:\Source_code> git status
On branch 1-dev-screw-project
Changes not staged for commit:
  (use "git add <file>..." to update what will be committed)
  (use "git restore <file>..." to discard changes in working directory)                                                                                                                    modified:   BU18Screw/BU18Screw/Components/MachineComponent.cs
        modified:   BU18Screw/BU18Screw/Components/WebServiceFunc.cs                                                                                                                                                                                                                                                                                                  Untracked files:
  (use "git add <file>..." to include in what will be committed)                                                                                                                           BU18Screw/BU18Screw/ScrewForm_AI5.cs                                                                                                                                               BU18Screw/SharedLibraries/mtd-share-lib-motorcontrol/                                                                                                                              BU18Screw/SharedLibraries/mtd-share-lib-mtdalignment/
        BU18Screw_Para/CalibHelperPara/
        BU18Screw_Para/CyberClone/
        BU18Screw_Para/Para/Components/
        BU18Screw_Para/Para/EpsonRobot/

no changes added to commit (use "git add" and/or "git commit -a")
PS D:\Source_code> tree /F BU18Screw/SharedLibraries/mtd-share-lib-motorcontrol/
列出磁碟區 新增磁碟區 的資料夾 PATH
磁碟區序號為 9C13-CF64
D:\SOURCE_CODE\BU18SCREW\SHAREDLIBRARIES\MTD-SHARE-LIB-MOTORCONTROL
│  app.config
│  Gantry.cs
│  MotionCard.cs
│  MotorConfig.cs
│  MotorControl.cs
│  MotorControl.csproj
│  MotorControl.csproj.user
│  MotorControl.csproj.vspscc
│  MotorModule.cs
│  MotorSetting.cs
│  MotorSetting.designer.cs
│  MotorSetting.resx
│  MotorUI.cs
│  MototControlForm.cs
│  MototControlForm.Designer.cs
│  MototControlForm.resx
│  Program.cs
│
├─bin
│  ├─Debug
│  │  ├─en-US
│  │  └─zh-TW
│  └─VirtualIO
│      ├─en-US
│      └─zh-TW
├─Library
│      AdvMotAPI.dll
│      AMS.Profile.dll
│
├─obj
│  ├─Debug
│  │  │  .NETFramework,Version=v4.5.2.AssemblyAttributes.cs
│  │  │  .NETFramework,Version=v4.7.2.AssemblyAttributes.cs
│  │  │  DesignTimeResolveAssemblyReferences.cache
│  │  │  DesignTimeResolveAssemblyReferencesInput.cache
│  │  │  MotorControl.csproj.FileListAbsolute.txt
│  │  │
│  │  ├─en-US
│  │  ├─TempPE
│  │  │      Properties.Resources.Designer.cs.dll
│  │  │
│  │  └─zh-TW
│  └─VirtualIO
│      │  .NETFramework,Version=v4.7.2.AssemblyAttributes.cs
│      │  DesignTimeResolveAssemblyReferencesInput.cache
│      │  MotorControl.csproj.FileListAbsolute.txt
│      │
│      ├─en-US
│      ├─TempPE
│      │      Properties.Resources.Designer.cs.dll
│      │
│      └─zh-TW
├─Properties
│      AssemblyInfo.cs
│      Resources.Designer.cs
│      Resources.resx
│      Settings.Designer.cs
│      Settings.settings
│
├─Resources
│      SingleAxisMotor.en-US.resx
│      SingleAxisMotor.zh-TW.resx
│      SingleAxisMotorTechPoint.en-US.resx
│      SingleAxisMotorTechPoint.zh-TW.resx
│
└─SingleMotor
        SingleAxisMotor.cs
        SingleAxisMotor.designer.cs
        SingleAxisMotor.resx
        SingleAxisMotorTeachPoint.cs
        SingleAxisMotorTeachPoint.designer.cs
        SingleAxisMotorTeachPoint.resx

PS D:\Source_code> tree /F  BU18Screw/SharedLibraries/mtd-share-lib-mtdalignment/
列出磁碟區 新增磁碟區 的資料夾 PATH
磁碟區序號為 9C13-CF64
D:\SOURCE_CODE\BU18SCREW\SHAREDLIBRARIES\MTD-SHARE-LIB-MTDALIGNMENT
│  App.config
│  MtdAlignment-README.docx
│  MtdAlignment.csproj
│  MtdAlignment.csproj.vspscc
│  packages.config
│  pingme.txt
│
├─Alignment
│  │  AlignmentCalculation.cs
│  │  CameraToRobotPosition.cs
│  │  GoldenPosition.cs
│  │  GoldenPositionUI.cs
│  │  GoldenPositionUI.Designer.cs
│  │  GoldenPositionUI.resx
│  │  TableMotionMath.cs
│  │
│  ├─AlignmentModel
│  │      CameraOnRobotLookDownAlignment.cs
│  │      ECalCompensationResult.cs
│  │      FixCameraLookDownAlignment.cs
│  │      FixCameraLookUpAlignment.cs
│  │      FixCameraLookUpWithCameraOnRobotLookDown.cs
│  │      FixCameraLookUpWithFixCameraLookDown.cs
│  │
│  ├─AutoInitial
│  │      AutoInitialAlignment.cs
│  │
│  └─Calibration
│      │  CalibrationLocateDots.cs
│      │  CameraOnRobotLookDnCalibUI.cs
│      │  CameraOnRobotLookDnCalibUI.Designer.cs
│      │  CameraOnRobotLookDnCalibUI.resx
│      │  FixedCcdLookDnCalibrationTest.cs
│      │  FixedCcdLookDnCalibrationTest.Designer.cs
│      │  FixedCcdLookDnCalibrationTest.resx
│      │  FixedCcdLookDnCalibUI.cs
│      │  FixedCcdLookDnCalibUI.Designer.cs
│      │  FixedCcdLookDnCalibUI.resx
│      │  FixedCcdLookUpCalibUI.cs
│      │  FixedCcdLookUpCalibUI.Designer.cs
│      │  FixedCcdLookUpCalibUI.resx
│      │  FixedCCD_LookDnRobot.cs
│      │  FixedCCD_LookDnRobot.designer.cs
│      │  FixedCCD_LookDnRobot.resx
│      │  FixedCCD_LookUpRobot.cs
│      │  FixedCCD_LookUpRobot.designer.cs
│      │  FixedCCD_LookUpRobot.resx
│      │  InputToolOffsetForm.cs
│      │  InputToolOffsetForm.Designer.cs
│      │  InputToolOffsetForm.resx
│      │  InverseLShapeVectorGroup.cs
│      │  RobotDotsLocation.cs
│      │  TestCameraOnRobotLookDnCalibUI.cs
│      │  TestCameraOnRobotLookDnCalibUI.Designer.cs
│      │  TestCameraOnRobotLookDnCalibUI.resx
│      │  TestFixedCcdLookDnCalibUI.cs
│      │  TestFixedCcdLookDnCalibUI.Designer.cs
│      │  TestFixedCcdLookDnCalibUI.resx
│      │  TestFixedCcdLookUpCalibUI.cs
│      │  TestFixedCcdLookUpCalibUI.Designer.cs
│      │  TestFixedCcdLookUpCalibUI.resx
│      │  ToolOffsetUI.cs
│      │  ToolOffsetUI.Designer.cs
│      │  ToolOffsetUI.resx
│      │  VisionConfig.cs
│      │
│      └─ImgProc
│              FormCalibImgProc.cs
│              FormCalibImgProc.Designer.cs
│              FormCalibImgProc.resx
│
├─bin
│  ├─Debug
│  │  ├─dll
│  │  │  ├─x64
│  │  │  └─x86
│  │  ├─en-US
│  │  └─zh-TW
│  └─VirtualIO
│      ├─en-US
│      └─zh-TW
├─Library
│      AMS.Profile.dll
│      NationalInstruments.Common.dll
│      NationalInstruments.Vision.Acquisition.Imaqdx.dll
│      NationalInstruments.Vision.Common.dll
│      NationalInstruments.Vision.dll
│
├─obj
│  ├─Debug
│  │  │  .NETFramework,Version=v4.5.2.AssemblyAttributes.cs
│  │  │  .NETFramework,Version=v4.7.2.AssemblyAttributes.cs
│  │  │  DesignTimeResolveAssemblyReferencesInput.cache
│  │  │  MtdAlignment.csproj.FileListAbsolute.txt
│  │  │
│  │  └─TempPE
│  │          Properties.Resources.Designer.cs.dll
│  │
│  └─VirtualIO
│      │  .NETFramework,Version=v4.7.2.AssemblyAttributes.cs
│      │  DesignTimeResolveAssemblyReferencesInput.cache
│      │  MtdAlignment.csproj.FileListAbsolute.txt
│      │
│      └─TempPE
│              Properties.Resources.Designer.cs.dll
│
├─Properties
│      AssemblyInfo.cs
│      Resources.Designer.cs
│      Resources.resx
│      Settings.Designer.cs
│      Settings.settings
│
├─System.Data.DataSetExtensions.pdb
│  └─B64E4650485F402EB1CFFE7F0A250F9D1
│          System.Data.DataSetExtensions.pdb
│
└─Test
        FixCameraLookUpWithFixCameraLookDownTestForm.cs
        FixCameraLookUpWithFixCameraLookDownTestForm.designer.cs
        FixCameraLookUpWithFixCameraLookDownTestForm.resx

PS D:\Source_code> tree /F   BU18Screw_Para/CalibHelperPara/
列出磁碟區 新增磁碟區 的資料夾 PATH
磁碟區序號為 9C13-CF64
D:\SOURCE_CODE\BU18SCREW_PARA\CALIBHELPERPARA
    CARLO-NEXT.xml
    CARLO.xml
    ELLINGTON-S.xml
    FRONTIER.xml

子資料夾不存在

PS D:\Source_code> tree /F BU18Screw_Para/CyberClone/
列出磁碟區 新增磁碟區 的資料夾 PATH
磁碟區序號為 9C13-CF64
D:\SOURCE_CODE\BU18SCREW_PARA\CYBERCLONE
    CARLO-NEXT_Config.xml
    CARLO_Config.xml
    CARLO_NEXT_Config.xml
    CyberClone.xml
    ELLINGTON-S_Config.xml
    FRONTIER_Config.xml

子資料夾不存在

PS D:\Source_code> tree /F BU18Screw_Para/Para/Components/
列出磁碟區 新增磁碟區 的資料夾 PATH
磁碟區序號為 9C13-CF64
D:\SOURCE_CODE\BU18SCREW_PARA\PARA\COMPONENTS
    Camera.ini
    CameraLightControlModule.ini
    LightControl.ini
    NIViewer.ini
    Robot - 複製.ini
    Robot.ini

子資料夾不存在

PS D:\Source_code> tree /F BU18Screw_Para/Para/EpsonRobot/
列出磁碟區 新增磁碟區 的資料夾 PATH
磁碟區序號為 9C13-CF64
D:\SOURCE_CODE\BU18SCREW_PARA\PARA\EPSONROBOT
│  CARLO-NEXT.xml
│  CARLO.xml
│  ELLINGTON-S.xml
│  FRONTIER.xml
│
├─Backup
│  ├─CARLO
│  │      CARLO_250918_211654_Backup.xml
│  │      CARLO_250918_211804_Backup.xml
│  │
│  ├─CARLO-NEXT
│  │      CARLO-NEXT_250918_211844_Backup.xml
│  │      CARLO-NEXT_250918_211918_Backup.xml
│  │      CARLO-NEXT_250919_140926_Backup.xml
│  │
│  ├─ELLINGTON-S
│  │      ELLINGTON-S_250414_122656_Backup.xml
│  │      ELLINGTON-S_250414_124345_Backup.xml
│  │      ELLINGTON-S_250414_152039_Backup.xml
│  │      ELLINGTON-S_250414_152300_Backup.xml
│  │      ELLINGTON-S_250414_152419_Backup.xml
│  │      ELLINGTON-S_250414_152644_Backup.xml
│  │      ELLINGTON-S_250414_152900_Backup.xml
│  │      ELLINGTON-S_250414_153010_Backup.xml
│  │      ELLINGTON-S_250414_153115_Backup.xml
│  │      ELLINGTON-S_250414_153441_Backup.xml
│  │      ELLINGTON-S_250414_153555_Backup.xml
│  │      ELLINGTON-S_250414_153734_Backup.xml
│  │      ELLINGTON-S_250414_154017_Backup.xml
│  │      ELLINGTON-S_250414_154122_Backup.xml
│  │      ELLINGTON-S_250414_160951_Backup.xml
│  │      ELLINGTON-S_250520_190140_Backup.xml
│  │      ELLINGTON-S_250609_181304_Backup.xml
│  │      ELLINGTON-S_250609_181356_Backup.xml
│  │      ELLINGTON-S_250805_181402_Backup.xml
│  │      ELLINGTON-S_250805_181642_Backup.xml
│  │      ELLINGTON-S_250805_181850_Backup.xml
│  │      ELLINGTON-S_250805_182032_Backup.xml
│  │      ELLINGTON-S_250805_182251_Backup.xml
│  │      ELLINGTON-S_250805_182357_Backup.xml
│  │      ELLINGTON-S_250805_182513_Backup.xml
│  │      ELLINGTON-S_250805_182630_Backup.xml
│  │      ELLINGTON-S_250805_182806_Backup.xml
│  │      ELLINGTON-S_250805_183003_Backup.xml
│  │      ELLINGTON-S_250805_183138_Backup.xml
│  │      ELLINGTON-S_250805_183234_Backup.xml
│  │      ELLINGTON-S_250805_183322_Backup.xml
│  │      ELLINGTON-S_250918_210043_Backup.xml
│  │      ELLINGTON-S_250918_210111_Backup.xml
│  │      ELLINGTON-S_250918_210143_Backup.xml
│  │      ELLINGTON-S_250918_210216_Backup.xml
│  │      ELLINGTON-S_250918_210240_Backup.xml
│  │      ELLINGTON-S_250918_210310_Backup.xml
│  │      ELLINGTON-S_250918_210334_Backup.xml
│  │      ELLINGTON-S_250918_210457_Backup.xml
│  │      ELLINGTON-S_250918_210550_Backup.xml
│  │      ELLINGTON-S_250918_210617_Backup.xml
│  │      ELLINGTON-S_250918_210650_Backup.xml
│  │      ELLINGTON-S_250918_210713_Backup.xml
│  │      ELLINGTON-S_250919_153844_Backup.xml
│  │
│  └─FRONTIER
│          FRONTIER_250326_154624_Backup.xml
│          FRONTIER_250326_160237_Backup.xml
│          FRONTIER_250326_161404_Backup.xml
│          FRONTIER_250326_162028_Backup.xml
│          FRONTIER_250326_162510_Backup.xml
│          FRONTIER_250326_163118_Backup.xml
│          FRONTIER_250326_163911_Backup.xml
│          FRONTIER_250326_164927_Backup.xml
│          FRONTIER_250326_165808_Backup.xml
│          FRONTIER_250326_170250_Backup.xml
│          FRONTIER_250328_204340_Backup.xml
│          FRONTIER_250328_204709_Backup.xml
│          FRONTIER_250401_150925_Backup.xml
│          FRONTIER_250401_151049_Backup.xml
│          FRONTIER_250401_151204_Backup.xml
│          FRONTIER_250401_151354_Backup.xml
│          FRONTIER_250401_151513_Backup.xml
│          FRONTIER_250401_151607_Backup.xml
│          FRONTIER_250401_151722_Backup.xml
│          FRONTIER_250401_151812_Backup.xml
│          FRONTIER_250401_152727_Backup.xml
│          FRONTIER_250401_152857_Backup.xml
│          FRONTIER_250407_115532_Backup.xml
│          FRONTIER_250407_144442_Backup.xml
│          FRONTIER_250407_145105_Backup.xml
│          FRONTIER_250520_195121_Backup.xml
│          FRONTIER_250520_195316_Backup.xml
│          FRONTIER_250520_195619_Backup.xml
│          FRONTIER_250520_195801_Backup.xml
│          FRONTIER_250520_195946_Backup.xml
│          FRONTIER_250520_200102_Backup.xml
│          FRONTIER_250520_200225_Backup.xml
│          FRONTIER_250520_200352_Backup.xml
│          FRONTIER_250520_200601_Backup.xml
│          FRONTIER_250520_200742_Backup.xml
│          FRONTIER_250520_200843_Backup.xml
│          FRONTIER_250520_200929_Backup.xml
│          FRONTIER_250522_150425_Backup.xml
│          FRONTIER_250522_150935_Backup.xml
│          FRONTIER_250522_195049_Backup.xml
│          FRONTIER_250526_105833_Backup.xml
│          FRONTIER_250805_173619_Backup.xml
│          FRONTIER_250805_173847_Backup.xml
│          FRONTIER_250805_174054_Backup.xml
│          FRONTIER_250805_174344_Backup.xml
│          FRONTIER_250805_174544_Backup.xml
│          FRONTIER_250805_174746_Backup.xml
│          FRONTIER_250805_175004_Backup.xml
│          FRONTIER_250805_175133_Backup.xml
│          FRONTIER_250805_175354_Backup.xml
│          FRONTIER_250805_175459_Backup.xml
│          FRONTIER_250918_183350_Backup.xml
│          FRONTIER_250918_185557_Backup.xml
│          FRONTIER_250918_195404_Backup.xml
│          FRONTIER_250918_195535_Backup.xml
│          FRONTIER_250918_195701_Backup.xml
│          FRONTIER_250918_195734_Backup.xml
│          FRONTIER_250918_195811_Backup.xml
│          FRONTIER_250918_195859_Backup.xml
│          FRONTIER_250918_195931_Backup.xml
│          FRONTIER_250918_200004_Backup.xml
│          FRONTIER_250918_200035_Backup.xml
│          FRONTIER_250918_200236_Backup.xml
│          FRONTIER_250918_204509_Backup.xml
│
├─CARLO
│      01_Home.ini
│      02_Safe_Work.ini
│      03_Safe_Feeder.ini
│      04_Feeder_1.ini
│      05_Feeder_2.ini
│      06_Safe_CheckBit.ini
│      07_ChangeBit_3.ini
│      08_ChangeBit_2.ini
│      09_ChangeBit_1.ini
│      10_TakePic_1_1.ini
│      11_TakePic_1_2.ini
│      11_TakePic_2_1.ini
│      12_Mid_HomeToFeeder.ini
│      13_DropScrew.ini
│      14_CheckBit.ini
│
├─CARLO-NEXT
│      01_Home.ini
│      02_Safe_Work.ini
│      03_Safe_Feeder.ini
│      04_Feeder_1.ini
│      05_Feeder_2.ini
│      06_Safe_CheckBit.ini
│      07_ChangeBit_3.ini
│      08_ChangeBit_2.ini
│      09_ChangeBit_1.ini
│      10_TakePic_1_1.ini
│      11_TakePic_1_2.ini
│      12_Mid_HomeToFeeder.ini
│      13_DropScrew.ini
│      14_CheckBit.ini
│
├─ELLINGTON-S
│      01_Home.ini
│      02_ScrewStart_PowerBD.ini
│      03_Safe_Work.ini
│      04_ScrewEnd_MB.ini
│      06_Feeder_1.ini
│      07_ScrewEnd_PowerBD.ini
│      10_ChangeBit_1.ini
│      10_ChangeBit_3.ini
│      11_ChangeBit_2.ini
│      12_DropScrew.ini
│      13_ChangeBit_1.ini
│      13_ChangeBit_3.ini
│      14_CheckBit.ini
│      15_Safe_Idle.ini
│      17_ScrewStart_MB.ini
│      24_Safe_Feeder.ini
│      25_ScrewStart_MB_Side.ini
│      26_ScrewEnd_MB_Side.ini
│      27_Elling_TakePic_1_1.ini
│      28_Elling_TakePic_1_9.ini
│      29_Elling_TakePic_1_8.ini
│      30_Elling_TakePic_1_3.ini
│      31_Elling_TakePic_1_5.ini
│      32_Elling_TakePic_1_6.ini
│      33_Elling_TakePic_1_7.ini
│      34_Elling_TakePic_1_12.ini
│      35_Elling_TakePic_1_11.ini
│      36_Elling_TakePic_1_10.ini
│      37_Elling_TakePic_1_4.ini
│      38_Elling_TakePic_1_2.ini
│      39_Safe_CheckBit.ini
│      40_Feeder_2.ini
│      41_Mid_HomeToFeeder.ini
│
└─FRONTIER
        01_Home.ini
        02_ScrewStart_PowerBD.ini
        03_Safe_Work.ini
        04_ScrewEnd_MB.ini
        05_TakePic_1_2.ini
        06_Feeder_1.ini
        07_ScrewEnd_PowerBD.ini
        08_TakePic_2_1.ini
        09_TakePic_1_8.ini
        10_ChangeBit_1.ini
        10_ChangeBit_3.ini
        11_ChangeBit_2.ini
        12_DropScrew.ini
        13_ChangeBit_1.ini
        13_ChangeBit_3.ini
        14_CheckBit.ini
        15_Safe_Idle.ini
        16_TakePic_1_1.ini
        17_ScrewStart_MB.ini
        18_TakePic_2_2.ini
        19_TakePic_1_6.ini
        20_TakePic_1_5.ini
        21_TakePic_1_7.ini
        22_TakePic_1_4.ini
        23_TakePic_1_3.ini
        24_Safe_Feeder.ini
        25_ScrewStart_MB_Side.ini
        26_ScrewEnd_MB_Side.ini
        27_Elling_TakePic_1_1.ini
        28_Elling_TakePic_1_9.ini
        29_Elling_TakePic_1_8.ini
        30_Elling_TakePic_1_3.ini
        31_Elling_TakePic_1_5.ini
        32_Elling_TakePic_1_6.ini
        33_Elling_TakePic_1_7.ini
        34_Elling_TakePic_1_12.ini
        35_Elling_TakePic_1_11.ini
        36_Elling_TakePic_1_10.ini
        37_Elling_TakePic_1_4.ini
        38_Elling_TakePic_1_2.ini
        39_Safe_CheckBit.ini
        40_Feeder_2.ini
        41_Mid_HomeToFeeder.ini

```