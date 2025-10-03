git commit -m "Fix config.ini encoding and path to resolve missing section error"

絕對可以！你現在看到的那些檔案（`.exe`, `.dll`, `.pdb`, `.log`, `obj/`, `bin/` 等）都是編譯產物或執行時生成的檔案，**不應該加入版本控制**。以下是一份適用於 C#/.NET 專案的 `.gitignore`，可以幫你乾淨地忽略這些內容：

---

### 📄 `.gitignore` 建議內容

```gitignore
# Build artifacts
bin/
obj/
*.exe
*.dll
*.pdb
*.cache
*.log
*.config
*.db
*.csv
*.json
*.xml
*.resources
*.user
*.vspscc
*.csproj.user
*.csproj.CopyComplete
*.csproj.FileListAbsolute.txt
*.csproj.CoreCompileInputs.cache
*.csproj.GenerateResource.cache
*.csproj.AssemblyReference.cache

# Debug folders and logs
Debug/
Release/
*.log
RawData/
*.TestLog/
*.BigDataTestLog/

# NuGet packages
*.nupkg
packages/
*.nuspec

# Visual Studio folders
.vs/
*.suo
*.sln.docstates
*.sln.ide

# Resharper and Rider
.idea/
*.DotSettings.user

# Localization
*.zh-TW/
*.en-US/

# Temporary files
*.tmp
*.bak
*.swp

# Others
dll/
```

---

### ✅ 使用方式

1. 在你的專案根目錄建立 `.gitignore` 檔案（如果尚未存在）
2. 將上述內容貼入並儲存
3. 清理已追蹤的編譯檔案（一次性操作）：

```bash
git rm -r --cached .
git add .
git commit -m "Apply .gitignore to remove build artifacts from version control"
```

---

這樣你的 Git 專案就會乾淨許多，只保留原始碼與必要設定。如果你有特殊的資料夾（例如 `Para/` 或 `Database/`）想保留 `.ini` 或 `.csv`，我也可以幫你加上例外條件。要不要我幫你加上「保留 config.ini」的設定？

```
git commit -m "Fix virtualDio access in Assem_Form.cs by adding public methods to VirtualIOCard

- Added GetInputState and SetInputState to VirtualIOCard to encapsulate virtualDio operations.
- Updated BtnSimulateItemA_Click and BtnSimulateItemC_Click in Assem_Form.cs to use new public methods.
- Tested sensor simulation and automation flow with IOTable.csv (Upper_In_Sensor, Upper_Out_Sensor).
```


