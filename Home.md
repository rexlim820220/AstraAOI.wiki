Welcome to the AstraAOI wiki!

你這次的發現非常關鍵，和碩。你看到的是 Windows 的「開始選單捷徑」，它們只是 `.lnk` 檔案，指向真正的執行檔位置。這代表 Pylon Viewer 確實有安裝，但你還沒找到它的實體安裝路徑。

---

## ✅ 下一步：找出 Pylon SDK 的實際安裝位置

### 🛠 方法一：從捷徑反查目標路徑

你可以用 PowerShell 讀取 `.lnk` 檔案的目標位置：

```powershell
$shortcut = (New-Object -ComObject WScript.Shell).CreateShortcut("C:\ProgramData\Microsoft\Windows\Start Menu\Programs\Basler\pylon Viewer.lnk")
$shortcut.TargetPath
```

這會顯示 Pylon Viewer 的實際執行檔位置，例如：

```plaintext
C:\Basler\pylon 7\Bin\pylonViewer.exe
```

從這個路徑你就能推斷 SDK 安裝在哪裡。

---

### 🛠 方法二：使用 `where` 指令找 DLL 或 EXE

```powershell
where /R "C:\" Basler.Pylon.dll
```

這會在整個 C 槽搜尋 DLL，幫你定位 SDK 的 Runtime 或 Development 資料夾。

---

### 🛠 方法三：使用登錄檔查詢 SDK 安裝路徑

打開 PowerShell，執行：

```powershell
Get-ItemProperty -Path "HKLM:\SOFTWARE\Basler\pylon"
```

或（如果是 32-bit 安裝）：

```powershell
Get-ItemProperty -Path "HKLM:\SOFTWARE\WOW6432Node\Basler\pylon"
```

這會顯示安裝路徑、版本等資訊。

---

## ✅ 找到路徑後你可以做什麼

1. 確認是否有以下 DLL：

   - `Basler.Pylon.dll`
   - `PylonC.dll`
   - `PylonC.NET.dll`

2. 將該資料夾加入系統環境變數 `PATH`

3. 在 `.csproj` 中設定正確的 `HintPath`：

   ```xml
   <Reference Include="Basler.Pylon">
     <HintPath>C:\Basler\pylon 7\Runtime\x64\Basler.Pylon.dll</HintPath>
   </Reference>

PS C:\ProgramData\Microsoft\Windows\Start Menu\Programs\Basler> $shortcut = (New-Object -ComObject WScript.Shell).CreateShortcut("C:\ProgramData\Microsoft\Windows\Start Menu\Programs\Basler\pylon Viewer.lnk")
PS C:\ProgramData\Microsoft\Windows\Start Menu\Programs\Basler> $shortcut.TargetPath
C:\EpsonRC70\vision\install\GigE\Applications\x64\bin\pylonviewer.exe
PS C:\ProgramData\Microsoft\Windows\Start Menu\Programs\Basler> Get-ItemProperty -Path "HKLM:\SOFTWARE\Basler\pylon"


InstallationFolder : C:\epsonrc70\vision\install\GigE\
PSPath             : Microsoft.PowerShell.Core\Registry::HKEY_LOCAL_MACHINE\SOFTWARE\Basler\pylon
PSParentPath       : Microsoft.PowerShell.Core\Registry::HKEY_LOCAL_MACHINE\SOFTWARE\Basler
PSChildName        : pylon
PSDrive            : HKLM
PSProvider         : Microsoft.PowerShell.Core\Registry
   ```