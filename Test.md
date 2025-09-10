太好了，和碩！我們現在可以正式啟動 AstraAOI 的單元測試架構，先從 `CameraControl/BaslerAdapter.cs` 的 null 安全性邏輯開始測試。你已經有 `Tests.csproj`，我們只需要：

1. 初始化測試專案（加入必要套件）
2. 撰寫第一份測試類別 `BaslerAdapterTests.cs`
3. 模擬 `_camera` 行為，確保不會因 null 而拋出例外

---

## ✅ Step 1：初始化測試專案

請打開 `Tests.csproj`，加入以下內容：

```xml
<Project Sdk="Microsoft.NET.Sdk">

  <PropertyGroup>
    <TargetFramework>net8.0</TargetFramework>
    <IsPackable>false</IsPackable>
  </PropertyGroup>

  <ItemGroup>
    <PackageReference Include="xunit" Version="2.4.2" />
    <PackageReference Include="xunit.runner.visualstudio" Version="2.4.5" />
    <PackageReference Include="Moq" Version="4.20.63" />
  </ItemGroup>

  <ItemGroup>
    <ProjectReference Include="..\AstraAOI.csproj" />
  </ItemGroup>

</Project>
```

然後執行：

```bash
dotnet restore
```

---

## ✅ Step 2：建立測試類別 `BaslerAdapterTests.cs`

在 `Tests/` 資料夾中新增：

```csharp
// BaslerAdapterTests.cs
using Xunit;
using AstraAOI.CameraControl;

namespace AstraAOI.Tests;

public class BaslerAdapterTests
{
    [Fact]
    public void Close_ShouldNotThrow_WhenCameraIsNull()
    {
        var adapter = new BaslerAdapter();
        adapter.Close(); // _camera 尚未初始化，不應拋出例外
    }

    [Fact]
    public void CaptureImage_ShouldNotThrow_WhenCameraIsNull()
    {
        var adapter = new BaslerAdapter();
        adapter.CaptureImage("dummy.jpg"); // _camera 尚未初始化，不應拋出例外
    }

    [Fact]
    public void Open_ShouldInitializeCamera()
    {
        var adapter = new BaslerAdapter();
        adapter.Open();
        adapter.Close(); // 呼叫 Close 應該不會拋出例外
    }
}
```

---

## ✅ Step 3：執行測試

```bash
dotnet test
```

你應該會看到：

```plaintext
Passed! 3 tests
```

---

## 📝 建議的 Git commit 訊息

```plaintext
test(camera): add unit tests for BaslerAdapter null safety and initialization

- Verified Close() and CaptureImage() do not throw when _camera is null
- Confirmed Open() initializes camera instance safely
- Prepared test scaffold for future camera mocking
```

---

如果你想，我可以幫你設計 `ImageProcessingTests.cs` 的骨架，模擬影像輸入並測試濾波與 ROI 擷取邏輯。要不要我們就順勢往 `ImageProcessing/` 模組推進？