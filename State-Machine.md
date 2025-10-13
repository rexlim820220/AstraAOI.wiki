關於通知邏輯（蜂鳴器）的部分，我有地方需要補充。我們在UI內已經定義了個OutputButton，作為蜂鳴器之用：

```
TY_AXM25_DOE\TY_AXM25_DOE\TY_AXM25Form.Designer.cs:45:            this.outputBTN_Safety_Buzzer = new IoControl.OutputButton();
TY_AXM25_DOE\TY_AXM25_DOE\TY_AXM25Form.Designer.cs:78:            this.dioPage.Controls.Add(this.outputBTN_Safety_Buzzer);
TY_AXM25_DOE\TY_AXM25_DOE\TY_AXM25Form.Designer.cs:244:            // outputBTN_Safety_Buzzer
TY_AXM25_DOE\TY_AXM25_DOE\TY_AXM25Form.Designer.cs:246:            this.outputBTN_Safety_Buzzer.Location = new System.Drawing.Point(536, 350);
TY_AXM25_DOE\TY_AXM25_DOE\TY_AXM25Form.Designer.cs:247:            this.outputBTN_Safety_Buzzer.Margin = new System.Windows.Forms.Padding(2, 2, 2, 2);
TY_AXM25_DOE\TY_AXM25_DOE\TY_AXM25Form.Designer.cs:248:            this.outputBTN_Safety_Buzzer.Name = "outputBTN_Safety_Buzzer";
TY_AXM25_DOE\TY_AXM25_DOE\TY_AXM25Form.Designer.cs:249:            this.outputBTN_Safety_Buzzer.OutputButtonText = "Safety Buzzer";
TY_AXM25_DOE\TY_AXM25_DOE\TY_AXM25Form.Designer.cs:250:            this.outputBTN_Safety_Buzzer.PulseTime = 500;
TY_AXM25_DOE\TY_AXM25_DOE\TY_AXM25Form.Designer.cs:251:            this.outputBTN_Safety_Buzzer.Size = new System.Drawing.Size(150, 30);
TY_AXM25_DOE\TY_AXM25_DOE\TY_AXM25Form.Designer.cs:252:            this.outputBTN_Safety_Buzzer.TabIndex = 54;
TY_AXM25_DOE\TY_AXM25_DOE\TY_AXM25Form.Designer.cs:351:        private IoControl.OutputButton outputBTN_Safety_Buzzer;
```

StateMachine_Buzzer.cs請改成通知期間黃燈亮，結束後恢復綠燈。另外，你的 `NotifyOperatorToRemoveItem` 方法，啟動蜂鳴器狀態機的地方也需要修改。
因為我們在Library裡面沒有`StateMachine_Buzzer`這個物件。事實上，蜂鳴器在UI的型態是IoControl.OutputButton()，就是一個DO, 只是實際發送訊號的方式不一樣,其他的DO, 寫入true的時候發送一次訊號,蜂鳴器的DO,寫入true的時候是一直發訊號(才會叫不停)

所以如果要間斷叫, 譬如叫300ms, 休息300ms, 就是像這樣的設計
```
Loop {
寫入true, 
Thread Sleep 300ms
寫入false,
Thread Sleep 300ms
}
```

現階段請你把「啟動蜂鳴器」當作是「按下一個按鈕」來實作。這個按鈕名叫`outputBTN_Safety_Buzzer`，在`namespace TY_AXM25_DOE`內。