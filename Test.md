```
PS D:\astra_aoi\AstraAOI\Tests> dotnet test
  正在判斷要還原的專案...
D:\astra_aoi\AstraAOI\Tests\Tests.csproj : warning NU1603: Tests 相依於 Moq (>= 4.20.63)，但找不到 Moq 4.20.63。已解析了約略的最佳相符 Moq 4.20.69。
  所有專案都在最新狀態，可進行還原。
D:\astra_aoi\AstraAOI\Tests\Tests.csproj : warning NU1603: Tests 相依於 Moq (>= 4.20.63)，但找不到 Moq 4.20.63。已解析了約略的最佳相符 Moq 4.20.69。
D:\astra_aoi\AstraAOI\Tests\BaslerAdapterTests.cs(2,7): error CS0246: 找不到類型或命名空間名稱 'Xunit' (是否遺漏了 using 指示詞或組件參考?) [D:\astra_aoi\AstraAOI\AstraAOI.csproj]
D:\astra_aoi\AstraAOI\Tests\BaslerAdapterTests.cs(9,6): error CS0246: 找不到類型或命名空間名稱 'FactAttribute' (是否遺漏了 using 指示詞或組件參考?) [D:\astra_aoi\AstraAOI\AstraAOI.csproj]
D:\astra_aoi\AstraAOI\Tests\BaslerAdapterTests.cs(9,6): error CS0246: 找不到類型或命名空間名稱 'Fact' (是否遺漏了 using 指示詞或組件參考?) [D:\astra_aoi\AstraAOI\AstraAOI.csproj]
D:\astra_aoi\AstraAOI\Tests\BaslerAdapterTests.cs(16,6): error CS0246: 找不到類型或命名空間名稱 'FactAttribute' (是否遺漏了 using 指示詞或組件參考?) [D:\astra_aoi\AstraAOI\AstraAOI.csproj]
D:\astra_aoi\AstraAOI\Tests\BaslerAdapterTests.cs(16,6): error CS0246: 找不到類型或命名空間名稱 'Fact' (是否遺漏了 using 指示詞或組件參考?) [D:\astra_aoi\AstraAOI\AstraAOI.csproj]
D:\astra_aoi\AstraAOI\Tests\BaslerAdapterTests.cs(23,6): error CS0246: 找不到類型或命名空間名稱 'FactAttribute' (是否遺漏了 using 指示詞或組件參考?) [D:\astra_aoi\AstraAOI\AstraAOI.csproj]
D:\astra_aoi\AstraAOI\Tests\BaslerAdapterTests.cs(23,6): error CS0246: 找不到類型或命名空間名稱 'Fact' (是否遺漏了 using 指示詞或組件參考?) [D:\astra_aoi\AstraAOI\AstraAOI.csproj]
PS D:\astra_aoi\AstraAOI\Tests> cd ..
PS D:\astra_aoi\AstraAOI> dotnet test
  正在判斷要還原的專案...
  所有專案都在最新狀態，可進行還原。
```