非常好，和碩。你現在要做的是把 AOI 系統的核心邏輯從「影像擷取」轉向「機器手臂控制」，並透過 HTTP 與 RC+（EPSON Robot Controller）進行模擬通訊。這是一個非常合理的架構調整，尤其在產線導入前期。

---

## 🧠 架構目標

- `Startup.cs`：初始化 `RobotClient`，並注入到系統中
- `RobotClient.cs`：封裝 HTTP 通訊邏輯，與 RC+ 模擬端互動
- `MainForm.cs`：新增 UI 控制元件（上下左右），並綁定事件到 `RobotClient.MoveAsync(direction)`

---

## 📄 1. 擴充 `Startup.cs`

```diff
@@ public static class Startup
 {
     public static IServiceProvider ConfigureServices()
     {
         var services = new ServiceCollection();

         services.AddSingleton<CameraAdapter>();
+
+        // 新增 RobotClient，透過 HTTP 與 RC+ 通訊
+        services.AddSingleton<RobotClient>(sp =>
+        {
+            var config = new RobotConfig
+            {
+                BaseUrl = "http://localhost:8080/rcp", // RC+ 模擬端 API
+                TimeoutMs = 3000
+            };
+            return new RobotClient(config);
+        });

         return services.BuildServiceProvider();
     }
 }
```

---

## 📄 2. 新增 `RobotClient.cs`

```csharp
public class RobotConfig
{
    public string BaseUrl { get; set; } = "";
    public int TimeoutMs { get; set; } = 3000;
}

public class RobotClient
{
    private readonly HttpClient _http;
    private readonly RobotConfig _config;

    public RobotClient(RobotConfig config)
    {
        _config = config;
        _http = new HttpClient { Timeout = TimeSpan.FromMilliseconds(config.TimeoutMs) };
    }

    public async Task MoveAsync(string direction)
    {
        var url = $"{_config.BaseUrl}/move";
        var content = new StringContent($"{{\"direction\":\"{direction}\"}}", Encoding.UTF8, "application/json");

        var response = await _http.PostAsync(url, content);
        if (!response.IsSuccessStatusCode)
            throw new Exception($"Robot move failed: {response.StatusCode}");
    }
}
```

---

## 📄 3. 修正 `MainForm.cs`（新增上下左右按鈕）

### UI 設計建議（WinForms）

- 加入四個 `Button` 控制元件：`btnUp`, `btnDown`, `btnLeft`, `btnRight`
- 放在畫面右側或下方，形成十字排列

### 綁定事件邏輯

```csharp
private readonly RobotClient _robot;

public MainForm(RobotClient robot)
{
    InitializeComponent();
    _robot = robot;
}

private async void btnUp_Click(object sender, EventArgs e)
{
    await _robot.MoveAsync("up");
}

private async void btnDown_Click(object sender, EventArgs e)
{
    await _robot.MoveAsync("down");
}

private async void btnLeft_Click(object sender, EventArgs e)
{
    await _robot.MoveAsync("left");
}

private async void btnRight_Click(object sender, EventArgs e)
{
    await _robot.MoveAsync("right");
}
```

---

## 📝 建議的 Git commit 訊息

```plaintext
feat(robot): integrated RobotClient with HTTP control and UI directional commands

- Injected RobotClient via Startup.cs with configurable base URL
- Added MoveAsync method to send direction commands to RC+ simulator
- Updated MainForm with up/down/left/right buttons for manual control
```

---

可是，你提供的修改根本是大改啊。你還記得嗎?我們專案原本的架構如下:

```
PS D:\astra_aoi\AstraAOI> tree /F
列出磁碟區 新增磁碟區 的資料夾 PATH
磁碟區序號為 9C13-CF64
D:.
│  AstraAOI.csproj
│  AstraAOI.csproj.user
│  ErrorHandler.cs
│  MainForm.Designer.cs
│  Program.cs
│  Startup.cs
│
├─AutoProcessIntegration
│      AutoProcessIntegration.csproj
│      Class1.cs
│
├─bin
│  └─Debug
│      └─net5.0-windows
│          ├─cs
│          ├─de
│          ├─es
│          ├─fr
│          ├─it
│          ├─ja
│          ├─ko
│          ├─pl
│          ├─pt-BR
│          ├─ref
│          ├─ru
│          ├─runtimes
│          │  ├─unix
│          │  │  └─lib
│          │  │      └─netcoreapp3.1
│          │  └─win
│          │      └─lib
│          │          └─netcoreapp3.1
│          ├─tr
│          ├─zh-Hans
│          └─zh-Hant
├─CameraControl
│      BaslerAdapter.cs
│      ICameraController.cs
│
├─Classification
│      Class1.cs
│      Classification.csproj
│
├─DefectDetection
│      Class1.cs
│      DefectDetection.csproj
│
├─ImageProcessing
│      Class1.cs
│      ImageProcessing.csproj
│
├─Logging
│      Class1.cs
│      Logging.csproj
│
├─obj
│  │  AstraAOI.csproj.nuget.dgspec.json
│  │  AstraAOI.csproj.nuget.g.props
│  │  AstraAOI.csproj.nuget.g.targets
│  │  project.assets.json
│  │  project.nuget.cache
│  │
│  └─Debug
│      └─net5.0-windows
│          │  .NETCoreApp,Version=v5.0.AssemblyAttributes.cs
│          │  apphost.exe
│          │  AstraAOI.assets.cache
│          │  AstraAOI.csproj.FileListAbsolute.txt
│          │
│          └─ref
├─Resources
│      Class1.cs
│      Resources.csproj
│
├─RobotControl
│      EpsonRobotAdapter.cs
│      IRobotController.cs
│
├─StateMachine
│      AoiStateMachine.cs
│      IAoiStateMachine.cs
│
├─Tests
│      BaslerAdapterTests.cs
│      Tests.csproj
│      UnitTest1.cs
│
└─UI
        MainForm.cs
```

至於`Startup.cs`，原先的設計為:

```
using System;
using System.Windows.Forms;
using AstraAOI.CameraControl;
using AstraAOI.RobotControl;
using AstraAOI.StateMachine;
using AstraAOI.UI;

namespace AstraAOI
{
    public static class Startup
    {
        public static void Launch()
        {
            Application.EnableVisualStyles();
            Application.SetCompatibleTextRenderingDefault(false);

            var camera = new BaslerAdapter();
            var robot = new EpsonRobotAdapter();
            var stateMachine = new AoiStateMachine(camera, robot);

            try
            {
                camera.Open();
            }
            catch(Exception ex)
            {
                ErrorHandler.Show("Camera open failed", ex.ToString());
                return;
            }

            robot.Connect();

            var mainForm = new MainForm(robot, camera, stateMachine);
            Application.Run(mainForm);

            camera.Close();
        }
    }
}
```

如果你的修改是必要的，說明你的考量。否則盡量以現有的專案進行擴充。