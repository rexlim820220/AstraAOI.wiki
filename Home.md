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
   ```

```
PS D:\astra_aoi\AstraAOI> dotnet build
  正在判斷要還原的專案...
  所有專案都在最新狀態，可進行還原。
D:\astra_aoi\AstraAOI\CameraControl\BaslerAdapter.cs(22,22): warning CS8602: 可能 null 參考的取值 (dereference)。 [D:\astra_aoi\AstraAOI\AstraAOI.csproj]
D:\astra_aoi\AstraAOI\CameraControl\BaslerAdapter.cs(32,9): warning CS8602: 可能 null 參考的取值 (dereference)。 [D:\astra_aoi\AstraAOI\AstraAOI.csproj]
  AstraAOI -> D:\astra_aoi\AstraAOI\bin\Debug\net8.0-windows\AstraAOI.dll

建置成功。

D:\astra_aoi\AstraAOI\CameraControl\BaslerAdapter.cs(22,22): warning CS8602: 可能 null 參考的取值 (dereference)。 [D:\astra_aoi\AstraAOI\AstraAOI.csproj]
D:\astra_aoi\AstraAOI\CameraControl\BaslerAdapter.cs(32,9): warning CS8602: 可能 null 參考的取值 (dereference)。 [D:\astra_aoi\AstraAOI\AstraAOI.csproj]
    2 個警告
    0 個錯誤

經過時間 00:00:04.50

// BaslerAdapter.cs
using Basler.Pylon;
using System.Drawing.Imaging;

namespace AstraAOI.CameraControl;

public class BaslerAdapter : ICameraController
{
    private Camera? _camera;

    public void Open()
    {
        _camera = new Camera();
        if (_camera != null)
        {
            _camera.Open();
        }
    }

    public void CaptureImage(string savePath)
    {
        var result = _camera.StreamGrabber.GrabOne(5000);
        if (result.GrabSucceeded)
        {
            Bitmap bitmap = new Bitmap(result.Width, result.Height, PixelFormat.Format24bppRgb);
            bitmap.Save(savePath);
        }
    }

    public void Close()
    {
        _camera.Close();
    }
}

```