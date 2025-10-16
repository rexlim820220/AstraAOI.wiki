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
# 加入修改過的元件和新的 UI/Form 檔案
git add BU18Screw/BU18Screw/Components/MachineComponent.cs
git add BU18Screw/BU18Screw/Components/WebServiceFunc.cs
git add BU18Screw/BU18Screw/ScrewForm_AI5.cs

# 提交
git commit -m "feat(component): Implement new MachineComponent logic and WebService functions, adding ScrewForm_AI5 UI"
```

```
# 確保忽略編譯產生的檔案（假設已在 .gitignore 中處理）
# 遞迴加入整個資料夾
git add BU18Screw/SharedLibraries/mtd-share-lib-motorcontrol/
git add BU18Screw/SharedLibraries/mtd-share-lib-mtdalignment/

好的，我已經把所有的修改都給推上去了。我確認一下，以下的修改都是屬於編譯產生的中間檔案，不用推進git repo，對嗎?

```
  (use "git add <file>..." to include in what will be committed)
        BU18Screw/BU18Screw/bin/
        BU18Screw/BU18Screw/obj/
        BU18Screw/SharedLibraries/AdvMotProject/obj/
        BU18Screw/SharedLibraries/MtdEditor.Library.VisionAlignment/bin/Debug/IoControl.dll.config
        BU18Screw/SharedLibraries/MtdEditor.Library.VisionAlignment/bin/Debug/MQTTnet.Extensions.ManagedClient.xml
        BU18Screw/SharedLibraries/MtdEditor.Library.VisionAlignment/bin/Debug/MQTTnet.xml
        BU18Screw/SharedLibraries/MtdEditor.Library.VisionAlignment/bin/Debug/MathNet.Numerics.xml
        BU18Screw/SharedLibraries/MtdEditor.Library.VisionAlignment/bin/Debug/MtdCV.dll.config
        BU18Screw/SharedLibraries/MtdEditor.Library.VisionAlignment/bin/Debug/MtdComponent.dll.config
        BU18Screw/SharedLibraries/MtdEditor.Library.VisionAlignment/bin/Debug/MtdFramework.dll.config
        BU18Screw/SharedLibraries/MtdEditor.Library.VisionAlignment/bin/Debug/MtdLibrary.Data.dll.config
        BU18Screw/SharedLibraries/MtdEditor.Library.VisionAlignment/bin/Debug/MtdLibrary.DisplayControl.Base.dll.config
        BU18Screw/SharedLibraries/MtdEditor.Library.VisionAlignment/bin/Debug/MtdLibrary.MqttComm.dll.config
        BU18Screw/SharedLibraries/MtdEditor.Library.VisionAlignment/bin/Debug/MtdLibrary.Tool.dll.config
        BU18Screw/SharedLibraries/MtdEditor.Library.VisionAlignment/bin/Debug/MtdLibrary.dll.config
        BU18Screw/SharedLibraries/MtdEditor.Library.VisionAlignment/bin/Debug/MtdMotorControl.dll.config
        BU18Screw/SharedLibraries/MtdEditor.Library.VisionAlignment/bin/Debug/MtdVisionAlignment.dll.config
        BU18Screw/SharedLibraries/MtdEditor.Library.VisionAlignment/bin/Debug/NLog.config
        BU18Screw/SharedLibraries/MtdEditor.Library.VisionAlignment/bin/Debug/Newtonsoft.Json.xml
        BU18Screw/SharedLibraries/MtdEditor.Library.VisionAlignment/bin/Debug/OpenCvSharp.xml
        BU18Screw/SharedLibraries/MtdEditor.Library.VisionAlignment/bin/Debug/RobotMath.dll.config
        BU18Screw/SharedLibraries/MtdEditor.Library.VisionAlignment/obj/
        BU18Screw/SharedLibraries/MtdElectricCylinder/bin/
        BU18Screw/SharedLibraries/MtdElectricCylinder/obj/
        BU18Screw/SharedLibraries/MtdElectricGripper/bin/
        BU18Screw/SharedLibraries/MtdElectricGripper/obj/
        BU18Screw/SharedLibraries/MtdLibrary.Data/bin/Debug/MQTTnet.Extensions.ManagedClient.xml
        BU18Screw/SharedLibraries/MtdLibrary.Data/bin/Debug/MQTTnet.xml
        BU18Screw/SharedLibraries/MtdLibrary.Data/bin/Debug/MtdLibrary.Data.dll.config
        BU18Screw/SharedLibraries/MtdLibrary.Data/bin/Debug/MtdLibrary.Tool.dll.config
        BU18Screw/SharedLibraries/MtdLibrary.Data/bin/Debug/NLog.config
        BU18Screw/SharedLibraries/MtdLibrary.Data/bin/Debug/Newtonsoft.Json.xml
        BU18Screw/SharedLibraries/MtdLibrary.Data/obj/
        BU18Screw/SharedLibraries/MtdLibrary.DisplayControl.Base/bin/Debug/MQTTnet.Extensions.ManagedClient.xml
        BU18Screw/SharedLibraries/MtdLibrary.DisplayControl.Base/bin/Debug/MQTTnet.xml
        BU18Screw/SharedLibraries/MtdLibrary.DisplayControl.Base/bin/Debug/MtdLibrary.Data.dll.config
        BU18Screw/SharedLibraries/MtdLibrary.DisplayControl.Base/bin/Debug/MtdLibrary.DisplayControl.Base.dll.config
        BU18Screw/SharedLibraries/MtdLibrary.DisplayControl.Base/bin/Debug/MtdLibrary.Tool.dll.config
        BU18Screw/SharedLibraries/MtdLibrary.DisplayControl.Base/bin/Debug/NLog.config
        BU18Screw/SharedLibraries/MtdLibrary.DisplayControl.Base/bin/Debug/Newtonsoft.Json.xml
        BU18Screw/SharedLibraries/MtdLibrary.DisplayControl.Base/obj/
        BU18Screw/SharedLibraries/MtdLibrary.MqttComm/bin/Debug/MQTTnet.Extensions.ManagedClient.xml
        BU18Screw/SharedLibraries/MtdLibrary.MqttComm/bin/Debug/MQTTnet.xml
        BU18Screw/SharedLibraries/MtdLibrary.MqttComm/bin/Debug/MtdLibrary.Data.dll.config
        BU18Screw/SharedLibraries/MtdLibrary.MqttComm/bin/Debug/MtdLibrary.MqttComm.dll.config
        BU18Screw/SharedLibraries/MtdLibrary.MqttComm/bin/Debug/MtdLibrary.Tool.dll.config
        BU18Screw/SharedLibraries/MtdLibrary.MqttComm/bin/Debug/NLog.config
        BU18Screw/SharedLibraries/MtdLibrary.MqttComm/bin/Debug/Newtonsoft.Json.xml
        BU18Screw/SharedLibraries/MtdLibrary.MqttComm/obj/
        BU18Screw/SharedLibraries/MtdLibrary.Tool/bin/Debug/MQTTnet.Extensions.ManagedClient.xml
        BU18Screw/SharedLibraries/MtdLibrary.Tool/bin/Debug/MQTTnet.xml
        BU18Screw/SharedLibraries/MtdLibrary.Tool/bin/Debug/Microsoft.Extensions.Configuration.Abstractions.xml
        BU18Screw/SharedLibraries/MtdLibrary.Tool/bin/Debug/Microsoft.Extensions.Configuration.Binder.xml
        BU18Screw/SharedLibraries/MtdLibrary.Tool/bin/Debug/Microsoft.Extensions.Configuration.xml
        BU18Screw/SharedLibraries/MtdLibrary.Tool/bin/Debug/Microsoft.Extensions.DependencyInjection.Abstractions.xml
        BU18Screw/SharedLibraries/MtdLibrary.Tool/bin/Debug/Microsoft.Extensions.Logging.Abstractions.xml
        BU18Screw/SharedLibraries/MtdLibrary.Tool/bin/Debug/Microsoft.Extensions.Logging.xml
        BU18Screw/SharedLibraries/MtdLibrary.Tool/bin/Debug/Microsoft.Extensions.Options.xml
        BU18Screw/SharedLibraries/MtdLibrary.Tool/bin/Debug/Microsoft.Extensions.Primitives.xml
        BU18Screw/SharedLibraries/MtdLibrary.Tool/bin/Debug/MtdLibrary.Tool.dll.config
        BU18Screw/SharedLibraries/MtdLibrary.Tool/bin/Debug/NLog.Extensions.Logging.xml
        BU18Screw/SharedLibraries/MtdLibrary.Tool/bin/Debug/NLog.config
        BU18Screw/SharedLibraries/MtdLibrary.Tool/bin/Debug/NLog.xml
        BU18Screw/SharedLibraries/MtdLibrary.Tool/bin/Debug/NModbus.xml
        BU18Screw/SharedLibraries/MtdLibrary.Tool/bin/Debug/NModbus4.xml
        BU18Screw/SharedLibraries/MtdLibrary.Tool/bin/Debug/Newtonsoft.Json.xml
        BU18Screw/SharedLibraries/MtdLibrary.Tool/bin/Debug/System.Buffers.xml
        BU18Screw/SharedLibraries/MtdLibrary.Tool/bin/Debug/System.Memory.xml
        BU18Screw/SharedLibraries/MtdLibrary.Tool/bin/Debug/System.Numerics.Vectors.xml
        BU18Screw/SharedLibraries/MtdLibrary.Tool/bin/Debug/System.Runtime.CompilerServices.Unsafe.xml
        BU18Screw/SharedLibraries/MtdLibrary.Tool/obj/
        BU18Screw/SharedLibraries/MtdMotionTableControl/bin/
        BU18Screw/SharedLibraries/MtdMotionTableControl/obj/
        BU18Screw/SharedLibraries/MtdMotorControl/bin/Debug/MQTTnet.Extensions.ManagedClient.xml
        BU18Screw/SharedLibraries/MtdMotorControl/bin/Debug/MQTTnet.xml
        BU18Screw/SharedLibraries/MtdMotorControl/bin/Debug/MtdLibrary.Data.dll.config
        BU18Screw/SharedLibraries/MtdMotorControl/bin/Debug/MtdLibrary.DisplayControl.Base.dll.config
        BU18Screw/SharedLibraries/MtdMotorControl/bin/Debug/MtdLibrary.Tool.dll.config
        BU18Screw/SharedLibraries/MtdMotorControl/bin/Debug/MtdMotorControl.dll.config
        BU18Screw/SharedLibraries/MtdMotorControl/bin/Debug/NLog.config
        BU18Screw/SharedLibraries/MtdMotorControl/bin/Debug/Newtonsoft.Json.xml
        BU18Screw/SharedLibraries/MtdMotorControl/obj/
        BU18Screw/SharedLibraries/RobotMath/bin/Debug/MQTTnet.Extensions.ManagedClient.xml
        BU18Screw/SharedLibraries/RobotMath/bin/Debug/MQTTnet.xml
        BU18Screw/SharedLibraries/RobotMath/bin/Debug/MathNet.Numerics.xml
        BU18Screw/SharedLibraries/RobotMath/bin/Debug/MtdLibrary.Data.dll.config
        BU18Screw/SharedLibraries/RobotMath/bin/Debug/MtdLibrary.MqttComm.dll.config
        BU18Screw/SharedLibraries/RobotMath/bin/Debug/MtdLibrary.Tool.dll.config
        BU18Screw/SharedLibraries/RobotMath/bin/Debug/MtdLibrary.dll.config
        BU18Screw/SharedLibraries/RobotMath/bin/Debug/NLog.config
        BU18Screw/SharedLibraries/RobotMath/bin/Debug/Newtonsoft.Json.xml
        BU18Screw/SharedLibraries/RobotMath/bin/Debug/RobotMath.dll.config
        BU18Screw/SharedLibraries/RobotMath/obj/
        BU18Screw/SharedLibraries/mtd-share-lib-iocontrol/bin/Debug/IoControl.dll.config
        BU18Screw/SharedLibraries/mtd-share-lib-iocontrol/bin/Debug/MQTTnet.Extensions.ManagedClient.xml
        BU18Screw/SharedLibraries/mtd-share-lib-iocontrol/bin/Debug/MQTTnet.xml
        BU18Screw/SharedLibraries/mtd-share-lib-iocontrol/bin/Debug/MtdLibrary.Data.dll.config
        BU18Screw/SharedLibraries/mtd-share-lib-iocontrol/bin/Debug/MtdLibrary.MqttComm.dll.config
        BU18Screw/SharedLibraries/mtd-share-lib-iocontrol/bin/Debug/MtdLibrary.Tool.dll.config
        BU18Screw/SharedLibraries/mtd-share-lib-iocontrol/bin/Debug/MtdLibrary.dll.config
        BU18Screw/SharedLibraries/mtd-share-lib-iocontrol/bin/Debug/NLog.config
        BU18Screw/SharedLibraries/mtd-share-lib-iocontrol/bin/Debug/Newtonsoft.Json.xml
        BU18Screw/SharedLibraries/mtd-share-lib-iocontrol/bin/VirtualIO/
        BU18Screw/SharedLibraries/mtd-share-lib-iocontrol/obj/
        BU18Screw/SharedLibraries/mtd-share-lib-mtdcomponent/bin/Debug/IoControl.dll.config
        BU18Screw/SharedLibraries/mtd-share-lib-mtdcomponent/bin/Debug/MQTTnet.Extensions.ManagedClient.xml
        BU18Screw/SharedLibraries/mtd-share-lib-mtdcomponent/bin/Debug/MQTTnet.xml
        BU18Screw/SharedLibraries/mtd-share-lib-mtdcomponent/bin/Debug/MtdComponent.dll.config
        BU18Screw/SharedLibraries/mtd-share-lib-mtdcomponent/bin/Debug/MtdLibrary.Data.dll.config
        BU18Screw/SharedLibraries/mtd-share-lib-mtdcomponent/bin/Debug/MtdLibrary.MqttComm.dll.config
        BU18Screw/SharedLibraries/mtd-share-lib-mtdcomponent/bin/Debug/MtdLibrary.Tool.dll.config
        BU18Screw/SharedLibraries/mtd-share-lib-mtdcomponent/bin/Debug/MtdLibrary.dll.config
        BU18Screw/SharedLibraries/mtd-share-lib-mtdcomponent/bin/Debug/NLog.config
        BU18Screw/SharedLibraries/mtd-share-lib-mtdcomponent/bin/Debug/Newtonsoft.Json.xml
        BU18Screw/SharedLibraries/mtd-share-lib-mtdcomponent/bin/VirtualIO/
        BU18Screw/SharedLibraries/mtd-share-lib-mtdcomponent/obj/
        BU18Screw/SharedLibraries/mtd-share-lib-mtdcv/bin/Debug/IoControl.dll.config
        BU18Screw/SharedLibraries/mtd-share-lib-mtdcv/bin/Debug/MQTTnet.Extensions.ManagedClient.xml
        BU18Screw/SharedLibraries/mtd-share-lib-mtdcv/bin/Debug/MQTTnet.xml
        BU18Screw/SharedLibraries/mtd-share-lib-mtdcv/bin/Debug/MathNet.Numerics.xml
        BU18Screw/SharedLibraries/mtd-share-lib-mtdcv/bin/Debug/MtdCV.dll.config
        BU18Screw/SharedLibraries/mtd-share-lib-mtdcv/bin/Debug/MtdComponent.dll.config
        BU18Screw/SharedLibraries/mtd-share-lib-mtdcv/bin/Debug/MtdFramework.dll.config
        BU18Screw/SharedLibraries/mtd-share-lib-mtdcv/bin/Debug/MtdLibrary.Data.dll.config
        BU18Screw/SharedLibraries/mtd-share-lib-mtdcv/bin/Debug/MtdLibrary.DisplayControl.Base.dll.config
        BU18Screw/SharedLibraries/mtd-share-lib-mtdcv/bin/Debug/MtdLibrary.MqttComm.dll.config
        BU18Screw/SharedLibraries/mtd-share-lib-mtdcv/bin/Debug/MtdLibrary.Tool.dll.config
        BU18Screw/SharedLibraries/mtd-share-lib-mtdcv/bin/Debug/MtdLibrary.dll.config
        BU18Screw/SharedLibraries/mtd-share-lib-mtdcv/bin/Debug/MtdMotorControl.dll.config
        BU18Screw/SharedLibraries/mtd-share-lib-mtdcv/bin/Debug/NLog.config
        BU18Screw/SharedLibraries/mtd-share-lib-mtdcv/bin/Debug/Newtonsoft.Json.xml
        BU18Screw/SharedLibraries/mtd-share-lib-mtdcv/bin/Debug/OpenCvSharp.Extensions.xml
        BU18Screw/SharedLibraries/mtd-share-lib-mtdcv/bin/Debug/OpenCvSharp.xml
        BU18Screw/SharedLibraries/mtd-share-lib-mtdcv/obj/
        BU18Screw/SharedLibraries/mtd-share-lib-mtdframework/bin/Debug/IoControl.dll.config
        BU18Screw/SharedLibraries/mtd-share-lib-mtdframework/bin/Debug/MQTTnet.Extensions.ManagedClient.xml
        BU18Screw/SharedLibraries/mtd-share-lib-mtdframework/bin/Debug/MQTTnet.xml
        BU18Screw/SharedLibraries/mtd-share-lib-mtdframework/bin/Debug/MtdComponent.dll.config
        BU18Screw/SharedLibraries/mtd-share-lib-mtdframework/bin/Debug/MtdFramework.dll.config
        BU18Screw/SharedLibraries/mtd-share-lib-mtdframework/bin/Debug/MtdLibrary.Data.dll.config
        BU18Screw/SharedLibraries/mtd-share-lib-mtdframework/bin/Debug/MtdLibrary.DisplayControl.Base.dll.config
        BU18Screw/SharedLibraries/mtd-share-lib-mtdframework/bin/Debug/MtdLibrary.MqttComm.dll.config
        BU18Screw/SharedLibraries/mtd-share-lib-mtdframework/bin/Debug/MtdLibrary.Tool.dll.config
        BU18Screw/SharedLibraries/mtd-share-lib-mtdframework/bin/Debug/MtdLibrary.dll.config
        BU18Screw/SharedLibraries/mtd-share-lib-mtdframework/bin/Debug/MtdMotorControl.dll.config
        BU18Screw/SharedLibraries/mtd-share-lib-mtdframework/bin/Debug/NLog.config
        BU18Screw/SharedLibraries/mtd-share-lib-mtdframework/bin/Debug/Newtonsoft.Json.xml
        BU18Screw/SharedLibraries/mtd-share-lib-mtdframework/obj/
        BU18Screw/SharedLibraries/mtd-share-lib-mtdlibrary/bin/Debug/MQTTnet.Extensions.ManagedClient.xml
        BU18Screw/SharedLibraries/mtd-share-lib-mtdlibrary/bin/Debug/MQTTnet.xml
        BU18Screw/SharedLibraries/mtd-share-lib-mtdlibrary/bin/Debug/MtdLibrary.Data.dll.config
        BU18Screw/SharedLibraries/mtd-share-lib-mtdlibrary/bin/Debug/MtdLibrary.MqttComm.dll.config
        BU18Screw/SharedLibraries/mtd-share-lib-mtdlibrary/bin/Debug/MtdLibrary.Tool.dll.config
        BU18Screw/SharedLibraries/mtd-share-lib-mtdlibrary/bin/Debug/MtdLibrary.dll.config
        BU18Screw/SharedLibraries/mtd-share-lib-mtdlibrary/bin/Debug/NLog.config
        BU18Screw/SharedLibraries/mtd-share-lib-mtdlibrary/bin/Debug/Newtonsoft.Json.xml
        BU18Screw/SharedLibraries/mtd-share-lib-mtdlibrary/obj/
        BU18Screw/SharedLibraries/mtd-share-lib-mtdstatemachine/bin/Debug/IoControl.dll.config
        BU18Screw/SharedLibraries/mtd-share-lib-mtdstatemachine/bin/Debug/MQTTnet.Extensions.ManagedClient.xml
        BU18Screw/SharedLibraries/mtd-share-lib-mtdstatemachine/bin/Debug/MQTTnet.xml
        BU18Screw/SharedLibraries/mtd-share-lib-mtdstatemachine/bin/Debug/MtdComponent.dll.config
        BU18Screw/SharedLibraries/mtd-share-lib-mtdstatemachine/bin/Debug/MtdFramework.dll.config
        BU18Screw/SharedLibraries/mtd-share-lib-mtdstatemachine/bin/Debug/MtdLibrary.Data.dll.config
        BU18Screw/SharedLibraries/mtd-share-lib-mtdstatemachine/bin/Debug/MtdLibrary.DisplayControl.Base.dll.config
        BU18Screw/SharedLibraries/mtd-share-lib-mtdstatemachine/bin/Debug/MtdLibrary.MqttComm.dll.config
        BU18Screw/SharedLibraries/mtd-share-lib-mtdstatemachine/bin/Debug/MtdLibrary.Tool.dll.config
        BU18Screw/SharedLibraries/mtd-share-lib-mtdstatemachine/bin/Debug/MtdLibrary.dll.config
        BU18Screw/SharedLibraries/mtd-share-lib-mtdstatemachine/bin/Debug/MtdMotorControl.dll.config
        BU18Screw/SharedLibraries/mtd-share-lib-mtdstatemachine/bin/Debug/MtdStateMachine.dll.config
        BU18Screw/SharedLibraries/mtd-share-lib-mtdstatemachine/bin/Debug/NLog.config
        BU18Screw/SharedLibraries/mtd-share-lib-mtdstatemachine/bin/Debug/Newtonsoft.Json.xml
        BU18Screw/SharedLibraries/mtd-share-lib-mtdstatemachine/obj/
        BU18Screw/SharedLibraries/mtd-share-lib-robotuilibrary/RobotUiLibrary/RobotUiLibrary/bin/Debug/MQTTnet.Extensions.ManagedClient.xml
        BU18Screw/SharedLibraries/mtd-share-lib-robotuilibrary/RobotUiLibrary/RobotUiLibrary/bin/Debug/MQTTnet.xml
        BU18Screw/SharedLibraries/mtd-share-lib-robotuilibrary/RobotUiLibrary/RobotUiLibrary/bin/Debug/MathNet.Numerics.xml
        BU18Screw/SharedLibraries/mtd-share-lib-robotuilibrary/RobotUiLibrary/RobotUiLibrary/bin/Debug/MtdLibrary.Data.dll.config
        BU18Screw/SharedLibraries/mtd-share-lib-robotuilibrary/RobotUiLibrary/RobotUiLibrary/bin/Debug/MtdLibrary.DisplayControl.Base.dll.config
        BU18Screw/SharedLibraries/mtd-share-lib-robotuilibrary/RobotUiLibrary/RobotUiLibrary/bin/Debug/MtdLibrary.MqttComm.dll.config
        BU18Screw/SharedLibraries/mtd-share-lib-robotuilibrary/RobotUiLibrary/RobotUiLibrary/bin/Debug/MtdLibrary.Tool.dll.config
        BU18Screw/SharedLibraries/mtd-share-lib-robotuilibrary/RobotUiLibrary/RobotUiLibrary/bin/Debug/MtdLibrary.dll.config
        BU18Screw/SharedLibraries/mtd-share-lib-robotuilibrary/RobotUiLibrary/RobotUiLibrary/bin/Debug/NLog.config
        BU18Screw/SharedLibraries/mtd-share-lib-robotuilibrary/RobotUiLibrary/RobotUiLibrary/bin/Debug/Newtonsoft.Json.xml
        BU18Screw/SharedLibraries/mtd-share-lib-robotuilibrary/RobotUiLibrary/RobotUiLibrary/bin/Debug/RobotMath.dll.config
        BU18Screw/SharedLibraries/mtd-share-lib-robotuilibrary/RobotUiLibrary/RobotUiLibrary/bin/Debug/RobotUiLibrary.dll.config
        BU18Screw/SharedLibraries/mtd-share-lib-robotuilibrary/RobotUiLibrary/RobotUiLibrary/obj/

nothing added to commit but untracked files present (use "git add" to track)
PS D:\Source_code> tree /F     BU18Screw/SharedLibraries/mtd-share-lib-mtdstatemachine/obj/
列出磁碟區 新增磁碟區 的資料夾 PATH
磁碟區序號為 9C13-CF64
D:\SOURCE_CODE\BU18SCREW\SHAREDLIBRARIES\MTD-SHARE-LIB-MTDSTATEMACHINE\OBJ
├─Debug
│  │  .NETFramework,Version=v4.5.2.AssemblyAttributes.cs
│  │  .NETFramework,Version=v4.7.2.AssemblyAttributes.cs
│  │  AutoProcess.ThreadStepRunUI.resources
│  │  DesignTimeResolveAssemblyReferencesInput.cache
│  │  MtdStateMachine.csproj.AssemblyReference.cache
│  │  MtdStateMachine.csproj.CopyComplete
│  │  MtdStateMachine.csproj.CoreCompileInputs.cache
│  │  MtdStateMachine.csproj.FileListAbsolute.txt
│  │  MtdStateMachine.csproj.GenerateResource.cache
│  │  MtdStateMachine.dll
│  │  MtdStateMachine.pdb
│  │  MtdStateMachine.Properties.Resources.resources
│  │  MtdStateMachine.Resources.ThreadStepRunUI.en-US.resources
│  │  MtdStateMachine.Resources.ThreadStepRunUI.zh-TW.resources
│  │
│  ├─en-US
│  │      MtdStateMachine.resources.dll
│  │
│  ├─TempPE
│  │      Properties.Resources.Designer.cs.dll
│  │
│  └─zh-TW
│          MtdStateMachine.resources.dll
│
├─Release
│  │  .NETFramework,Version=v4.7.2.AssemblyAttributes.cs
│  │  build.force
│  │
│  └─TempPE
│          Properties.Resources.Designer.cs.dll
│
└─VirtualIO
    │  .NETFramework,Version=v4.7.2.AssemblyAttributes.cs
    │  DesignTimeResolveAssemblyReferencesInput.cache
    │  MtdStateMachine.csproj.FileListAbsolute.txt
    │
    ├─en-US
    ├─TempPE
    │      Properties.Resources.Designer.cs.dll
    │
    └─zh-TW
```