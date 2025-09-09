```
PS D:\astra_aoi\AstraAOI> dotnet build
  正在判斷要還原的專案...
  所有專案都在最新狀態，可進行還原。
  AstraAOI -> D:\astra_aoi\AstraAOI\bin\Debug\net8.0\AstraAOI.dll

建置成功。
    0 個警告
    0 個錯誤

經過時間 00:00:03.64
PS D:\astra_aoi\AstraAOI> dotnet run
Unhandled exception. System.Runtime.InteropServices.SEHException (0x80004005): External component has thrown an exception.
   at Pylon.CDeviceInfo.{ctor}(CDeviceInfo*)
   at Basler.Pylon.Camera..ctor()
   at Program.Main() in D:\astra_aoi\AstraAOI\Program.cs:line 7



無法開啟專案檔。.NET SDK的版本8.0.413至少需要版本為17.8.3的 MSBuild。目前可用的MSBuild 版本為16.11.6.22506。請將 global.json 中指定的.NET SDK 變更為較舊的版本,以符合目前可用的 MSBuild 版本。

主管，跟你說一聲！自從開始負責 AOI 機器手臂這個新專案後，我發現自己對自動化產線的實際運作還需要更深入了解。為了能更快上手，讓之後的規劃更貼近現場需求，我想申請下週一到三（9/15-9/17）去桃園場觀摩。這件事我也跟 Eddie 聊過，他覺得沒問題。再麻煩你確認一下，看看這樣安排有沒有什麼問題，謝謝！
```