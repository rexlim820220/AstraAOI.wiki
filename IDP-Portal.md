我目前在透過dotnet編譯我的新專案，該專案是由別人寫好並在他的電腦上執行過的。但是不知為何，跑到我的電腦上執行後，就不行了。以下是錯誤的內容:

```
PS D:\AXM25組裝機\AXM_AssemMachine0923_1> dotnet build
Microsoft (R) Build Engine for .NET 16.11.2+f32259642 版
Copyright (C) Microsoft Corporation. 著作權所有，並保留一切權利。

  正在判斷要還原的專案...
  沒有任何動作可執行。指定的專案皆未包含可還原的套件。
  AdvMotProject -> D:\AXM25組裝機\AXM_AssemMachine0923_1\ShareLibraries\AdvMotProject\bin\Debug\AdvMotProject.dll
  MtdLibrary.Tool -> D:\AXM25組裝機\AXM_AssemMachine0923_1\ShareLibraries\MtdLibrary.Tool\bin\Debug\MtdLibrary.Tool.dll
  MtdLibrary.Data -> D:\AXM25組裝機\AXM_AssemMachine0923_1\ShareLibraries\MtdLibrary.Data\bin\Debug\MtdLibrary.Data.dll
  MtdLibrary.DisplayControl.Base -> D:\AXM25組裝機\AXM_AssemMachine0923_1\ShareLibraries\MtdLibrary.DisplayControl.Base\bin\Debug\MtdLibrary.DisplayControl.Base.dll
  MtdLibrary.MqttComm -> D:\AXM25組裝機\AXM_AssemMachine0923_1\ShareLibraries\MtdLibrary.MqttComm\bin\Debug\MtdLibrary.MqttComm.dll
C:\Program Files\dotnet\sdk\5.0.408\Microsoft.Common.CurrentVersion.targets(3747,5): error MSB4062: 無法從組件 Microsoft.Build.Tasks.Core, Version=15.1.0.0, Culture=neutral, PublicKeyToken=b03f5f7f11d50a3a 載入 "Microsoft.Build.Tasks.AL" 工作。 請確認 <UsingTask> 宣告正確、該組件和其所有相依性都可使用，以及該工作包含一個實作 Microsoft.Build.Framework.ITask 的公用類別。 [D:\AXM25組裝機\AXM_AssemMachine0923_1\ShareLibraries\MtdElectricGripper\MtdElectricGripper.csproj]
D:\AXM25組裝機\AXM_AssemMachine0923_1\ShareLibraries\MtdElectricCylinder\Modbus\ElecCylinderModbus.cs(245,25): warning CS0219: 已指派變數 'size'，但是從未使用過它的值 [D:\AXM25組
裝機\AXM_AssemMachine0923_1\ShareLibraries\MtdElectricCylinder\MtdElectricCylinder.csproj]
  MtdElectricCylinder -> D:\AXM25組裝機\AXM_AssemMachine0923_1\ShareLibraries\MtdElectricCylinder\bin\Debug\MtdElectricCylinder.dll
C:\Program Files\dotnet\sdk\5.0.408\Microsoft.Common.CurrentVersion.targets(3747,5): error MSB4062: 無法從組件 Microsoft.Build.Tasks.Core, Version=15.1.0.0, Culture=neutral, PublicKeyToken=b03f5f7f11d50a3a 載入 "Microsoft.Build.Tasks.AL" 工作。 請確認 <UsingTask> 宣告正確、該組件和其所有相依性都可使用，以及該工作包含一個實作 Microsoft.Build.Framework.ITask 的公用類別。 [D:\AXM25組裝機\AXM_AssemMachine0923_1\ShareLibraries\MtdMotorControl\MtdMotorControl.csproj]
C:\Program Files\dotnet\sdk\5.0.408\Microsoft.Common.CurrentVersion.targets(3162,5): error MSB3823: 非字串資源需要屬性 GenerateResourceUsePreserializedResources 設定為 true。 [D:\AXM25組裝機\AXM_AssemMachine0923_1\ShareLibraries\mtd-share-lib-mtdlibrary\MtdLibrary.csproj]
C:\Program Files\dotnet\sdk\5.0.408\Microsoft.Common.CurrentVersion.targets(3162,5): error MSB3822: 非字串資源在執行階段需要 System.Resources.Extensions 組件，但在這個專案的參考中找不到它。 [D:\AXM25組裝機\AXM_AssemMachine0923_1\ShareLibraries\mtd-share-lib-mtdlibrary\MtdLibrary.csproj]
C:\Program Files\dotnet\sdk\5.0.408\Microsoft.Common.CurrentVersion.targets(3162,5): error MSB3823: 非字串資源需要屬性 GenerateResourceUsePreserializedResources 設定為 true。 [D:\AXM25組裝機\AXM_AssemMachine0923_1\ShareLibraries\mtd-share-lib-mtdlibrary\MtdLibrary.csproj]
C:\Program Files\dotnet\sdk\5.0.408\Microsoft.Common.CurrentVersion.targets(3162,5): error MSB3822: 非字串資源在執行階段需要 System.Resources.Extensions 組件，但在這個專案的參考中找不到它。 [D:\AXM25組裝機\AXM_AssemMachine0923_1\ShareLibraries\mtd-share-lib-mtdlibrary\MtdLibrary.csproj]
C:\Program Files\dotnet\sdk\5.0.408\Microsoft.Common.CurrentVersion.targets(3162,5): error MSB3823: 非字串資源需要屬性 GenerateResourceUsePreserializedResources 設定為 true。 [D:\AXM25組裝機\AXM_AssemMachine0923_1\ShareLibraries\mtd-share-lib-mtdlibrary\MtdLibrary.csproj]
C:\Program Files\dotnet\sdk\5.0.408\Microsoft.Common.CurrentVersion.targets(3162,5): error MSB3822: 非字串資源在執行階段需要 System.Resources.Extensions 組件，但在這個專案的參考中找不到它。 [D:\AXM25組裝機\AXM_AssemMachine0923_1\ShareLibraries\mtd-share-lib-mtdlibrary\MtdLibrary.csproj]

建置失敗。

D:\AXM25組裝機\AXM_AssemMachine0923_1\ShareLibraries\MtdElectricCylinder\Modbus\ElecCylinderModbus.cs(245,25): warning CS0219: 已指派變數 'size'，但是從未使用過它的值 [D:\AXM25組
裝機\AXM_AssemMachine0923_1\ShareLibraries\MtdElectricCylinder\MtdElectricCylinder.csproj]
C:\Program Files\dotnet\sdk\5.0.408\Microsoft.Common.CurrentVersion.targets(3747,5): error MSB4062: 無法從組件 Microsoft.Build.Tasks.Core, Version=15.1.0.0, Culture=neutral, PublicKeyToken=b03f5f7f11d50a3a 載入 "Microsoft.Build.Tasks.AL" 工作。 請確認 <UsingTask> 宣告正確、該組件和其所有相依性都可使用，以及該工作包含一個實作 Microsoft.Build.Framework.ITask 的公用類別。 [D:\AXM25組裝機\AXM_AssemMachine0923_1\ShareLibraries\MtdElectricGripper\MtdElectricGripper.csproj]
C:\Program Files\dotnet\sdk\5.0.408\Microsoft.Common.CurrentVersion.targets(3747,5): error MSB4062: 無法從組件 Microsoft.Build.Tasks.Core, Version=15.1.0.0, Culture=neutral, PublicKeyToken=b03f5f7f11d50a3a 載入 "Microsoft.Build.Tasks.AL" 工作。 請確認 <UsingTask> 宣告正確、該組件和其所有相依性都可使用，以及該工作包含一個實作 Microsoft.Build.Framework.ITask 的公用類別。 [D:\AXM25組裝機\AXM_AssemMachine0923_1\ShareLibraries\MtdMotorControl\MtdMotorControl.csproj]
C:\Program Files\dotnet\sdk\5.0.408\Microsoft.Common.CurrentVersion.targets(3162,5): error MSB3823: 非字串資源需要屬性 GenerateResourceUsePreserializedResources 設定為 true。 [D:\AXM25組裝機\AXM_AssemMachine0923_1\ShareLibraries\mtd-share-lib-mtdlibrary\MtdLibrary.csproj]
C:\Program Files\dotnet\sdk\5.0.408\Microsoft.Common.CurrentVersion.targets(3162,5): error MSB3822: 非字串資源在執行階段需要 System.Resources.Extensions 組件，但在這個專案的參考中找不到它。 [D:\AXM25組裝機\AXM_AssemMachine0923_1\ShareLibraries\mtd-share-lib-mtdlibrary\MtdLibrary.csproj]
C:\Program Files\dotnet\sdk\5.0.408\Microsoft.Common.CurrentVersion.targets(3162,5): error MSB3823: 非字串資源需要屬性 GenerateResourceUsePreserializedResources 設定為 true。 [D:\AXM25組裝機\AXM_AssemMachine0923_1\ShareLibraries\mtd-share-lib-mtdlibrary\MtdLibrary.csproj]
C:\Program Files\dotnet\sdk\5.0.408\Microsoft.Common.CurrentVersion.targets(3162,5): error MSB3822: 非字串資源在執行階段需要 System.Resources.Extensions 組件，但在這個專案的參考中找不到它。 [D:\AXM25組裝機\AXM_AssemMachine0923_1\ShareLibraries\mtd-share-lib-mtdlibrary\MtdLibrary.csproj]
C:\Program Files\dotnet\sdk\5.0.408\Microsoft.Common.CurrentVersion.targets(3162,5): error MSB3823: 非字串資源需要屬性 GenerateResourceUsePreserializedResources 設定為 true。 [D:\AXM25組裝機\AXM_AssemMachine0923_1\ShareLibraries\mtd-share-lib-mtdlibrary\MtdLibrary.csproj]
C:\Program Files\dotnet\sdk\5.0.408\Microsoft.Common.CurrentVersion.targets(3162,5): error MSB3822: 非字串資源在執行階段需要 System.Resources.Extensions 組件，但在這個專案的參考中找不到它。 [D:\AXM25組裝機\AXM_AssemMachine0923_1\ShareLibraries\mtd-share-lib-mtdlibrary\MtdLibrary.csproj]
    1 個警告
    8 個錯誤

經過時間 00:00:05.67
```

想請你幫我評估一下可能的錯誤原因在哪裡。