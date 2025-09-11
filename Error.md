我在執行`dotnet build`的時候觸發了以下的錯誤:
```
PS D:\astra_aoi\AstraAOI> dotnet build
  正在判斷要還原的專案...
  已還原 D:\astra_aoi\AstraAOI\AstraAOI.csproj (2.24 秒 內)。
D:\astra_aoi\AstraAOI\Tests\BaslerAdapterTests.cs(2,7): error CS0246: 找不到類型或命名空間名稱 'Xunit' (是否遺漏了 using 指示詞或組件參考?) [D:\astra_aoi\AstraAOI\AstraAOI.csproj]
D:\astra_aoi\AstraAOI\Tests\UnitTest1.cs(5,6): error CS0246: 找不到類型或命名空間名稱 'FactAttribute' (是否遺漏了 using 指示詞或組件參考?) [D:\astra_aoi\AstraAOI\AstraAOI.csproj]
D:\astra_aoi\AstraAOI\Tests\BaslerAdapterTests.cs(9,6): error CS0246: 找不到類型或命名空間名稱 'FactAttribute' (是否遺漏了 using 指示詞或組件參考?) [D:\astra_aoi\AstraAOI\AstraAOI.csproj]
D:\astra_aoi\AstraAOI\Tests\BaslerAdapterTests.cs(9,6): error CS0246: 找不到類型或命名空間名稱 'Fact' (是否遺漏了 using 指示詞或組件參考?) [D:\astra_aoi\AstraAOI\AstraAOI.csproj]
D:\astra_aoi\AstraAOI\Tests\UnitTest1.cs(5,6): error CS0246: 找不到類型或命名空間名稱 'Fact' (是否遺漏了 using 指示詞或組件參考?) [D:\astra_aoi\AstraAOI\AstraAOI.csproj]
D:\astra_aoi\AstraAOI\Tests\BaslerAdapterTests.cs(16,6): error CS0246: 找不到類型或命名空間名稱 'FactAttribute' (是否遺漏了 using 指示詞或組件參考?) [D:\astra_aoi\AstraAOI\AstraAOI.csproj]
D:\astra_aoi\AstraAOI\Tests\BaslerAdapterTests.cs(16,6): error CS0246: 找不到類型或命名空間名稱 'Fact' (是否遺漏了 using 指示詞或組件參考?) [D:\astra_aoi\AstraAOI\AstraAOI.csproj]
D:\astra_aoi\AstraAOI\Tests\BaslerAdapterTests.cs(23,6): error CS0246: 找不到類型或命名空間名稱 'FactAttribute' (是否遺漏了 using 指示詞或組件參考?) [D:\astra_aoi\AstraAOI\AstraAOI.csproj]
D:\astra_aoi\AstraAOI\Tests\BaslerAdapterTests.cs(23,6): error CS0246: 找不到類型或命名空間名稱 'Fact' (是否遺漏了 using 指示詞或組件參考?) [D:\astra_aoi\AstraAOI\AstraAOI.csproj]

建置失敗。

D:\astra_aoi\AstraAOI\Tests\BaslerAdapterTests.cs(2,7): error CS0246: 找不到類型或命名空間名稱 'Xunit' (是否遺漏了 using 指示詞或組件參考?) [D:\astra_aoi\AstraAOI\AstraAOI.csproj]
D:\astra_aoi\AstraAOI\Tests\UnitTest1.cs(5,6): error CS0246: 找不到類型或命名空間名稱 'FactAttribute' (是否遺漏了 using 指示詞或組件參考?) [D:\astra_aoi\AstraAOI\AstraAOI.csproj]
D:\astra_aoi\AstraAOI\Tests\BaslerAdapterTests.cs(9,6): error CS0246: 找不到類型或命名空間名稱 'FactAttribute' (是否遺漏了 using 指示詞或組件參考?) [D:\astra_aoi\AstraAOI\AstraAOI.csproj]
D:\astra_aoi\AstraAOI\Tests\BaslerAdapterTests.cs(9,6): error CS0246: 找不到類型或命名空間名稱 'Fact' (是否遺漏了 using 指示詞或組件參考?) [D:\astra_aoi\AstraAOI\AstraAOI.csproj]
D:\astra_aoi\AstraAOI\Tests\UnitTest1.cs(5,6): error CS0246: 找不到類型或命名空間名稱 'Fact' (是否遺漏了 using 指示詞或組件參考?) [D:\astra_aoi\AstraAOI\AstraAOI.csproj]
D:\astra_aoi\AstraAOI\Tests\BaslerAdapterTests.cs(16,6): error CS0246: 找不到類型或命名空間名稱 'FactAttribute' (是否遺漏了 using 指示詞或組件參考?) [D:\astra_aoi\AstraAOI\AstraAOI.csproj]
D:\astra_aoi\AstraAOI\Tests\BaslerAdapterTests.cs(16,6): error CS0246: 找不到類型或命名空間名稱 'Fact' (是否遺漏了 using 指示詞或組件參考?) [D:\astra_aoi\AstraAOI\AstraAOI.csproj]
D:\astra_aoi\AstraAOI\Tests\BaslerAdapterTests.cs(23,6): error CS0246: 找不到類型或命名空間名稱 'FactAttribute' (是否遺漏了 using 指示詞或組件參考?) [D:\astra_aoi\AstraAOI\AstraAOI.csproj]
D:\astra_aoi\AstraAOI\Tests\BaslerAdapterTests.cs(23,6): error CS0246: 找不到類型或命名空間名稱 'Fact' (是否遺漏了 using 指示詞或組件參考?) [D:\astra_aoi\AstraAOI\AstraAOI.csproj]
    0 個警告
    9 個錯誤

經過時間 00:00:07.88
```
其中，出錯的兩個檔案，`BaslerAdapterTests.cs`和`UnitTest1.cs`的內容分別為:
```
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
        adapter.Close(); // _camera has not been initialized and should not throw an exception
    }

    [Fact]
    public void CaptureImage_ShouldNotThrow_WhenCameraIsNull()
    {
        var adapter = new BaslerAdapter();
        adapter.CaptureImage("dummy.jpg"); // _camera has not been initialized and should not throw an exception
    }

    [Fact]
    public void Open_ShouldInitializeCamera()
    {
        var adapter = new BaslerAdapter();
        adapter.Open();
        adapter.Close(); // Calling Close should not throw an exception
    }
}
```
和
```
namespace TestProject;

public class UnitTest1
{
    [Fact]
    public void Test1()
    {

    }
}
```
然後再D:\astra_aoi\AstraAOI\Tests內有兩個.csproj，它們分別是TestProject.csproj和Tests.csproj，我要保留哪一個?