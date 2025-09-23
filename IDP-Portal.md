我在建置的時候遇到以下的錯誤了:

```
PS D:\> cd .\TestCsharpMotion\
PS D:\TestCsharpMotion> dotnet clean
Microsoft (R) Build Engine for .NET 16.11.2+f32259642 版
Copyright (C) Microsoft Corporation. 著作權所有，並保留一切權利。

已經開始建置於 2025/9/23 下午 05:31:00。
     1>節點 1 (Clean 目標) 上的專案 "D:\TestCsharpMotion\TestCsharpMotion.sln"。
     1>ValidateSolutionConfiguration:
         建置方案組態 "Debug|Any CPU"。
     1>專案 "D:\TestCsharpMotion\TestCsharpMotion.sln" (1) 正在節點 1 (Clean 目標) 上建置 "D:\TestCsharpMotion\TestCsharpMotion.csproj" (2)。
     2>D:\TestCsharpMotion\TestCsharpMotion.csproj(8,3): error MSB4067: 無法辨認項目 <Project> 下的項目 <Itemgroup>。
     2>專案 "D:\TestCsharpMotion\TestCsharpMotion.csproj" (Clean 目標) 建置完成 -- 失敗。
     1>專案 "D:\TestCsharpMotion\TestCsharpMotion.sln" (Clean 目標) 建置完成 -- 失敗。

建置失敗。

       "D:\TestCsharpMotion\TestCsharpMotion.sln" (Clean 目標) (1) ->
       "D:\TestCsharpMotion\TestCsharpMotion.csproj" (Clean 目標) (2) ->
         D:\TestCsharpMotion\TestCsharpMotion.csproj(8,3): error MSB4067: 無法辨認項目 <Project> 下的項目 <Itemgroup>。

    0 個警告
    1 個錯誤

經過時間 00:00:00.69
```

目前，我的專案內容架構如下:

```

PS D:\TestCsharpMotion> tree /F
列出磁碟區 新增磁碟區 的資料夾 PATH
磁碟區序號為 9C13-CF64
D:.
│  README.md
│  TestCsharpMotion.csproj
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
├─SharedLibraries
│  └─Camera
│          AutoInitialCCD.cs
│          PylonCamera_V62.cs
│
└─TestCsharpMotion
    │  ArmController.cs
    │  Program.cs
    │  SensorManager.cs
    │  StateMachine.cs
    │
    ├─bin
    │  └─Debug
    │      └─net5.0
    │          │  TestCsharpMotion.deps.json
    │          │  TestCsharpMotion.dll
    │          │  TestCsharpMotion.exe
    │          │  TestCsharpMotion.pdb
    │          │  TestCsharpMotion.runtimeconfig.dev.json
    │          │  TestCsharpMotion.runtimeconfig.json
    │          │
    │          └─ref
    │                  TestCsharpMotion.dll
    │
    └─obj
        │  project.assets.json
        │  project.nuget.cache
        │  TestCsharpMotion.csproj.nuget.dgspec.json
        │  TestCsharpMotion.csproj.nuget.g.props
        │  TestCsharpMotion.csproj.nuget.g.targets
        │
        └─Debug
            └─net5.0
                │  apphost.exe
                │  TestCsharpMotion.AssemblyInfoInputs.cache
                │  TestCsharpMotion.assets.cache
                │  TestCsharpMotion.csproj.AssemblyReference.cache
                │  TestCsharpMotion.csproj.CoreCompileInputs.cache
                │  TestCsharpMotion.csproj.FileListAbsolute.txt
                │  TestCsharpMotion.dll
                │  TestCsharpMotion.GeneratedMSBuildEditorConfig.editorconfig
                │  TestCsharpMotion.genruntimeconfig.cache
                │  TestCsharpMotion.pdb
                │
                └─ref
                        TestCsharpMotion.dll

```

我的`TestCsharpMotion.csproj`內容如下:

```
<Project Sdk="Microsoft.NET.Sdk">

  <PropertyGroup>
    <OutputType>Exe</OutputType>
    <TargetFramework>net5.0</TargetFramework>
  </PropertyGroup>

  <Itemgroup>
    <Reference Include="Basler.Pylon">
          <HintPath>C:\Program Files\Basler\pylon 6\Development\Assemblies\Basler.Pylon\x64\Basler.Pylon.dll</HintPath>
          <Private>true</Private>
    </Reference>
        <None Include="C:\Program Files\Basler\pylon 6\Runtime\x64\PylonBase_v8_0.dll">
          <CopyToOutputDirectory>PreserveNewest</CopyToOutputDirectory>
        </None>
        <None Include="C:\Program Files\Basler\pylon 6\Runtime\x64\PylonC_v8_0.dll">
          <CopyToOutputDirectory>PreserveNewest</CopyToOutputDirectory>
        </None>
        <None Include="C:\Program Files\Basler\pylon 6\Runtime\x64\PylonCamEmu_v8_0_TL.dll">
          <CopyToOutputDirectory>PreserveNewest</CopyToOutputDirectory>
        </None>
    <Compile Include="SharedLibraries\Camera\AutoInitialCCD.cs" />
    <Compile Include="SharedLibraries\Camera\PylonCamera_V62.cs" />
  </Itemgroup>

</Project>
```

究竟是哪裡寫錯了?