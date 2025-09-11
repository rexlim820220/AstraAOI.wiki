```
 <ItemGroup>
    <Reference Include="Basler.Pylon">
   	  <HintPath>..\ThirdParty\Basler\x64\Basler.Pylon.dll</HintPath>
	  <Private>true</Private>
    </Reference>
    <None Include="..\ThirdParty\Basler\x64\PylonC.NET.dll">
      <Link>PylonC.NET.dll</Link>
      <CopyToOutputDirectory>PreserveNewest</CopyToOutputDirectory>
    </None>
    <None Include="..\ThirdParty\Basler\x64\PylonC.NETSupportLibrary.dll">
      <Link>PylonC.NETSupportLibrary.dll</Link>
      <CopyToOutputDirectory>PreserveNewest</CopyToOutputDirectory>
    </None>
    <PackageReference Include="Microsoft.NET.Test.Sdk" Version="17.0.0" />
    <PackageReference Include="System.Drawing.Common" Version="6.0.0" />
	<PackageReference Include="xunit.runner.visualstudio" Version="2.4.5">
	  <IncludeAssets>runtime; build; native; contentfiles; analyzers; buildtransitive</IncludeAssets>
	  <PrivateAssets>all</PrivateAssets>
	</PackageReference>
	<PackageReference Include="xunit.assert" Version="2.4.2" />
	<PackageReference Include="xunit.extensibility.core" Version="2.4.2" />
	<PackageReference Include="xunit.extensibility.execution" Version="2.4.2" />
  </ItemGroup>


```