```
<Project Sdk="Microsoft.NET.Sdk">

  <PropertyGroup>
    <OutputType>WinExe</OutputType>
    <TargetFramework>net5.0-windows</TargetFramework>
	<UseWindowsForms>true</UseWindowsForms>
    <Platforms>AnyCPU;x64</Platforms>
  </PropertyGroup>
  
  <ItemGroup>
    <Reference Include="Basler.Pylon">
   	  <HintPath>C:\Program Files\Basler\pylon 6\Development\Assemblies\Basler.Pylon\x64\Basler.Pylon.dll</HintPath>
	  <Private>true</Private>
    </Reference>
	<None Include="C:\Program Files\Basler\pylon 6\Runtime\x64\PylonBase_v8_0.dll">
	  <CopyToOutputDirectory>PreserveNewest</CopyToOutputDirectory>
	</None>
	<None Include="C:\Program Files\Basler\pylon 6\Runtime\x64\PylonC_v8_0.dll">
	  <CopyToOutputDirectory>PreserveNewest</CopyToOutputDirectory>
	</None>
	<None Include="C:\Program Files\Basler\pylon 6\Runtime\x64\PylonCamEmu_v8_0_TL.dll">
	  <CopyToOutputDirectory>PreserveNewest</CopyToOutputDirectory>
	</None>
	<None Include="D:\TestCsharpMotion\SharedLibraries\mtd-share-lib-iocontrol\lib\AdvMotAPI.dll">
	  <CopyToOutputDirectory>PreserveNewest</CopyToOutputDirectory>
	</None>
	<None Include="D:\TestCsharpMotion\SharedLibraries\mtd-share-lib-iocontrol\lib\Automation.BDaq.dll">
	  <CopyToOutputDirectory>PreserveNewest</CopyToOutputDirectory>
	</None>
    <ProjectReference Include="SharedLibraries\AdvMotProject\AdvMotProject.csproj">
      <Project>{2ec0050f-afe9-4fa4-a7f1-c4a97739514f}</Project>
      <Name>AdvMotProject</Name>
    </ProjectReference>
    <ProjectReference Include="SharedLibraries\mtd-share-lib-iocontrol\IoControl.csproj">
      <Project>{ad71facb-6cb5-48d2-bb3e-5a30d1ba2476}</Project>
      <Name>IoControl</Name>
    </ProjectReference>
    <ProjectReference Include="SharedLibraries\mtd-share-lib-mtdcomponent\MtdComponent.csproj">
      <Project>{e99330e3-e244-4e3b-9617-51ea7bcf3ed7}</Project>
      <Name>MtdComponent</Name>
    </ProjectReference>
    <ProjectReference Include="SharedLibraries\mtd-share-lib-mtdcv\MtdCV.csproj">
      <Project>{c1d3cbab-b64c-4b98-b97c-c9d6080ca91b}</Project>
      <Name>MtdCV</Name>
    </ProjectReference>
    <ProjectReference Include="SharedLibraries\mtd-share-lib-mtdframework\MtdFramework.csproj">
      <Project>{122c603f-fd9c-443b-9a7c-2db195faa88b}</Project>
      <Name>MtdFramework</Name>
    </ProjectReference>
    <ProjectReference Include="SharedLibraries\mtd-share-lib-mtdlibrary\MtdLibrary.csproj">
      <Project>{4f7b8c77-628e-484d-9b74-0a921dff0070}</Project>
      <Name>MtdLibrary</Name>
    </ProjectReference>
    <ProjectReference Include="SharedLibraries\mtd-share-lib-mtdstatemachine\MtdStateMachine.csproj">
      <Project>{68d8d005-c200-4190-bc70-0f8e18972925}</Project>
      <Name>MtdStateMachine</Name>
    </ProjectReference>
    <ProjectReference Include="SharedLibraries\mtd-share-lib-robotuilibrary\RobotUiLibrary\RobotUiLibrary\RobotUiLibrary.csproj">
      <Project>{abb4293f-ff98-4dd3-b317-3a9d47ae644a}</Project>
      <Name>RobotUiLibrary</Name>
    </ProjectReference>
    <ProjectReference Include="SharedLibraries\MtdEditor.Library.VisionAlignment\MtdVisionAlignment.csproj">
      <Project>{2912ce70-fc15-4d54-9d19-2d8f07f471dd}</Project>
      <Name>MtdVisionAlignment</Name>
    </ProjectReference>
    <ProjectReference Include="SharedLibraries\MtdElectricCylinder\MtdElectricCylinder.csproj">
      <Project>{cbc2b7e0-0291-436a-b825-69bcfaee3c84}</Project>
      <Name>MtdElectricCylinder</Name>
    </ProjectReference>
    <ProjectReference Include="SharedLibraries\MtdElectricGripper\MtdElectricGripper.csproj">
      <Project>{19e03001-33e2-4454-a439-b7f420042c8d}</Project>
      <Name>MtdElectricGripper</Name>
    </ProjectReference>
    <ProjectReference Include="SharedLibraries\MtdLibrary.Data\MtdLibrary.Data.csproj">
      <Project>{f00e2224-15ed-43d0-b2f2-f213cebfc1bb}</Project>
      <Name>MtdLibrary.Data</Name>
    </ProjectReference>
    <ProjectReference Include="SharedLibraries\MtdLibrary.DisplayControl.Base\MtdLibrary.DisplayControl.Base.csproj">
      <Project>{0838d717-b727-454a-927e-45a44be65942}</Project>
      <Name>MtdLibrary.DisplayControl.Base</Name>
    </ProjectReference>
    <ProjectReference Include="SharedLibraries\MtdLibrary.MqttComm\MtdLibrary.MqttComm.csproj">
      <Project>{d4858c99-7ba2-49d2-955d-c6ef7e0ba867}</Project>
      <Name>MtdLibrary.MqttComm</Name>
    </ProjectReference>
    <ProjectReference Include="SharedLibraries\MtdLibrary.Tool\MtdLibrary.Tool.csproj">
      <Project>{fe293083-4576-4bc3-81cb-849b2aaf2744}</Project>
      <Name>MtdLibrary.Tool</Name>
    </ProjectReference>
    <ProjectReference Include="SharedLibraries\MtdMotorControl\MtdMotorControl.csproj">
      <Project>{517367ae-6df6-47f9-8ee3-1f7f9787fb86}</Project>
      <Name>MtdMotorControl</Name>
    </ProjectReference>
    <ProjectReference Include="SharedLibraries\RobotMath\RobotMath.csproj">
      <Project>{5ab6aa4b-35c3-4f1e-8e0b-17a621cea275}</Project>
      <Name>RobotMath</Name>
    </ProjectReference>
  </ItemGroup>

</Project>
```