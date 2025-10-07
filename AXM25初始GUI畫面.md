我們已經充分討論過原始前輩給的C#專案檔要如何讀取`IOTable.csv`裡面的欄位來建立主程式GUI上的元件了。

目前，我們可以看到主程式上的GUI可以分成三個部分:

1. 結果資料區 (在GUI的左邊，主要顯示MsgLog)
2. 測試按鈕區 (在GUI的中間，有五個分頁，分別是主控畫面、RobotDIO、ClampDIO、Robot、單動測試)
3. 主要操作區 (在GUI的右邊，由上而下是:一個Logo圖片、以紅/綠純色切換的一個Forms.Lable、寫著「登入」的Forms.Button、寫著「復位」的Forms.Button、寫著「開始」的Forms.Button、寫著「暫停」的Forms.Button、寫著「離開」的Forms.Button。

我想要跟你討論要怎麼修改「測試按鈕區」的五個分頁，讓上面的按鈕能夠符合我們的終極目標。

好消息是，因為MSVS可以用可視化的方式新增或刪除拉動元件，所以你這次完全不用再動腦產生程式碼，只要先幫我規劃GUI上要有那些元件，再連動`IOTable.csv`裡面的欄位來修改就好。

首先是主控畫面，它包含了:

1. * 產品名稱
1. * 線別
1. * 站別
1. * 總數
1. * 良品
1. * 不良品
1. * 數目清零(包含Fail類型和數量)
1. * 速度模式(包含低速和高速)

再來是RobotDIO畫面，它包含了:

1. inputSensor(CheckCable/Shell/PCB)、夾爪夾(開/夾)
2. 其他(測試次數設定/完成次數)
3. HandShake(ClampOnPickPos/ShelllsReady/PCBIsReady/ReadyToPickON/ReadyToPlaceO/ReadyToInsertO)
4. 手臂開始訊號(checkList)
5. 門檢
6. 急停
7. 總氣壓檢知

再來是ClampDIO畫面，它包含了:

1. inputSensor(OPReady/CheckCable/In/Out)
2. HandShake(RbReady ToPick/WaitCableON/OnPickPosON/Ready ToPlaceO)

下

Z方向下

出

X方向出

開

夾

夾爪夾

再來是Robot畫面，它包含了:

移動控制

軸座標關節座標

手臂操作

手臂釋放

手臂重新連線

-X

Y↑

X→

Z↑

+ U

+ V

+W

切換高功率

Y↓

Z↓

- U

- V

- W

回復舊點位

移動距離(mm)

0.1

移動速度(mm/sec)

01

Ο 10

10

Ο 50

Ο 100

座標顯示(mm)

現在位置點位位置

Axis

Position

座標儲存

手臂點位:

點位移動

移動模式:

點位儲存

點位上方距離(mm)

010

30

100

移動速度(%)

10

Ο 50 Ο

100

最後是單動測試，它包含了:

Robot單動測試

ThreadVarName

開啟單動功能

執行

停止

執行下一步

Clamp單動測試

開啟單動功能

執行

停止

執行下一步

請你幫我根據我的需求調整我的新GUI畫面規劃。