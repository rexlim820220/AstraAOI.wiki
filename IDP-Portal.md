當然可以！以下是你原本的 `WorkflowManager.cs` 重構後的版本，改名為 `StateMachine.cs`，並導入 `enum` 狀態定義與 `switch...case` 控制流程，讓整體邏輯更清晰、更符合有限狀態機的設計。

---

### 📄 `StateMachine.cs`

```csharp
using System;

namespace TestCsharpMotion
{
    public enum MotionState
    {
        WaitForObjectAtA,
        PickFromA,
        MoveToB,
        TakePhotoAtB,
        MoveToC,
        PlaceAtC,
        AlertAndWaitClear
    }

    public class StateMachine
    {
        private MotionState currentState = MotionState.WaitForObjectAtA;

        private SensorManager sensorA = new SensorManager("A");
        private SensorManager sensorC = new SensorManager("C");
        private ArmController arm = new ArmController();
        private CameraModule camera = new CameraModule();

        public void Run()
        {
            while (true)
            {
                switch (currentState)
                {
                    case MotionState.WaitForObjectAtA:
                        if (sensorA.HasObject())
                        {
                            currentState = MotionState.PickFromA;
                        }
                        else
                        {
                            Console.WriteLine("位置A無物品，等待中...");
                            System.Threading.Thread.Sleep(1000);
                        }
                        break;

                    case MotionState.PickFromA:
                        arm.Pick();
                        currentState = MotionState.MoveToB;
                        break;

                    case MotionState.MoveToB:
                        arm.MoveTo("B");
                        currentState = MotionState.TakePhotoAtB;
                        break;

                    case MotionState.TakePhotoAtB:
                        camera.TakePhoto();
                        currentState = MotionState.MoveToC;
                        break;

                    case MotionState.MoveToC:
                        arm.MoveTo("C");
                        currentState = MotionState.PlaceAtC;
                        break;

                    case MotionState.PlaceAtC:
                        arm.Place();
                        sensorC.SetObject(); // 模擬物品已放置
                        currentState = MotionState.AlertAndWaitClear;
                        break;

                    case MotionState.AlertAndWaitClear:
                        if (sensorC.HasObject())
                        {
                            Console.WriteLine("位置C有物品，觸發警報！");
                            Console.Beep();
                            Console.WriteLine("請人員取走物品...");
                            System.Threading.Thread.Sleep(3000); // 模擬等待
                            sensorC.Clear();
                        }
                        currentState = MotionState.WaitForObjectAtA;
                        break;
                }
            }
        }
    }
}
```

---

### 📝 Git Commit Message 建議

```bash
git add .
git commit -m "Refactor WorkflowManager to StateMachine with FSM structure using switch-case"
```

或中文版本：

```bash
git commit -m "重構 WorkflowManager 為 StateMachine，導入 switch-case 的有限狀態機架構"
```

---

這樣你就有一個清晰、可維護的流程控制核心了！如果你想加上 log、狀態列印、或模擬異常狀況，我可以幫你擴充狀態機。要不要我幫你加個 `Logger.cs` 來記錄每次狀態轉換？