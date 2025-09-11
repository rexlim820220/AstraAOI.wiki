在`D:\astra_aoi\AstraAOI\AstraAOI.csproj`顯示以下錯誤，導致建置無法成功:NU1105:無法讀取 'AstraAOI' 的專案資訊: 架構識別碼 '' 無效。

以下是`D:\astra_aoi\AstraAOI\AstraAOI.csproj`的內容:

```
<Project Sdk="Microsoft.NET.Sdk">

  <PropertyGroup>
    <OutputType>Exe</OutputType>
    <TargetFramework>net8.0-windows</TargetFramework>
	<StartupObject>Program</StartupObject>
	<PlatformTarget>x64</PlatformTarget>
	<UseWindowsForms>true</UseWindowsForms>
    <ImplicitUsings>enable</ImplicitUsings>
    <Nullable>enable</Nullable>
	<ImplicitUsings>enable</ImplicitUsings>
  </PropertyGroup>

  <ItemGroup>
    <Reference Include="Basler.Pylon">
   	  <HintPath>..\ThirdParty\Basler\x64\Basler.Pylon.dll</HintPath>
	  <Private>true</Private>
    </Reference>
  </ItemGroup>

  <ItemGroup>
    <None Include="..\ThirdParty\Basler\x64\PylonC.dll">
      <Link>PylonC.dll</Link>
      <CopyToOutputDirectory>PreserveNewest</CopyToOutputDirectory>
    </None>
    <None Include="..\ThirdParty\Basler\x64\PylonC.NET.dll">
      <Link>PylonC.NET.dll</Link>
      <CopyToOutputDirectory>PreserveNewest</CopyToOutputDirectory>
    </None>
    <None Include="..\ThirdParty\Basler\x64\PylonC.NETSupportLibrary.dll">
      <Link>PylonC.NETSupportLibrary.dll</Link>
      <CopyToOutputDirectory>PreserveNewest</CopyToOutputDirectory>
    </None>
  </ItemGroup>

  <ItemGroup>
     <PackageReference Include="Microsoft.NET.Test.Sdk" Version="17.14.1" />
     <PackageReference Include="System.Drawing.Common" Version="9.0.8" />
     <PackageReference Include="xunit" Version="2.9.3" />
     <PackageReference Include="xunit.runner.visualstudio" Version="3.1.4">
       <IncludeAssets>runtime; build; native; contentfiles; analyzers; buildtransitive</IncludeAssets>
       <PrivateAssets>all</PrivateAssets>
     </PackageReference>
  </ItemGroup>

</Project>

```