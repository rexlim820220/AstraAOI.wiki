因為操控Basler Pylon的部分已經有其他人寫好了，所以我們應該是不需要「重複發明輪子」。
所有的常用函式庫都會被放在一個叫做`SharedLibrires`的目錄資料夾內。

```
PS D:\TestCsharpMotion> tree /F
列出磁碟區 新增磁碟區 的資料夾 PATH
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
    │  ArmController.cs
    │  Program.cs
    │  SensorManager.cs
    │  StateMachine.cs
    │  TestCsharpMotion.csproj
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

PS D:\TestCsharpMotion>
```
請你跟我搜尋到的內容，回答以下的問題:
1. 那些.cs檔對我們有幫助?我要怎麼呼叫並引用它們到我的專案裡?
2. 這樣的檔案架構是「完美無瑕」的嗎?我如果要引用這些現成的函示庫，是否需要自己重構，或是直接無腦引用他?
