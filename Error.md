我想請你幫我重構`D:\TestCsharpMotion\TestCsharpMotion\StateMachine.cs`:

```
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

因為它在重構後，觸發了以下的錯誤:

|嚴重性|程式碼|說明|
|----|------|-----|
|錯誤|CS7036|未提供任何可對應到 'ArmController.ArmController(IOManager)' 之必要型式參數 'ioManager' 的引數|
|錯誤|CS0246|找不到類型或命名空間名稱 'CameraModule' (是否遺漏了 using 指示詞或組件參考?)|
|錯誤|CS0246|找不到類型或命名空間名稱 'CameraModule' (是否遺漏了 using 指示詞或組件參考?)|
