```
PS D:\astra_aoi> cd .\AstraAOI\
PS D:\astra_aoi\AstraAOI> dotnet run
C:\Program Files\dotnet\sdk\8.0.413\Sdks\Microsoft.NET.Sdk\targets\Microsoft.NET.TargetFrameworkInference.targets(166,5
): error NETSDK1045: 目前的 .NET SDK 不支援將 .NET 9.0 設定為目標。請將 .NET 8.0 或更低版本設定為目標，或是使用支援 .NET 9.0 的 .NET SDK 版本。若要下載 .NET SD
K，請至 https://aka.ms/dotnet/download [D:\astra_aoi\AstraAOI\AstraAOI.csproj]

建置失敗。請修正建置錯誤後，再執行一次。
PS D:\astra_aoi\AstraAOI> dotent build
dotent : 無法辨識 'dotent' 詞彙是否為 Cmdlet、函數、指令檔或可執行程式的名稱。請檢查名稱拼字是否正確，如果包含路徑的話
，請確認路徑是否正確，然後再試一次。
位於 線路:1 字元:1
+ dotent build
+ ~~~~~~
    + CategoryInfo          : ObjectNotFound: (dotent:String) [], CommandNotFoundException
    + FullyQualifiedErrorId : CommandNotFoundException

PS D:\astra_aoi\AstraAOI> dotent new console --force
dotent : 無法辨識 'dotent' 詞彙是否為 Cmdlet、函數、指令檔或可執行程式的名稱。請檢查名稱拼字是否正確，如果包含路徑的話
，請確認路徑是否正確，然後再試一次。
位於 線路:1 字元:1
+ dotent new console --force
+ ~~~~~~
    + CategoryInfo          : ObjectNotFound: (dotent:String) [], CommandNotFoundException
    + FullyQualifiedErrorId : CommandNotFoundException

PS D:\astra_aoi\AstraAOI>
```