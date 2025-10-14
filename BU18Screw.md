好的，我正持續的將新的修改加入專案。以下是我為這個專案新增的內容，除了`README.md`和`.gitignore`之外，他分別對應到了`BU18Screw_Para/Para/`的基本設定檔:

```
  (use "git restore --staged <file>..." to unstage)
        modified:   .gitignore
        new file:   BU18Screw_Para/Para/AlignmentData.ini
        new file:   BU18Screw_Para/Para/ErrorTable.csv
        new file:   BU18Screw_Para/Para/IOTable.csv
        new file:   BU18Screw_Para/Para/ScrewDriverSetting.ini
        new file:   BU18Screw_Para/Para/config.ini
        modified:   README.md
```

請在確認無誤後，幫我生成一個對應的git comment。

另外，根據你早上幫我畫出來的流程圖，主管在看了之後，給了我以下的建議:

1. 復位是一個專門的流程, 不是自動化流程的一部分
2. 錯誤處理不應該接到復位
3. 鎖付流程沒看到鎖多顆螺絲(在這個專案中，總共有4顆螺絲要鎖)

自動化流程, 基本上會有一個循環, 有錯誤會根據錯誤情況讓人員選擇重試/繼續/停止
通常初步規劃上會先針對自動流程本身做規劃, 錯誤處理會針對邏輯上的錯誤(EX: 吸螺絲真空值未到)

一般流程圖會以實心圓當開始(只有一個), 空心圓內套實心圓當停止(會有多個)