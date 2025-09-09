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


主管，跟你說個事。下禮拜三（9/17）下午我請假，大概會從 13:30 開始。

因為下午要搭飛機，時間有點趕，想說早上早點來把事情做完。我打算 7:30 就到公司，然後 11:30 離開。這樣一樣有做滿上午四小時，不曉得這樣可以嗎？

等我確定了再送假單給你，謝謝囉！
```