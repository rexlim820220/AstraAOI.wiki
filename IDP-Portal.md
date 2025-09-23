</Project>
PS D:\TestCsharpMotion> dotnet clean
Microsoft (R) Build Engine for .NET 16.11.2+f32259642 版
Copyright (C) Microsoft Corporation. 著作權所有，並保留一切權利。

已經開始建置於 2025/9/23 下午 05:34:49。
     1>節點 1 (Clean 目標) 上的專案 "D:\TestCsharpMotion\TestCsharpMotion.sln"。
     1>ValidateSolutionConfiguration:
         建置方案組態 "Debug|Any CPU"。
     1>專案 "D:\TestCsharpMotion\TestCsharpMotion.sln" (1) 正在節點 1 (Clean 目標) 上建置 "D:\TestCsharpMotion\TestCsharpMotion.csproj" (2)。
     2>C:\Program Files\dotnet\sdk\5.0.408\Sdks\Microsoft.NET.Sdk\targets\Microsoft.NET.Sdk.DefaultItems.Shared.targets(190,5): error NETSDK1022: 包含 'Compile' 個重複的項目。根據預設，.NET SDK 會包含來自您專案目錄的 'Compile' 個項目。您可以從專案檔移除這些項目，或若想要在專案檔中明確地納入這些項目，也可以將 'EnableDefaultCompileItems' 屬性設定為 'false'。如需詳細資訊，請參閱 https://aka.ms/sdkimplicititems。重複的項目為: 'SharedLibraries\Camera\AutoInitialCCD.cs'; 'SharedLibraries\Camera\PylonCamera_V62.cs' [D:\TestCsharpMotion\TestCsharpMotion.csproj]
     2>專案 "D:\TestCsharpMotion\TestCsharpMotion.csproj" (Clean 目標) 建置完成 -- 失敗。
     1>專案 "D:\TestCsharpMotion\TestCsharpMotion.sln" (Clean 目標) 建置完成 -- 失敗。

建置失敗。

       "D:\TestCsharpMotion\TestCsharpMotion.sln" (Clean 目標) (1) ->
       "D:\TestCsharpMotion\TestCsharpMotion.csproj" (Clean 目標) (2) ->
       (CheckForDuplicateItems 目標) ->
         C:\Program Files\dotnet\sdk\5.0.408\Sdks\Microsoft.NET.Sdk\targets\Microsoft.NET.Sdk.DefaultItems.Shared.targets(190,5): error NETSDK1022: 包含 'Compile' 個重複的項目。根據預設，.NET SDK 會包含來自您專案目錄的 'Compile' 個項目。您可以從專案檔移除這些項目，或若想要在專案檔中明確地納入這些項目，也可以將 'EnableDefaultCompileItems' 屬性設定為 'false'。如需詳細資訊，請參閱 https://aka.ms/sdkimplicititems。重複的項目為: 'SharedLibraries\Camera\AutoInitialCCD.cs'; 'SharedLibraries\Camera\PylonCamera_V62.cs' [D:\TestCsharpMotion\TestCsharpMotion.csproj]

    0 個警告
    1 個錯誤
