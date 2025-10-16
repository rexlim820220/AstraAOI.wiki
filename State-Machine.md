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

# 提交
git commit -m "feat(library): Add new Shared Libraries for Motor Control (mtd-share-lib-motorcontrol) and Vision Alignment (mtd-share-lib-mtdalignment)"
```

```
# 加入所有專案參數/配置檔案
git add BU18Screw_Para/CalibHelperPara/
git add BU18Screw_Para/CyberClone/
git add BU18Screw_Para/Para/Components/
git add BU18Screw_Para/Para/EpsonRobot/

# 提交
git commit -m "chore(config): Add initial project parameters including CalibHelper, CyberClone, Component INI, and Epson Robot points"
```