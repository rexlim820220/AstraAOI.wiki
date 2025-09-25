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
    <Compile Include="Component.cs" />
    <Compile Include="MsgAnalysis.cs" />
  </ItemGroup>

  <ItemGroup>
    <EmbeddedResource Include="Resources\Language\CcdBasicFunctionUI.en-US.resx" />
    <EmbeddedResource Include="Resources\Language\CcdBasicFunctionUI.zh-TW.resx" />
    <EmbeddedResource Include="Resources\Language\CcdExpTimeUI.en-US.resx" />
    <EmbeddedResource Include="Resources\Language\CcdExpTimeUI.zh-TW.resx" />
    <EmbeddedResource Include="Resources\Language\ProcessSessionBuilderUI.en-US.resx" />
    <EmbeddedResource Include="Resources\Language\ProcessSessionBuilderUI.zh-TW.resx" />
  </ItemGroup>

  <ItemGroup>
    <None Include="Resources\icon-viewer-back.png" />
    <None Include="Resources\icon-viewer-expand.png" />
    <None Include="Resources\icon-viewer-grab.png" />
    <None Include="Resources\icon-viewer-link.png" />
    <None Include="Resources\icon-viewer-live.png" />
    <None Include="Resources\icon-viewer-open.png" />
    <None Include="Resources\icon-viewer-out.png" />
    <None Include="Resources\icon-viewer-pause.png" />
    <None Include="Resources\icon-viewer-save.png" />
    <None Include="Resources\icon-viewer-snap.png" />
    <None Include="Resources\icon-viewer-stop.png" />
    <None Include="Resources\icon-viewer-view.png" />
  </ItemGroup>

  <Import Project="$(MSBuildToolsPath)\Microsoft.CSharp.targets" />
</Project>

```