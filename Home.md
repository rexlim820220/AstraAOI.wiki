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

如果你想，我可以幫你補一份 `RobotClient_APIContract.md`，記錄 RC+ 模擬端的 API 結構、錯誤碼與測試策略，讓你未來串接更穩定。要不要來一份？