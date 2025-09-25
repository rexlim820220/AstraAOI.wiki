```
<Project ToolsVersion="14.0" DefaultTargets="Build" xmlns="http://schemas.microsoft.com/developer/msbuild/2003">
  <PropertyGroup>
    <OutputType>Library</OutputType>
    <TargetFrameworkVersion>v4.7.2</TargetFrameworkVersion>
    <RootNamespace>MtdCV</RootNamespace>
    <AssemblyName>MtdCV</AssemblyName>
  </PropertyGroup>

  <ItemGroup>
    <Compile Include="AutoInitial\AutoInitialCCD.cs" />
    <Compile Include="AutoInitial\AutoInitialImgeProcess.cs" />
  </ItemGroup>

  <Import Project="$(MSBuildToolsPath)\Microsoft.CSharp.targets" />
</Project>
```