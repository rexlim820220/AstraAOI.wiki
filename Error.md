```
<Project Sdk="Microsoft.NET.Sdk">

  <PropertyGroup>
    <OutputType>Exe</OutputType>
    <TargetFramework>net8.0</TargetFramework>
    <PlatformTarget>x64</PlatformTarget>
    <Nullable>enable</Nullable>
    <ImplicitUsings>enable</ImplicitUsings>
  </PropertyGroup>

  <ItemGroup>
    <!-- 引用 CameraControl 模組中的原始碼 -->
    <Compile Include="..\CameraControl\BaslerAdapter.cs" />
    <Compile Include="..\CameraControl\ICameraController.cs" />
  </ItemGroup>

</Project>
```