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


Fix: Update project references and refactor IOCardCollection logic

- Refactored AddNewCard method in IOCardCollection.cs to simplify logic for non-AMAX_4856 card types.
- Updated MotorControl.csproj to include reference to MtdLibrary.MqttComm project.
- Adjusted MtdCV.csproj to remove unnecessary SubType elements and clean up UI component references.
- Added new project reference to AdvMotProject in MtdCV.csproj.
