以下是我目前TestCsharpMotion的專案結構說明

```
磁碟區序號為 9C13-CF64
D:.
│  README.md
│  TestCsharpMotion.sln
│
├─bin
│  └─Debug
│      └─net5.0
│          └─ref
├─obj
│  └─Debug
│      └─net5.0
│          │  .NETCoreApp,Version=v5.0.AssemblyAttributes.cs
│          │  TestCsharpMotion.AssemblyInfo.cs
│          │  TestCsharpMotion.AssemblyInfoInputs.cache
│          │  TestCsharpMotion.GeneratedMSBuildEditorConfig.editorconfig
│          │
│          └─ref
└─TestCsharpMotion
        ArmController.cs
        Program.cs
        SensorManager.cs
        TestCsharpMotion.csproj
        WorkflowManager.cs

```

-但是，我在按下「建置」後，還是有以下問題，使得建置無法成功。

```
PS D:\TestCsharpMotion> dotnet build
Microsoft (R) Build Engine for .NET 16.11.2+f32259642 版
Copyright (C) Microsoft Corporation. 著作權所有，並保留一切權利。

C:\Program Files\dotnet\sdk\5.0.408\NuGet.targets(290,5): error MSB3202: 找不到專案檔 "D:\TestCsharpMotion\TestCsharpMotion.csproj"。 [D:\TestCsharpMotion\TestCsharpMotion.sln]

建置失敗。

C:\Program Files\dotnet\sdk\5.0.408\NuGet.targets(290,5): error MSB3202: 找不到專案檔 "D:\TestCsharpMotion\TestCsharpMotion.csproj"。 [D:\TestCsharpMotion\TestCsharpMotion.sln]
    0 個警告
    1 個錯誤

經過時間 00:00:00.24
```

請幫我修正後，生成對應的git comment。