|嚴重性|程式碼|說明|專案|檔案|行|隱藏項目狀態|
|-----|-----|---|---|----|--|----------|
|錯誤|CS0006|找不到中繼資料檔 D:\TestCsharpMotion\SharedLibraries\MtdMotorControl\bin\Debug\MtdMotorControl.dll|MtdFramework|D:\TestCsharpMotion\SharedLibraries\mtd-share-lib-mtdframework\CSC|1|作用中
|錯誤|CS0006|找不到中繼資料檔 D:\TestCsharpMotion\SharedLibraries\MtdLibrary.Tool\bin\Debug\MtdLibrary.Tool.dll|MtdLibrary.Data|D:\TestCsharpMotion\SharedLibraries\MtdLibrary.Data\CSC|1|作用中
|錯誤|CS0006|找不到中繼資料檔 D:\TestCsharpMotion\SharedLibraries\MtdLibrary.Tool\bin\Debug\MtdLibrary.Tool.dll|MtdLibrary.MqttComm|D:\TestCsharpMotion\SharedLibraries\MtdLibrary.MqttComm\CSC|1|作用中
|錯誤|CS0006|找不到中繼資料檔 D:\TestCsharpMotion\SharedLibraries\MtdLibrary.Tool\bin\Debug\MtdLibrary.Tool.dll|MtdLibrary|D:\TestCsharpMotion\SharedLibraries\mtd-share-lib-mtdlibrary\CSC|1|作用中
|錯誤|CS0006|找不到中繼資料檔 D:\TestCsharpMotion\SharedLibraries\MtdLibrary.Tool\bin\Debug\MtdLibrary.Tool.dll|IoControl|D:\TestCsharpMotion\SharedLibraries\mtd-share-lib-iocontrol\CSC|1|作用中
|錯誤|CS0006|找不到中繼資料檔 D:\TestCsharpMotion\SharedLibraries\MtdLibrary.Tool\bin\Debug\MtdLibrary.Tool.dll|MtdComponent|D:\TestCsharpMotion\SharedLibraries\mtd-share-lib-mtdcomponent\CSC|1|作用中
|錯誤|CS0006|找不到中繼資料檔 D:\TestCsharpMotion\SharedLibraries\MtdLibrary.Tool\bin\Debug\MtdLibrary.Tool.dll|MtdFramework|D:\TestCsharpMotion\SharedLibraries\mtd-share-lib-mtdframework\CSC|1|作用中
|錯誤|CS0006|找不到中繼資料檔 D:\TestCsharpMotion\SharedLibraries\MtdLibrary.Tool\bin\Debug\MtdLibrary.Tool.dll|MtdCV|D:\TestCsharpMotion\SharedLibraries\mtd-share-lib-mtdcv\CSC|1|作用中
|錯誤|CS0006|找不到中繼資料檔 D:\TestCsharpMotion\SharedLibraries\MtdLibrary.Tool\bin\Debug\MtdLibrary.Tool.dll|MotorControl|D:\TestCsharpMotion\SharedLibraries\mtd-share-lib-motorcontrol\CSC|1|作用中
|錯誤|CS0006|找不到中繼資料檔 D:\TestCsharpMotion\SharedLibraries\MtdLibrary.Tool\bin\Debug\MtdLibrary.Tool.dll|MtdElectricGripper|D:\TestCsharpMotion\SharedLibraries\MtdElectricGripper\CSC|1|作用中
|錯誤|CS0006|找不到中繼資料檔 D:\TestCsharpMotion\SharedLibraries\MtdLibrary.MqttComm\bin\Debug\MtdLibrary.MqttComm.dll|MtdLibrary|D:\TestCsharpMotion\SharedLibraries\mtd-share-lib-mtdlibrary\CSC|1|作用中
|錯誤|CS0006|找不到中繼資料檔 D:\TestCsharpMotion\SharedLibraries\MtdLibrary.MqttComm\bin\Debug\MtdLibrary.MqttComm.dll|IoControl|D:\TestCsharpMotion\SharedLibraries\mtd-share-lib-iocontrol\CSC|1|作用中
|錯誤|CS0006|找不到中繼資料檔 D:\TestCsharpMotion\SharedLibraries\MtdLibrary.MqttComm\bin\Debug\MtdLibrary.MqttComm.dll|MtdComponent|D:\TestCsharpMotion\SharedLibraries\mtd-share-lib-mtdcomponent\CSC|1|作用中
|錯誤|CS0006|找不到中繼資料檔 D:\TestCsharpMotion\SharedLibraries\MtdLibrary.MqttComm\bin\Debug\MtdLibrary.MqttComm.dll|MtdFramework|D:\TestCsharpMotion\SharedLibraries\mtd-share-lib-mtdframework\CSC|1|作用中
|錯誤|CS0006|找不到中繼資料檔 D:\TestCsharpMotion\SharedLibraries\MtdLibrary.MqttComm\bin\Debug\MtdLibrary.MqttComm.dll|MtdStateMachine|D:\TestCsharpMotion\SharedLibraries\mtd-share-lib-mtdstatemachine\CSC|1|作用中
|錯誤|CS0006|找不到中繼資料檔 D:\TestCsharpMotion\SharedLibraries\MtdLibrary.MqttComm\bin\Debug\MtdLibrary.MqttComm.dll|TestCsharpMotion|D:\TestCsharpMotion\CSC|1|作用中
|錯誤|CS0006|找不到中繼資料檔 D:\TestCsharpMotion\SharedLibraries\MtdLibrary.DisplayControl.Base\bin\Debug\MtdLibrary.DisplayControl.Base.dll|MtdFramework|D:\TestCsharpMotion\SharedLibraries\mtd-share-lib-mtdframework\CSC|1|作用中
|錯誤|CS0006|找不到中繼資料檔 D:\TestCsharpMotion\SharedLibraries\MtdLibrary.DisplayControl.Base\bin\Debug\MtdLibrary.DisplayControl.Base.dll|MtdCV|D:\TestCsharpMotion\SharedLibraries\mtd-share-lib-mtdcv\CSC|1|作用中
|錯誤|CS0006|找不到中繼資料檔 D:\TestCsharpMotion\SharedLibraries\MtdLibrary.DisplayControl.Base\bin\Debug\MtdLibrary.DisplayControl.Base.dll|MtdStateMachine|D:\TestCsharpMotion\SharedLibraries\mtd-share-lib-mtdstatemachine\CSC|1|作用中
|錯誤|CS0006|找不到中繼資料檔 D:\TestCsharpMotion\SharedLibraries\MtdLibrary.DisplayControl.Base\bin\Debug\MtdLibrary.DisplayControl.Base.dll|MtdElectricGripper|D:\TestCsharpMotion\SharedLibraries\MtdElectricGripper\CSC|1|作用中
|錯誤|CS0006|找不到中繼資料檔 D:\TestCsharpMotion\SharedLibraries\MtdLibrary.Data\bin\Debug\MtdLibrary.Data.dll|MtdLibrary.MqttComm|D:\TestCsharpMotion\SharedLibraries\MtdLibrary.MqttComm\CSC|1|作用中
|錯誤|CS0006|找不到中繼資料檔 D:\TestCsharpMotion\SharedLibraries\MtdLibrary.Data\bin\Debug\MtdLibrary.Data.dll|MtdLibrary|D:\TestCsharpMotion\SharedLibraries\mtd-share-lib-mtdlibrary\CSC|1|作用中
|錯誤|CS0006|找不到中繼資料檔 D:\TestCsharpMotion\SharedLibraries\MtdLibrary.Data\bin\Debug\MtdLibrary.Data.dll|IoControl|D:\TestCsharpMotion\SharedLibraries\mtd-share-lib-iocontrol\CSC|1|作用中
|錯誤|CS0006|找不到中繼資料檔 D:\TestCsharpMotion\SharedLibraries\MtdLibrary.Data\bin\Debug\MtdLibrary.Data.dll|MtdComponent|D:\TestCsharpMotion\SharedLibraries\mtd-share-lib-mtdcomponent\CSC|1|作用中
|錯誤|CS0006|找不到中繼資料檔 D:\TestCsharpMotion\SharedLibraries\MtdLibrary.Data\bin\Debug\MtdLibrary.Data.dll|MtdFramework|D:\TestCsharpMotion\SharedLibraries\mtd-share-lib-mtdframework\CSC|1|作用中
|錯誤|CS0006|找不到中繼資料檔 D:\TestCsharpMotion\SharedLibraries\MtdLibrary.Data\bin\Debug\MtdLibrary.Data.dll|MtdCV|D:\TestCsharpMotion\SharedLibraries\mtd-share-lib-mtdcv\CSC|1|作用中
|錯誤|CS0006|找不到中繼資料檔 D:\TestCsharpMotion\SharedLibraries\MtdLibrary.Data\bin\Debug\MtdLibrary.Data.dll|MtdStateMachine|D:\TestCsharpMotion\SharedLibraries\mtd-share-lib-mtdstatemachine\CSC|1|作用中
|錯誤|CS0006|找不到中繼資料檔 D:\TestCsharpMotion\SharedLibraries\MtdLibrary.Data\bin\Debug\MtdLibrary.Data.dll|MtdElectricGripper|D:\TestCsharpMotion\SharedLibraries\MtdElectricGripper\CSC|1|作用中
|錯誤|CS0006|找不到中繼資料檔 D:\TestCsharpMotion\SharedLibraries\MtdLibrary.Data\bin\Debug\MtdLibrary.Data.dll|TestCsharpMotion|D:\TestCsharpMotion\CSC|1|作用中
|錯誤|CS0006|找不到中繼資料檔 D:\TestCsharpMotion\SharedLibraries\MtdElectricGripper\bin\Debug\MtdElectricGripper.dll|TestCsharpMotion|D:\TestCsharpMotion\CSC|1|作用中
|錯誤|CS0006|找不到中繼資料檔 D:\TestCsharpMotion\SharedLibraries\MtdEditor.Library.VisionAlignment\bin\Debug\MtdVisionAlignment.dll|TestCsharpMotion|D:\TestCsharpMotion\CSC|1|作用中
|錯誤|CS0006|找不到中繼資料檔 D:\TestCsharpMotion\SharedLibraries\mtd-share-lib-mtdstatemachine\bin\Debug\MtdStateMachine.dll|MotorControl|D:\TestCsharpMotion\SharedLibraries\mtd-share-lib-motorcontrol\CSC|1|作用中
|錯誤|CS0006|找不到中繼資料檔 D:\TestCsharpMotion\SharedLibraries\mtd-share-lib-mtdstatemachine\bin\Debug\MtdStateMachine.dll|TestCsharpMotion|D:\TestCsharpMotion\CSC|1|作用中
|錯誤|CS0006|找不到中繼資料檔 D:\TestCsharpMotion\SharedLibraries\mtd-share-lib-mtdlibrary\bin\Debug\MtdLibrary.dll|IoControl|D:\TestCsharpMotion\SharedLibraries\mtd-share-lib-iocontrol\CSC|1|作用中
|錯誤|CS0006|找不到中繼資料檔 D:\TestCsharpMotion\SharedLibraries\mtd-share-lib-mtdlibrary\bin\Debug\MtdLibrary.dll|MtdComponent|D:\TestCsharpMotion\SharedLibraries\mtd-share-lib-mtdcomponent\CSC|1|作用中
|錯誤|CS0006|找不到中繼資料檔 D:\TestCsharpMotion\SharedLibraries\mtd-share-lib-mtdlibrary\bin\Debug\MtdLibrary.dll|MtdFramework|D:\TestCsharpMotion\SharedLibraries\mtd-share-lib-mtdframework\CSC|1|作用中
|錯誤|CS0006|找不到中繼資料檔 D:\TestCsharpMotion\SharedLibraries\mtd-share-lib-mtdlibrary\bin\Debug\MtdLibrary.dll|MtdCV|D:\TestCsharpMotion\SharedLibraries\mtd-share-lib-mtdcv\CSC|1|作用中
|錯誤|CS0006|找不到中繼資料檔 D:\TestCsharpMotion\SharedLibraries\mtd-share-lib-mtdlibrary\bin\Debug\MtdLibrary.dll|MtdStateMachine|D:\TestCsharpMotion\SharedLibraries\mtd-share-lib-mtdstatemachine\CSC|1|作用中
|錯誤|CS0006|找不到中繼資料檔 D:\TestCsharpMotion\SharedLibraries\mtd-share-lib-mtdlibrary\bin\Debug\MtdLibrary.dll|MotorControl|D:\TestCsharpMotion\SharedLibraries\mtd-share-lib-motorcontrol\CSC|1|作用中
|錯誤|CS0006|找不到中繼資料檔 D:\TestCsharpMotion\SharedLibraries\mtd-share-lib-mtdlibrary\bin\Debug\MtdLibrary.dll|TestCsharpMotion|D:\TestCsharpMotion\CSC|1|作用中
|錯誤|CS0006|找不到中繼資料檔 D:\TestCsharpMotion\SharedLibraries\mtd-share-lib-mtdframework\bin\Debug\MtdFramework.dll|MtdCV|D:\TestCsharpMotion\SharedLibraries\mtd-share-lib-mtdcv\CSC|1|作用中
|錯誤|CS0006|找不到中繼資料檔 D:\TestCsharpMotion\SharedLibraries\mtd-share-lib-mtdframework\bin\Debug\MtdFramework.dll|MtdStateMachine|D:\TestCsharpMotion\SharedLibraries\mtd-share-lib-mtdstatemachine\CSC|1|作用中
|錯誤|CS0006|找不到中繼資料檔 D:\TestCsharpMotion\SharedLibraries\mtd-share-lib-mtdframework\bin\Debug\MtdFramework.dll|TestCsharpMotion|D:\TestCsharpMotion\CSC|1|作用中
|錯誤|CS0006|找不到中繼資料檔 D:\TestCsharpMotion\SharedLibraries\mtd-share-lib-mtdcv\bin\Debug\MtdCV.dll|TestCsharpMotion|D:\TestCsharpMotion\CSC|1|作用中
|錯誤|CS0006|找不到中繼資料檔 D:\TestCsharpMotion\SharedLibraries\mtd-share-lib-mtdcomponent\bin\Debug\MtdComponent.dll|MtdFramework|D:\TestCsharpMotion\SharedLibraries\mtd-share-lib-mtdframework\CSC|1|作用中
|錯誤|CS0006|找不到中繼資料檔 D:\TestCsharpMotion\SharedLibraries\mtd-share-lib-mtdcomponent\bin\Debug\MtdComponent.dll|TestCsharpMotion|D:\TestCsharpMotion\CSC|1|作用中
|錯誤|CS0006|找不到中繼資料檔 D:\TestCsharpMotion\SharedLibraries\mtd-share-lib-motorcontrol\bin\Debug\MotorControl.dll|TestCsharpMotion|D:\TestCsharpMotion\CSC|1|作用中
|錯誤|CS0006|找不到中繼資料檔 D:\TestCsharpMotion\SharedLibraries\mtd-share-lib-iocontrol\bin\x64\Debug\IoControl.dll|MtdComponent|D:\TestCsharpMotion\SharedLibraries\mtd-share-lib-mtdcomponent\CSC|1|作用中
|錯誤|CS0006|找不到中繼資料檔 D:\TestCsharpMotion\SharedLibraries\mtd-share-lib-iocontrol\bin\x64\Debug\IoControl.dll|MtdFramework|D:\TestCsharpMotion\SharedLibraries\mtd-share-lib-mtdframework\CSC|1|作用中
|錯誤|CS0006|找不到中繼資料檔 D:\TestCsharpMotion\SharedLibraries\mtd-share-lib-iocontrol\bin\x64\Debug\IoControl.dll|MtdCV|D:\TestCsharpMotion\SharedLibraries\mtd-share-lib-mtdcv\CSC|1|作用中
|錯誤|CS0006|找不到中繼資料檔 D:\TestCsharpMotion\SharedLibraries\mtd-share-lib-iocontrol\bin\x64\Debug\IoControl.dll|TestCsharpMotion|D:\TestCsharpM