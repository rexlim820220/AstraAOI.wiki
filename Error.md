我目前在透過`dotnet`build code時，遇到以下的錯誤:
```
PS D:\astra_aoi\AstraAOI> dotnet restore
D:\astra_aoi\AstraAOI\AstraAOI.csproj : error NU1202: 封裝 Microsoft.NET.Test.Sdk 17.14.1 與 net80-windows (.NETFramework,Version=v8.0,Profile=windows) 不相容。 封裝 Microsoft.NET.Test.Sdk 17.14.1 支援:
D:\astra_aoi\AstraAOI\AstraAOI.csproj : error NU1202:   - native (native,Version=v0.0)
D:\astra_aoi\AstraAOI\AstraAOI.csproj : error NU1202:   - net462 (.NETFramework,Version=v4.6.2)
D:\astra_aoi\AstraAOI\AstraAOI.csproj : error NU1202:   - net80 (.NETFramework,Version=v8.0)
D:\astra_aoi\AstraAOI\AstraAOI.csproj : error NU1202: 封裝 System.Drawing.Common 9.0.8 與 net80-windows (.NETFramework,Version=v8.0,Profile=windows) 不相容。 封裝 System.Drawing.Common 9.0.8 支援:
D:\astra_aoi\AstraAOI\AstraAOI.csproj : error NU1202:   - monoandroid10 (MonoAndroid,Version=v1.0)
D:\astra_aoi\AstraAOI\AstraAOI.csproj : error NU1202:   - monotouch10 (MonoTouch,Version=v1.0)
D:\astra_aoi\AstraAOI\AstraAOI.csproj : error NU1202:   - net462 (.NETFramework,Version=v4.6.2)
D:\astra_aoi\AstraAOI\AstraAOI.csproj : error NU1202:   - net80 (.NETFramework,Version=v8.0)
D:\astra_aoi\AstraAOI\AstraAOI.csproj : error NU1202:   - net90 (.NETFramework,Version=v9.0)
D:\astra_aoi\AstraAOI\AstraAOI.csproj : error NU1202:   - netstandard2.0 (.NETStandard,Version=v2.0)
D:\astra_aoi\AstraAOI\AstraAOI.csproj : error NU1202:   - xamarinios10 (Xamarin.iOS,Version=v1.0)
D:\astra_aoi\AstraAOI\AstraAOI.csproj : error NU1202:   - xamarinmac20 (Xamarin.Mac,Version=v2.0)
D:\astra_aoi\AstraAOI\AstraAOI.csproj : error NU1202:   - xamarintvos10 (Xamarin.TVOS,Version=v1.0)
D:\astra_aoi\AstraAOI\AstraAOI.csproj : error NU1202:   - xamarinwatchos10 (Xamarin.WatchOS,Version=v1.0)
D:\astra_aoi\AstraAOI\AstraAOI.csproj : error NU1202: 封裝 xunit.runner.visualstudio 3.1.4 與 net80-windows (.NETFramework,Version=v8.0,Profile=windows) 不相容。 封裝 xunit.runner.visualstudio 3.1.4 支援:
D:\astra_aoi\AstraAOI\AstraAOI.csproj : error NU1202:   - net472 (.NETFramework,Version=v4.7.2)
D:\astra_aoi\AstraAOI\AstraAOI.csproj : error NU1202:   - net80 (.NETFramework,Version=v8.0)
D:\astra_aoi\AstraAOI\AstraAOI.csproj : error NU1202: 封裝 xunit.assert 2.9.3 與 net80-windows (.NETFramework,Version=v8.0,Profile=windows) 不相容。 封裝 xunit.assert 2.9.3 支援:
D:\astra_aoi\AstraAOI\AstraAOI.csproj : error NU1202:   - net60 (.NETFramework,Version=v6.0)
D:\astra_aoi\AstraAOI\AstraAOI.csproj : error NU1202:   - netstandard1.1 (.NETStandard,Version=v1.1)
D:\astra_aoi\AstraAOI\AstraAOI.csproj : error NU1202: 封裝 xunit.extensibility.core 2.9.3 與 net80-windows (.NETFramework,Version=v8.0,Profile=windows) 不相容。 封裝 xunit.extensibility.core 2.9.3 支援:
D:\astra_aoi\AstraAOI\AstraAOI.csproj : error NU1202:   - net452 (.NETFramework,Version=v4.5.2)
D:\astra_aoi\AstraAOI\AstraAOI.csproj : error NU1202:   - netstandard1.1 (.NETStandard,Version=v1.1)
D:\astra_aoi\AstraAOI\AstraAOI.csproj : error NU1202: 封裝 xunit.extensibility.execution 2.9.3 與 net80-windows (.NETFramework,Version=v8.0,Profile=windows) 不相容。 封裝 xunit.extensibility.execution 2.9.3 支援:
D:\astra_aoi\AstraAOI\AstraAOI.csproj : error NU1202:   - net452 (.NETFramework,Version=v4.5.2)
D:\astra_aoi\AstraAOI\AstraAOI.csproj : error NU1202:   - netstandard1.1 (.NETStandard,Version=v1.1)
  D:\astra_aoi\AstraAOI\AstraAOI.csproj 的還原於 111.5 ms 失敗。
PS D:\astra_aoi\AstraAOI> dotnet build
Microsoft (R) Build Engine for .NET Core 16.3.2+e481bbf88 版
Copyright (C) Microsoft Corporation. 著作權所有，並保留一切權利。

D:\astra_aoi\AstraAOI\AstraAOI.csproj : error NU1202: 封裝 Microsoft.NET.Test.Sdk 17.14.1 與 net80-windows (.NETFramework,Version=v8.0,Profile=windows) 不相容。 封裝 Microsoft.NET.Test.Sdk 17.14.1 支援:
D:\astra_aoi\AstraAOI\AstraAOI.csproj : error NU1202:   - native (native,Version=v0.0)
D:\astra_aoi\AstraAOI\AstraAOI.csproj : error NU1202:   - net462 (.NETFramework,Version=v4.6.2)
D:\astra_aoi\AstraAOI\AstraAOI.csproj : error NU1202:   - net80 (.NETFramework,Version=v8.0)
D:\astra_aoi\AstraAOI\AstraAOI.csproj : error NU1202: 封裝 System.Drawing.Common 9.0.8 與 net80-windows (.NETFramework,Version=v8.0,Profile=windows) 不相容。 封裝 System.Drawing.Common 9.0.8 支援:
D:\astra_aoi\AstraAOI\AstraAOI.csproj : error NU1202:   - monoandroid10 (MonoAndroid,Version=v1.0)
D:\astra_aoi\AstraAOI\AstraAOI.csproj : error NU1202:   - monotouch10 (MonoTouch,Version=v1.0)
D:\astra_aoi\AstraAOI\AstraAOI.csproj : error NU1202:   - net462 (.NETFramework,Version=v4.6.2)
D:\astra_aoi\AstraAOI\AstraAOI.csproj : error NU1202:   - net80 (.NETFramework,Version=v8.0)
D:\astra_aoi\AstraAOI\AstraAOI.csproj : error NU1202:   - net90 (.NETFramework,Version=v9.0)
D:\astra_aoi\AstraAOI\AstraAOI.csproj : error NU1202:   - netstandard2.0 (.NETStandard,Version=v2.0)
D:\astra_aoi\AstraAOI\AstraAOI.csproj : error NU1202:   - xamarinios10 (Xamarin.iOS,Version=v1.0)
D:\astra_aoi\AstraAOI\AstraAOI.csproj : error NU1202:   - xamarinmac20 (Xamarin.Mac,Version=v2.0)
D:\astra_aoi\AstraAOI\AstraAOI.csproj : error NU1202:   - xamarintvos10 (Xamarin.TVOS,Version=v1.0)
D:\astra_aoi\AstraAOI\AstraAOI.csproj : error NU1202:   - xamarinwatchos10 (Xamarin.WatchOS,Version=v1.0)
D:\astra_aoi\AstraAOI\AstraAOI.csproj : error NU1202: 封裝 xunit.runner.visualstudio 3.1.4 與 net80-windows (.NETFramework,Version=v8.0,Profile=windows) 不相容。 封裝 xunit.runner.visualstudio 3.1.4 支援:
D:\astra_aoi\AstraAOI\AstraAOI.csproj : error NU1202:   - net472 (.NETFramework,Version=v4.7.2)
D:\astra_aoi\AstraAOI\AstraAOI.csproj : error NU1202:   - net80 (.NETFramework,Version=v8.0)
D:\astra_aoi\AstraAOI\AstraAOI.csproj : error NU1202: 封裝 xunit.assert 2.9.3 與 net80-windows (.NETFramework,Version=v8.0,Profile=windows) 不相容。 封裝 xunit.assert 2.9.3 支援:
D:\astra_aoi\AstraAOI\AstraAOI.csproj : error NU1202:   - net60 (.NETFramework,Version=v6.0)
D:\astra_aoi\AstraAOI\AstraAOI.csproj : error NU1202:   - netstandard1.1 (.NETStandard,Version=v1.1)
D:\astra_aoi\AstraAOI\AstraAOI.csproj : error NU1202: 封裝 xunit.extensibility.core 2.9.3 與 net80-windows (.NETFramework,Version=v8.0,Profile=windows) 不相容。 封裝 xunit.extensibility.core 2.9.3 支援:
D:\astra_aoi\AstraAOI\AstraAOI.csproj : error NU1202:   - net452 (.NETFramework,Version=v4.5.2)
D:\astra_aoi\AstraAOI\AstraAOI.csproj : error NU1202:   - netstandard1.1 (.NETStandard,Version=v1.1)
D:\astra_aoi\AstraAOI\AstraAOI.csproj : error NU1202: 封裝 xunit.extensibility.execution 2.9.3 與 net80-windows (.NETFramework,Version=v8.0,Profile=windows) 不相容。 封裝 xunit.extensibility.execution 2.9.3 支援:
D:\astra_aoi\AstraAOI\AstraAOI.csproj : error NU1202:   - net452 (.NETFramework,Version=v4.5.2)
D:\astra_aoi\AstraAOI\AstraAOI.csproj : error NU1202:   - netstandard1.1 (.NETStandard,Version=v1.1)
  D:\astra_aoi\AstraAOI\AstraAOI.csproj 的還原於 102.63 ms 失敗。

建置失敗。

D:\astra_aoi\AstraAOI\AstraAOI.csproj : error NU1202: 封裝 Microsoft.NET.Test.Sdk 17.14.1 與 net80-windows (.NETFramework,Version=v8.0,Profile=windows) 不相容。 封裝 Microsoft.NET.Test.Sdk 17.14.1 支援:
D:\astra_aoi\AstraAOI\AstraAOI.csproj : error NU1202:   - native (native,Version=v0.0)
D:\astra_aoi\AstraAOI\AstraAOI.csproj : error NU1202:   - net462 (.NETFramework,Version=v4.6.2)
D:\astra_aoi\AstraAOI\AstraAOI.csproj : error NU1202:   - net80 (.NETFramework,Version=v8.0)
D:\astra_aoi\AstraAOI\AstraAOI.csproj : error NU1202: 封裝 System.Drawing.Common 9.0.8 與 net80-windows (.NETFramework,Version=v8.0,Profile=windows) 不相容。 封裝 System.Drawing.Common 9.0.8 支援:
D:\astra_aoi\AstraAOI\AstraAOI.csproj : error NU1202:   - monoandroid10 (MonoAndroid,Version=v1.0)
D:\astra_aoi\AstraAOI\AstraAOI.csproj : error NU1202:   - monotouch10 (MonoTouch,Version=v1.0)
D:\astra_aoi\AstraAOI\AstraAOI.csproj : error NU1202:   - net462 (.NETFramework,Version=v4.6.2)
D:\astra_aoi\AstraAOI\AstraAOI.csproj : error NU1202:   - net80 (.NETFramework,Version=v8.0)
D:\astra_aoi\AstraAOI\AstraAOI.csproj : error NU1202:   - net90 (.NETFramework,Version=v9.0)
D:\astra_aoi\AstraAOI\AstraAOI.csproj : error NU1202:   - netstandard2.0 (.NETStandard,Version=v2.0)
D:\astra_aoi\AstraAOI\AstraAOI.csproj : error NU1202:   - xamarinios10 (Xamarin.iOS,Version=v1.0)
D:\astra_aoi\AstraAOI\AstraAOI.csproj : error NU1202:   - xamarinmac20 (Xamarin.Mac,Version=v2.0)
D:\astra_aoi\AstraAOI\AstraAOI.csproj : error NU1202:   - xamarintvos10 (Xamarin.TVOS,Version=v1.0)
D:\astra_aoi\AstraAOI\AstraAOI.csproj : error NU1202:   - xamarinwatchos10 (Xamarin.WatchOS,Version=v1.0)
D:\astra_aoi\AstraAOI\AstraAOI.csproj : error NU1202: 封裝 xunit.runner.visualstudio 3.1.4 與 net80-windows (.NETFramework,Version=v8.0,Profile=windows) 不相容。 封裝 xunit.runner.visualstudio 3.1.4 支援:
D:\astra_aoi\AstraAOI\AstraAOI.csproj : error NU1202:   - net472 (.NETFramework,Version=v4.7.2)
D:\astra_aoi\AstraAOI\AstraAOI.csproj : error NU1202:   - net80 (.NETFramework,Version=v8.0)
D:\astra_aoi\AstraAOI\AstraAOI.csproj : error NU1202: 封裝 xunit.assert 2.9.3 與 net80-windows (.NETFramework,Version=v8.0,Profile=windows) 不相容。 封裝 xunit.assert 2.9.3 支援:
D:\astra_aoi\AstraAOI\AstraAOI.csproj : error NU1202:   - net60 (.NETFramework,Version=v6.0)
D:\astra_aoi\AstraAOI\AstraAOI.csproj : error NU1202:   - netstandard1.1 (.NETStandard,Version=v1.1)
D:\astra_aoi\AstraAOI\AstraAOI.csproj : error NU1202: 封裝 xunit.extensibility.core 2.9.3 與 net80-windows (.NETFramework,Version=v8.0,Profile=windows) 不相容。 封裝 xunit.extensibility.core 2.9.3 支援:
D:\astra_aoi\AstraAOI\AstraAOI.csproj : error NU1202:   - net452 (.NETFramework,Version=v4.5.2)
D:\astra_aoi\AstraAOI\AstraAOI.csproj : error NU1202:   - netstandard1.1 (.NETStandard,Version=v1.1)
D:\astra_aoi\AstraAOI\AstraAOI.csproj : error NU1202: 封裝 xunit.extensibility.execution 2.9.3 與 net80-windows (.NETFramework,Version=v8.0,Profile=windows) 不相容。 封裝 xunit.extensibility.execution 2.9.3 支援:
D:\astra_aoi\AstraAOI\AstraAOI.csproj : error NU1202:   - net452 (.NETFramework,Version=v4.5.2)
D:\astra_aoi\AstraAOI\AstraAOI.csproj : error NU1202:   - netstandard1.1 (.NETStandard,Version=v1.1)
    0 個警告
    6 個錯誤

```
由於我目前使用的MSVS是2019年的版本，因此我已經降級.NET SDK至3.0，就會跑出這些問題。如果我將.NET SDK升級至5.0，上述的問題可以被避免嗎?