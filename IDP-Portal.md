好了，我現在成功引用了SharedLibaries裡面的`AutoInitialCCD.cs`和`PylonCamera_V62.cs`，針對我們的目標(手臂需要將放在位置A的物品夾起來, 移動到位置B,  相機拍照後, 再移動到位置C, 把物品放下
接著報警請人員拿走位置C上的物品, 
重複上述動作
 )，進行了模擬。以下是我的執行結果:

```
PS D:\TestCsharpMotion> dotnet run
=== TestSensorVision Simulation Started ===
夾爪夾取物品
手臂移動到位置 B
相機拍照完成
手臂移動到位置 C
夾爪放下物品
位置C有物品，觸發警報！
請人員取走物品...
夾爪夾取物品
手臂移動到位置 B
相機拍照完成
手臂移動到位置 C
夾爪放下物品
位置C有物品，觸發警報！
請人員取走物品...
夾爪夾取物品
手臂移動到位置 B
相機拍照完成
手臂移動到位置 C
夾爪放下物品
位置C有物品，觸發警報！
```
由於目前還沒有UI，我先透過Console.Write的方式將訊息輸出。請幫我撰寫一個簡訊給哥，告訴她我今天的進度，和我明天的目標(引入更多SharedLibraries內的functions)。