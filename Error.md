```
<?xml version="1.0" encoding="utf-8"?>
<Project ToolsVersion="14.0" DefaultTargets="Build" xmlns="http://schemas.microsoft.com/developer/msbuild/2003">
  <Import Project="$(MSBuildExtensionsPath)\$(MSBuildToolsVersion)\Microsoft.Common.props" Condition="Exists('$(MSBuildExtensionsPath)\$(MSBuildToolsVersion)\Microsoft.Common.props')" />
  <PropertyGroup>
    <Configuration Condition=" '$(Configuration)' == '' ">Debug</Configuration>
    <Platform Condition=" '$(Platform)' == '' ">AnyCPU</Platform>
    <ProjectGuid>{C1D3CBAB-B64C-4B98-B97C-C9D6080CA91B}</ProjectGuid>
    <OutputType>Library</OutputType>
    <AppDesignerFolder>Properties</AppDesignerFolder>
    <RootNamespace>MtdCV</RootNamespace>
    <AssemblyName>MtdCV</AssemblyName>
    <TargetFrameworkVersion>v4.7.2</TargetFrameworkVersion>
    <FileAlignment>512</FileAlignment>
    <AutoGenerateBindingRedirects>true</AutoGenerateBindingRedirects>
    <TargetFrameworkProfile />
    <SccProjectName>SAK</SccProjectName>
    <SccLocalPath>SAK</SccLocalPath>
    <SccAuxPath>SAK</SccAuxPath>
    <SccProvider>SAK</SccProvider>
  </PropertyGroup>
  <PropertyGroup Condition=" '$(Configuration)|$(Platform)' == 'Debug|AnyCPU' ">
    <PlatformTarget>AnyCPU</PlatformTarget>
    <DebugSymbols>true</DebugSymbols>
    <DebugType>full</DebugType>
    <Optimize>false</Optimize>
    <OutputPath>bin\Debug\</OutputPath>
    <DefineConstants>DEBUG;TRACE</DefineConstants>
    <ErrorReport>prompt</ErrorReport>
    <WarningLevel>4</WarningLevel>
    <Prefer32Bit>false</Prefer32Bit>
    <AllowUnsafeBlocks>true</AllowUnsafeBlocks>
  </PropertyGroup>
  <PropertyGroup Condition=" '$(Configuration)|$(Platform)' == 'Release|AnyCPU' ">
    <PlatformTarget>AnyCPU</PlatformTarget>
    <DebugType>pdbonly</DebugType>
    <Optimize>true</Optimize>
    <OutputPath>bin\Release\</OutputPath>
    <DefineConstants>TRACE</DefineConstants>
    <ErrorReport>prompt</ErrorReport>
    <WarningLevel>4</WarningLevel>
    <Prefer32Bit>false</Prefer32Bit>
    <AllowUnsafeBlocks>true</AllowUnsafeBlocks>
  </PropertyGroup>
  <PropertyGroup Condition="'$(Configuration)|$(Platform)' == 'Debug|x86'">
    <DebugSymbols>true</DebugSymbols>
    <OutputPath>bin\x86\Debug\</OutputPath>
    <DefineConstants>DEBUG;TRACE</DefineConstants>
    <DebugType>full</DebugType>
    <PlatformTarget>x86</PlatformTarget>
    <ErrorReport>prompt</ErrorReport>
    <CodeAnalysisRuleSet>MinimumRecommendedRules.ruleset</CodeAnalysisRuleSet>
    <Prefer32Bit>true</Prefer32Bit>
    <AllowUnsafeBlocks>true</AllowUnsafeBlocks>
  </PropertyGroup>
  <PropertyGroup Condition="'$(Configuration)|$(Platform)' == 'Release|x86'">
    <OutputPath>bin\x86\Release\</OutputPath>
    <DefineConstants>TRACE</DefineConstants>
    <Optimize>true</Optimize>
    <DebugType>pdbonly</DebugType>
    <PlatformTarget>x86</PlatformTarget>
    <ErrorReport>prompt</ErrorReport>
    <CodeAnalysisRuleSet>MinimumRecommendedRules.ruleset</CodeAnalysisRuleSet>
    <Prefer32Bit>true</Prefer32Bit>
    <AllowUnsafeBlocks>true</AllowUnsafeBlocks>
  </PropertyGroup>
  <PropertyGroup>
    <StartupObject />
  </PropertyGroup>
  <PropertyGroup Condition="'$(Configuration)|$(Platform)' == 'VirtualIO|AnyCPU'">
    <DebugSymbols>true</DebugSymbols>
    <OutputPath>bin\VirtualIO\</OutputPath>
    <DefineConstants>DEBUG;TRACE</DefineConstants>
    <DebugType>full</DebugType>
    <PlatformTarget>AnyCPU</PlatformTarget>
    <ErrorReport>prompt</ErrorReport>
    <CodeAnalysisRuleSet>MinimumRecommendedRules.ruleset</CodeAnalysisRuleSet>
    <AllowUnsafeBlocks>true</AllowUnsafeBlocks>
  </PropertyGroup>
  <PropertyGroup Condition="'$(Configuration)|$(Platform)' == 'VirtualIO|x86'">
    <DebugSymbols>true</DebugSymbols>
    <OutputPath>bin\x86\VirtualIO\</OutputPath>
    <DefineConstants>DEBUG;TRACE</DefineConstants>
    <AllowUnsafeBlocks>true</AllowUnsafeBlocks>
    <DebugType>full</DebugType>
    <PlatformTarget>x86</PlatformTarget>
    <ErrorReport>prompt</ErrorReport>
    <CodeAnalysisRuleSet>MinimumRecommendedRules.ruleset</CodeAnalysisRuleSet>
    <Prefer32Bit>true</Prefer32Bit>
  </PropertyGroup>
  <ItemGroup>
    <Reference Include="Basler.Pylon, Version=1.0.0.0, Culture=neutral, PublicKeyToken=e389355f398382ab, processorArchitecture=x86">
      <SpecificVersion>False</SpecificVersion>
      <HintPath>lib\Basler.Pylon.dll</HintPath>
    </Reference>
    <Reference Include="IronBarCode">
      <HintPath>lib\IronBarCode.dll</HintPath>
    </Reference>
    <Reference Include="libzbar-cil">
      <HintPath>lib\libzbar-cil.dll</HintPath>
    </Reference>
    <Reference Include="MvCameraControl.Net">
      <HintPath>lib\MvCameraControl.Net.dll</HintPath>
    </Reference>
    <Reference Include="NationalInstruments.Common, Version=13.0.35.190, Culture=neutral, PublicKeyToken=18cbae0f9955702a, processorArchitecture=MSIL">
      <SpecificVersion>False</SpecificVersion>
      <HintPath>lib\NationalInstruments.Common.dll</HintPath>
    </Reference>
    <Reference Include="NationalInstruments.Vision, Version=13.1.35.100, Culture=neutral, PublicKeyToken=18cbae0f9955702a, processorArchitecture=x86">
      <SpecificVersion>False</SpecificVersion>
      <HintPath>lib\NationalInstruments.Vision.dll</HintPath>
    </Reference>
    <Reference Include="NationalInstruments.Vision.Common, Version=12.0.35.101, Culture=neutral, PublicKeyToken=18cbae0f9955702a, processorArchitecture=x86">
      <SpecificVersion>False</SpecificVersion>
      <HintPath>lib\NationalInstruments.Vision.Common.dll</HintPath>
    </Reference>
    <Reference Include="PylonC.NET, Version=4.1.0.0, Culture=neutral, PublicKeyToken=a77e8471c5919d5a, processorArchitecture=MSIL">
      <SpecificVersion>False</SpecificVersion>
      <HintPath>lib\PylonC.NET.dll</HintPath>
    </Reference>
    <Reference Include="PylonC.NETSupportLibrary">
      <HintPath>lib\PylonC.NETSupportLibrary.dll</HintPath>
    </Reference>
    <Reference Include="Spire.Barcode">
      <HintPath>lib\Spire.Barcode.dll</HintPath>
    </Reference>
    <Reference Include="System" />
    <Reference Include="System.Core" />
    <Reference Include="System.Xml.Linq" />
    <Reference Include="System.Data.DataSetExtensions" />
    <Reference Include="Microsoft.CSharp" />
    <Reference Include="System.Data" />
    <Reference Include="System.Deployment" />
    <Reference Include="System.Drawing" />
    <Reference Include="System.Net.Http" />
    <Reference Include="System.Windows.Forms" />
    <Reference Include="System.Xml" />
    <Reference Include="WindowsBase" />
    <Reference Include="zxing">
      <HintPath>lib\zxing.dll</HintPath>
    </Reference>
    <Reference Include="zxing.presentation">
      <HintPath>lib\zxing.presentation.dll</HintPath>
    </Reference>
  </ItemGroup>
  <ItemGroup>
    <Compile Include="AutoInitial\AutoInitialCCD.cs" />
    <Compile Include="AutoInitial\AutoInitialImgeProcess.cs" />
    <Compile Include="BasicFunctions\1D_Barcode\1D_BarcodeInspectForm.cs">
      <SubType>Form</SubType>
    </Compile>
    <Compile Include="BasicFunctions\1D_Barcode\1D_BarcodeInspectForm.Designer.cs">
      <DependentUpon>1D_BarcodeInspectForm.cs</DependentUpon>
    </Compile>
    <Compile Include="BasicFunctions\1D_Barcode\1D_BarcodeInspectUI.cs">
      <SubType>UserControl</SubType>
    </Compile>
    <Compile Include="BasicFunctions\1D_Barcode\1D_BarcodeInspectUI.Designer.cs">
      <DependentUpon>1D_BarcodeInspectUI.cs</DependentUpon>
    </Compile>
    <Compile Include="BasicFunctions\1D_Barcode\1D_BarcodeReaderForm.cs">
      <SubType>Form</SubType>
    </Compile>
    <Compile Include="BasicFunctions\1D_Barcode\1D_BarcodeReaderForm.Designer.cs">
      <DependentUpon>1D_BarcodeReaderForm.cs</DependentUpon>
    </Compile>
    <Compile Include="BasicFunctions\1D_Barcode\1D_BarcodeReaderUI.cs">
      <SubType>UserControl</SubType>
    </Compile>
    <Compile Include="BasicFunctions\1D_Barcode\1D_BarcodeReaderUI.Designer.cs">
      <DependentUpon>1D_BarcodeReaderUI.cs</DependentUpon>
    </Compile>
    <Compile Include="BasicFunctions\1D_Barcode\3rd_Function\IronBarCodeFunction.cs" />
    <Compile Include="BasicFunctions\1D_Barcode\3rd_Function\SpireFunction.cs" />
    <Compile Include="BasicFunctions\1D_Barcode\3rd_Function\ZBarFunction.cs" />
    <Compile Include="BasicFunctions\1D_Barcode\3rd_Function\ZXingFunction.cs" />
    <Compile Include="BasicFunctions\1D_Barcode\ExtractCodeRegion.cs" />
    <Compile Include="BasicFunctions\1D_Barcode\Inspect1D_BarcodeParameterUI.cs">
      <SubType>Form</SubType>
    </Compile>
    <Compile Include="BasicFunctions\1D_Barcode\Inspect1D_BarcodeParameterUI.Designer.cs">
      <DependentUpon>Inspect1D_BarcodeParameterUI.cs</DependentUpon>
    </Compile>
    <Compile Include="BasicFunctions\1D_Barcode\Inspect_1DBarcode.cs" />
    <Compile Include="BasicFunctions\1D_Barcode\Read1D_Barcode.cs" />
    <Compile Include="BasicFunctions\1D_Barcode\Read1D_BarcodeParameterUI.cs">
      <SubType>Form</SubType>
    </Compile>
    <Compile Include="BasicFunctions\1D_Barcode\Read1D_BarcodeParameterUI.designer.cs">
      <DependentUpon>Read1D_BarcodeParameterUI.cs</DependentUpon>
    </Compile>
    <Compile Include="BasicFunctions\Alignment\AlignmentFeature.cs" />
    <Compile Include="BasicFunctions\Brightness\BeightnessSettingForm.cs">
      <SubType>Form</SubType>
    </Compile>
    <Compile Include="BasicFunctions\Brightness\BeightnessSettingForm.designer.cs">
      <DependentUpon>BeightnessSettingForm.cs</DependentUpon>
    </Compile>
    <Compile Include="BasicFunctions\Brightness\BrightnessAdjust.cs" />
    <Compile Include="BasicFunctions\Brightness\ImgProcessBCG_UI.cs">
      <SubType>UserControl</SubType>
    </Compile>
    <Compile Include="BasicFunctions\Brightness\ImgProcessBCG_UI.designer.cs">
      <DependentUpon>ImgProcessBCG_UI.cs</DependentUpon>
    </Compile>
    <Compile Include="BasicFunctions\BrightParticleCenter\BrightParticleCenterFinderForm.cs">
      <SubType>Form</SubType>
    </Compile>
    <Compile Include="BasicFunctions\BrightParticleCenter\BrightParticleCenterFinderForm.Designer.cs">
      <DependentUpon>BrightParticleCenterFinderForm.cs</DependentUpon>
    </Compile>
    <Compile Include="BasicFunctions\BrightParticleCenter\BrightParticleCenterFinder.cs" />
    <Compile Include="BasicFunctions\BrightParticleCenter\ImgProcessBrightParticleCenter.cs">
      <SubType>UserControl</SubType>
    </Compile>
    <Compile Include="BasicFunctions\BrightParticleCenter\ImgProcessBrightParticleCenter.Designer.cs">
      <DependentUpon>ImgProcessBrightParticleCenter.cs</DependentUpon>
    </Compile>
    <Compile Include="BasicFunctions\ContourAnalysis\ContourAnalysis.cs" />
    <Compile Include="BasicFunctions\ContourAnalysis\ContourAnalysisForm.cs">
      <SubType>Form</SubType>
    </Compile>
    <Compile Include="BasicFunctions\ContourAnalysis\ContourAnalysisForm.Designer.cs">
      <DependentUpon>ContourAnalysisForm.cs</DependentUpon>
    </Compile>
    <Compile Include="BasicFunctions\ContourAnalysis\ContourAnalysisParameterUI.cs">
      <SubType>Form</SubType>
    </Compile>
    <Compile Include="BasicFunctions\ContourAnalysis\ContourAnalysisParameterUI.Designer.cs">
      <DependentUpon>ContourAnalysisParameterUI.cs</DependentUpon>
    </Compile>
    <Compile Include="BasicFunctions\ContourAnalysis\ContourAnalysisUI.cs">
      <SubType>UserControl</SubType>
    </Compile>
    <Compile Include="BasicFunctions\ContourAnalysis\ContourAnalysisUI.Designer.cs">
      <DependentUpon>ContourAnalysisUI.cs</DependentUpon>
    </Compile>
    <Compile Include="BasicFunctions\DataMatrix\DataMatrixReaderForm.cs">
      <SubType>Form</SubType>
    </Compile>
    <Compile Include="BasicFunctions\DataMatrix\DataMatrixReaderForm.Designer.cs">
      <DependentUpon>DataMatrixReaderForm.cs</DependentUpon>
    </Compile>
    <Compile Include="BasicFunctions\DataMatrix\DataMatrixReaderParameterUI.cs">
      <SubType>Form</SubType>
    </Compile>
    <Compile Include="BasicFunctions\DataMatrix\DataMatrixReaderParameterUI.designer.cs">
      <DependentUpon>DataMatrixReaderParameterUI.cs</DependentUpon>
    </Compile>
    <Compile Include="BasicFunctions\DataMatrix\DataMatrixReaderUI.cs">
      <SubType>UserControl</SubType>
    </Compile>
    <Compile Include="BasicFunctions\DataMatrix\DataMatrixReaderUI.Designer.cs">
      <DependentUpon>DataMatrixReaderUI.cs</DependentUpon>
    </Compile>
    <Compile Include="BasicFunctions\DataMatrix\DataMatrixReader.cs" />
    <Compile Include="BasicFunctions\BasicImgParameters.cs" />
    <Compile Include="BasicFunctions\BasicImgProcess.cs" />
    <Compile Include="BasicFunctions\DefectInspection\GoldenTemplateComparison.cs" />
    <Compile Include="BasicFunctions\DefectInspection\GoldenTemplateComparisonForm.cs">
      <SubType>Form</SubType>
    </Compile>
    <Compile Include="BasicFunctions\DefectInspection\GoldenTemplateComparisonForm.Designer.cs">
      <DependentUpon>GoldenTemplateComparisonForm.cs</DependentUpon>
    </Compile>
    <Compile Include="BasicFunctions\DefectInspection\GoldenTemplateComparisonUI.cs">
      <SubType>UserControl</SubType>
    </Compile>
    <Compile Include="BasicFunctions\DefectInspection\GoldenTemplateComparisonUI.Designer.cs">
      <DependentUpon>GoldenTemplateComparisonUI.cs</DependentUpon>
    </Compile>
    <Compile Include="BasicFunctions\DefectInspection\GoldenTemplateParamterUI.cs">
      <SubType>Form</SubType>
    </Compile>
    <Compile Include="BasicFunctions\DefectInspection\GoldenTemplateParamterUI.Designer.cs">
      <DependentUpon>GoldenTemplateParamterUI.cs</DependentUpon>
    </Compile>
    <Compile Include="BasicFunctions\EdgeDetector\AdvancedEdgeDetector.cs" />
    <Compile Include="BasicFunctions\EdgeDetector\AdvancedEdgeDetectorParameterUI.cs">
      <SubType>Form</SubType>
    </Compile>
    <Compile Include="BasicFunctions\EdgeDetector\AdvancedEdgeDetectorParameterUI.designer.cs">
      <DependentUpon>AdvancedEdgeDetectorParameterUI.cs</DependentUpon>
    </Compile>
    <Compile Include="BasicFunctions\EdgeDetector\EdgeDetectorForm.cs">
      <SubType>Form</SubType>
    </Compile>
    <Compile Include="BasicFunctions\EdgeDetector\EdgeDetectorForm.designer.cs">
      <DependentUpon>EdgeDetectorForm.cs</DependentUpon>
    </Compile>
    <Compile Include="BasicFunctions\EdgeDetector\EdgeDetectorUI.cs">
      <SubType>UserControl</SubType>
    </Compile>
    <Compile Include="BasicFunctions\EdgeDetector\EdgeDetectorUI.designer.cs">
      <DependentUpon>EdgeDetectorUI.cs</DependentUpon>
    </Compile>
    <Compile Include="BasicFunctions\EdgeDetector\SimpleEdgeDetector.cs" />
    <Compile Include="BasicFunctions\EdgeDetector\SimpleEdgeDetectorParameterUI.cs">
      <SubType>Form</SubType>
    </Compile>
    <Compile Include="BasicFunctions\EdgeDetector\SimpleEdgeDetectorParameterUI.designer.cs">
      <DependentUpon>SimpleEdgeDetectorParameterUI.cs</DependentUpon>
    </Compile>
    <Compile Include="BasicFunctions\FindCircularEdge\CircularEdgeFinder.cs" />
    <Compile Include="BasicFunctions\FindCircularEdge\CircularEdgeFinderForm.cs">
      <SubType>Form</SubType>
    </Compile>
    <Compile Include="BasicFunctions\FindCircularEdge\CircularEdgeFinderForm.Designer.cs">
      <DependentUpon>CircularEdgeFinderForm.cs</DependentUpon>
    </Compile>
    <Compile Include="BasicFunctions\FindCircularEdge\CircularEdgeParameterUI.cs">
      <SubType>Form</SubType>
    </Compile>
    <Compile Include="BasicFunctions\FindCircularEdge\CircularEdgeParameterUI.designer.cs">
      <DependentUpon>CircularEdgeParameterUI.cs</DependentUpon>
    </Compile>
    <Compile Include="BasicFunctions\FindCircularEdge\ImgProcessCircularEdge.cs">
      <SubType>UserControl</SubType>
    </Compile>
    <Compile Include="BasicFunctions\FindCircularEdge\ImgProcessCircularEdge.designer.cs">
      <DependentUpon>ImgProcessCircularEdge.cs</DependentUpon>
    </Compile>
    <Compile Include="BasicFunctions\FindLineEdge\GetLineEndPoint.cs" />
    <Compile Include="BasicFunctions\FindLineEdge\GetLineStartPoint.cs" />
    <Compile Include="BasicFunctions\FindLineEdge\ImgProcessLineEdge.cs">
      <SubType>UserControl</SubType>
    </Compile>
    <Compile Include="BasicFunctions\FindLineEdge\ImgProcessLineEdge.designer.cs">
      <DependentUpon>ImgProcessLineEdge.cs</DependentUpon>
    </Compile>
    <Compile Include="BasicFunctions\FindLineEdge\LineEdgeFinder.cs" />
    <Compile Include="BasicFunctions\FindLineEdge\LineEdgeFinderForm.cs">
      <SubType>Form</SubType>
    </Compile>
    <Compile Include="BasicFunctions\FindLineEdge\LineEdgeFinderForm.Designer.cs">
      <DependentUpon>LineEdgeFinderForm.cs</DependentUpon>
    </Compile>
    <Compile Include="BasicFunctions\FindLineEdge\LineEdgeParameterUI.cs">
      <SubType>Form</SubType>
    </Compile>
    <Compile Include="BasicFunctions\FindLineEdge\LineEdgeParameterUI.designer.cs">
      <DependentUpon>LineEdgeParameterUI.cs</DependentUpon>
    </Compile>
    <Compile Include="BasicFunctions\Frame\ReferenceFrame.cs" />
    <Compile Include="BasicFunctions\Frame\RefFrameControl.cs">
      <SubType>UserControl</SubType>
    </Compile>
    <Compile Include="BasicFunctions\Frame\RefFrameControl.Designer.cs">
      <DependentUpon>RefFrameControl.cs</DependentUpon>
    </Compile>
    <Compile Include="BasicFunctions\GeometricEdgePatternMatch\GeometricEdgeBasedPatternMatcherForm.cs">
      <SubType>Form</SubType>
    </Compile>
    <Compile Include="BasicFunctions\GeometricEdgePatternMatch\GeometricEdgeBasedPatternMatcherForm.Designer.cs">
      <DependentUpon>GeometricEdgeBasedPatternMatcherForm.cs</DependentUpon>
    </Compile>
    <Compile Include="BasicFunctions\GeometricEdgePatternMatch\GeometricEdgePatternMatcher.cs" />
    <Compile Include="BasicFunctions\GeometricEdgePatternMatch\GeometricEdgePatternMatchParameterUI.cs">
      <SubType>Form</SubType>
    </Compile>
    <Compile Include="BasicFunctions\GeometricEdgePatternMatch\GeometricEdgePatternMatchParameterUI.Designer.cs">
      <DependentUpon>GeometricEdgePatternMatchParameterUI.cs</DependentUpon>
    </Compile>
    <Compile Include="BasicFunctions\GeometricEdgePatternMatch\ImgProcessGeometricEdgePatternMatch.cs">
      <SubType>UserControl</SubType>
    </Compile>
    <Compile Include="BasicFunctions\GeometricEdgePatternMatch\ImgProcessGeometricEdgePatternMatch.Designer.cs">
      <DependentUpon>ImgProcessGeometricEdgePatternMatch.cs</DependentUpon>
    </Compile>
    <Compile Include="BasicFunctions\GetValue\BuildPointData.cs" />
    <Compile Include="BasicFunctions\GetValue\GetMaxValue.cs" />
    <Compile Include="BasicFunctions\GetValue\GetMinValue.cs" />
    <Compile Include="BasicFunctions\GetValue\GetValue.cs" />
    <Compile Include="BasicFunctions\GrayLookupTable\GrayLookupTable.cs" />
    <Compile Include="BasicFunctions\GrayLookupTable\GrayLookupTableForm.cs">
      <SubType>Form</SubType>
    </Compile>
    <Compile Include="BasicFunctions\GrayLookupTable\GrayLookupTableForm.designer.cs">
      <DependentUpon>GrayLookupTableForm.cs</DependentUpon>
    </Compile>
    <Compile Include="BasicFunctions\GrayLookupTable\ImgProcessGrayLookupTable.cs">
      <SubType>UserControl</SubType>
    </Compile>
    <Compile Include="BasicFunctions\GrayLookupTable\ImgProcessGrayLookupTable.designer.cs">
      <DependentUpon>ImgProcessGrayLookupTable.cs</DependentUpon>
    </Compile>
    <Compile Include="BasicFunctions\GrayMorthology\GrayMorthology.cs" />
    <Compile Include="BasicFunctions\GrayMorthology\GrayMorthologyForm.cs">
      <SubType>Form</SubType>
    </Compile>
    <Compile Include="BasicFunctions\GrayMorthology\GrayMorthologyForm.designer.cs">
      <DependentUpon>GrayMorthologyForm.cs</DependentUpon>
    </Compile>
    <Compile Include="BasicFunctions\GrayMorthology\ImgProcessGrayMorthology.cs">
      <SubType>UserControl</SubType>
    </Compile>
    <Compile Include="BasicFunctions\GrayMorthology\ImgProcessGrayMorthology.designer.cs">
      <DependentUpon>ImgProcessGrayMorthology.cs</DependentUpon>
    </Compile>
    <Compile Include="BasicFunctions\HistogramCal\HistogramCal.cs" />
    <Compile Include="BasicFunctions\HistogramCal\HistogramCalSettingForm.cs">
      <SubType>Form</SubType>
    </Compile>
    <Compile Include="BasicFunctions\HistogramCal\HistogramCalSettingForm.designer.cs">
      <DependentUpon>HistogramCalSettingForm.cs</DependentUpon>
    </Compile>
    <Compile Include="BasicFunctions\HistogramCal\ImgProcessHistogramCal.cs">
      <SubType>UserControl</SubType>
    </Compile>
    <Compile Include="BasicFunctions\HistogramCal\ImgProcessHistogramCal.designer.cs">
      <DependentUpon>ImgProcessHistogramCal.cs</DependentUpon>
    </Compile>
    <Compile Include="BasicFunctions\ImageConfirmWindow.cs">
      <SubType>Form</SubType>
    </Compile>
    <Compile Include="BasicFunctions\ImageConfirmWindow.designer.cs">
      <DependentUpon>ImageConfirmWindow.cs</DependentUpon>
    </Compile>
    <Compile Include="BasicFunctions\ImgSharpness\ImgProcessImgSharpness.cs">
      <SubType>UserControl</SubType>
    </Compile>
    <Compile Include="BasicFunctions\ImgSharpness\ImgProcessImgSharpness.designer.cs">
      <DependentUpon>ImgProcessImgSharpness.cs</DependentUpon>
    </Compile>
    <Compile Include="BasicFunctions\ImgSharpness\ImgSharpness.cs" />
    <Compile Include="BasicFunctions\ImgSharpness\ImgSharpnessForm.cs">
      <SubType>Form</SubType>
    </Compile>
    <Compile Include="BasicFunctions\ImgSharpness\ImgSharpnessForm.designer.cs">
      <DependentUpon>ImgSharpnessForm.cs</DependentUpon>
    </Compile>
    <Compile Include="BasicFunctions\LinesCombination\DistanceOfTwoParallelLines.cs" />
    <Compile Include="BasicFunctions\LinesCombination\LineBetweenTwoLine.cs" />
    <Compile Include="BasicFunctions\LocationFromLineCircle\GetAngle.cs" />
    <Compile Include="BasicFunctions\LocationFromLineCircle\GetIntersection.cs" />
    <Compile Include="BasicFunctions\LocationFromLineCircle\PerpendicularLine.cs" />
    <Compile Include="BasicFunctions\Morthology\ImgProcessMorthology.cs">
      <SubType>UserControl</SubType>
    </Compile>
    <Compile Include="BasicFunctions\Morthology\ImgProcessMorthology.designer.cs">
      <DependentUpon>ImgProcessMorthology.cs</DependentUpon>
    </Compile>
    <Compile Include="BasicFunctions\Morthology\Morthology.cs" />
    <Compile Include="BasicFunctions\Morthology\MorthologyForm.cs">
      <SubType>Form</SubType>
    </Compile>
    <Compile Include="BasicFunctions\Morthology\MorthologyForm.designer.cs">
      <DependentUpon>MorthologyForm.cs</DependentUpon>
    </Compile>
    <Compile Include="BasicFunctions\MultiPatternMatch\ImgProcessMultiPatternMatch.cs">
      <SubType>UserControl</SubType>
    </Compile>
    <Compile Include="BasicFunctions\MultiPatternMatch\ImgProcessMultiPatternMatch.Designer.cs">
      <DependentUpon>ImgProcessMultiPatternMatch.cs</DependentUpon>
    </Compile>
    <Compile Include="BasicFunctions\MultiPatternMatch\MultiPatternMatch.cs" />
    <Compile Include="BasicFunctions\MultiPatternMatch\MultiPatternMatcherForm.cs">
      <SubType>Form</SubType>
    </Compile>
    <Compile Include="BasicFunctions\MultiPatternMatch\MultiPatternMatcherForm.Designer.cs">
      <DependentUpon>MultiPatternMatcherForm.cs</DependentUpon>
    </Compile>
    <Compile Include="BasicFunctions\OCR\ImgProcessOCRReader.cs">
      <SubType>UserControl</SubType>
    </Compile>
    <Compile Include="BasicFunctions\OCR\ImgProcessOCRReader.Designer.cs">
      <DependentUpon>ImgProcessOCRReader.cs</DependentUpon>
    </Compile>
    <Compile Include="BasicFunctions\OCR\OCRReader.cs" />
    <Compile Include="BasicFunctions\OCR\OCRReaderForm.cs">
      <SubType>Form</SubType>
    </Compile>
    <Compile Include="BasicFunctions\OCR\OCRReaderForm.Designer.cs">
      <DependentUpon>OCRReaderForm.cs</DependentUpon>
    </Compile>
    <Compile Include="BasicFunctions\ParticleAnalysis\ImgProcessParticleAnalysis.cs">
      <SubType>UserControl</SubType>
    </Compile>
    <Compile Include="BasicFunctions\ParticleAnalysis\ImgProcessParticleAnalysis.designer.cs">
      <DependentUpon>ImgProcessParticleAnalysis.cs</DependentUpon>
    </Compile>
    <Compile Include="BasicFunctions\ParticleAnalysis\ParticleAnalysis.cs" />
    <Compile Include="BasicFunctions\ParticleAnalysis\ParticleAnalysisForm.cs">
      <SubType>Form</SubType>
    </Compile>
    <Compile Include="BasicFunctions\ParticleAnalysis\ParticleAnalysisForm.designer.cs">
      <DependentUpon>ParticleAnalysisForm.cs</DependentUpon>
    </Compile>
    <Compile Include="BasicFunctions\ParticleFilter\ImgProcessParticleFilter.cs">
      <SubType>UserControl</SubType>
    </Compile>
    <Compile Include="BasicFunctions\ParticleFilter\ImgProcessParticleFilter.designer.cs">
      <DependentUpon>ImgProcessParticleFilter.cs</DependentUpon>
    </Compile>
    <Compile Include="BasicFunctions\ParticleFilter\ParticleFilter.cs" />
    <Compile Include="BasicFunctions\ParticleFilter\ParticleFilterForm.cs">
      <SubType>Form</SubType>
    </Compile>
    <Compile Include="BasicFunctions\ParticleFilter\ParticleFilterForm.designer.cs">
      <DependentUpon>ParticleFilterForm.cs</DependentUpon>
    </Compile>
    <Compile Include="BasicFunctions\PatternMatch\ImgProcessPatternMatch.cs">
      <SubType>UserControl</SubType>
    </Compile>
    <Compile Include="BasicFunctions\PatternMatch\ImgProcessPatternMatch.designer.cs">
      <DependentUpon>ImgProcessPatternMatch.cs</DependentUpon>
    </Compile>
    <Compile Include="BasicFunctions\PatternMatch\PatternMatcher.cs" />
    <Compile Include="BasicFunctions\PatternMatch\PatternMatcherForm.cs">
      <SubType>Form</SubType>
    </Compile>
    <Compile Include="BasicFunctions\PatternMatch\PatternMatcherForm.Designer.cs">
      <DependentUpon>PatternMatcherForm.cs</DependentUpon>
    </Compile>
    <Compile Include="BasicFunctions\PatternMatch\PatternMatchParameterUI.cs">
      <SubType>Form</SubType>
    </Compile>
    <Compile Include="BasicFunctions\PatternMatch\PatternMatchParameterUI.designer.cs">
      <DependentUpon>PatternMatchParameterUI.cs</DependentUpon>
    </Compile>
    <Compile Include="BasicFunctions\PointsCombination\CenterOfPoints.cs" />
    <Compile Include="BasicFunctions\PointsCombination\DistanceOfTwoPoints.cs" />
    <Compile Include="BasicFunctions\PointsCombination\EllipseFit.cs" />
    <Compile Include="BasicFunctions\PointsCombination\GetPoint.cs" />
    <Compile Include="BasicFunctions\PointsCombination\GetRotatedRectangleContourFromFourCorners.cs" />
    <Compile Include="BasicFunctions\PointsCombination\LineBuiltByMultiPoints.cs" />
    <Compile Include="BasicFunctions\PointsCombination\LineBuiltByTwoPoints.cs" />
    <Compile Include="BasicFunctions\QRCode\QrCodeReader.cs" />
    <Compile Include="BasicFunctions\QRCode\QrCodeReaderSettingForm.cs">
      <SubType>Form</SubType>
    </Compile>
    <Compile Include="BasicFunctions\QRCode\QrCodeReaderSettingForm.Designer.cs">
      <DependentUpon>QrCodeReaderSettingForm.cs</DependentUpon>
    </Compile>
    <Compile Include="BasicFunctions\QRCode\QRReaderParameterUI.cs">
      <SubType>Form</SubType>
    </Compile>
    <Compile Include="BasicFunctions\QRCode\QRReaderParameterUI.Designer.cs">
      <DependentUpon>QRReaderParameterUI.cs</DependentUpon>
    </Compile>
    <Compile Include="BasicFunctions\QRCode\QRReaderUI.cs">
      <SubType>UserControl</SubType>
    </Compile>
    <Compile Include="BasicFunctions\QRCode\QRReaderUI.Designer.cs">
      <DependentUpon>QRReaderUI.cs</DependentUpon>
    </Compile>
    <Compile Include="BasicFunctions\Quantify\ImgProcessQuantify.cs">
      <SubType>UserControl</SubType>
    </Compile>
    <Compile Include="BasicFunctions\Quantify\ImgProcessQuantify.Designer.cs">
      <DependentUpon>ImgProcessQuantify.cs</DependentUpon>
    </Compile>
    <Compile Include="BasicFunctions\Quantify\Quantify.cs" />
    <Compile Include="BasicFunctions\Quantify\QuantifyForm.cs">
      <SubType>Form</SubType>
    </Compile>
    <Compile Include="BasicFunctions\Quantify\QuantifyForm.Designer.cs">
      <DependentUpon>QuantifyForm.cs</DependentUpon>
    </Compile>
    <Compile Include="BasicFunctions\Quantify\QuantifyParameterUI.cs">
      <SubType>Form</SubType>
    </Compile>
    <Compile Include="BasicFunctions\Quantify\QuantifyParameterUI.Designer.cs">
      <DependentUpon>QuantifyParameterUI.cs</DependentUpon>
    </Compile>
    <Compile Include="BasicFunctions\Rotate\ImageRotation.cs" />
    <Compile Include="BasicFunctions\Rotate\ImageRotationSettingForm.cs">
      <SubType>Form</SubType>
    </Compile>
    <Compile Include="BasicFunctions\Rotate\ImageRotationSettingForm.Designer.cs">
      <DependentUpon>ImageRotationSettingForm.cs</DependentUpon>
    </Compile>
    <Compile Include="BasicFunctions\Rotate\ImgProcessRotation.cs">
      <SubType>UserControl</SubType>
    </Compile>
    <Compile Include="BasicFunctions\Rotate\ImgProcessRotation.Designer.cs">
      <DependentUpon>ImgProcessRotation.cs</DependentUpon>
    </Compile>
    <Compile Include="BasicFunctions\SaveLoadImage.cs" />
    <Compile Include="BasicFunctions\SharedMultiPatternMatch\ImgProcessSharedMultiPatternMatch.cs">
      <SubType>UserControl</SubType>
    </Compile>
    <Compile Include="BasicFunctions\SharedMultiPatternMatch\ImgProcessSharedMultiPatternMatch.designer.cs">
      <DependentUpon>ImgProcessSharedMultiPatternMatch.cs</DependentUpon>
    </Compile>
    <Compile Include="BasicFunctions\SharedMultiPatternMatch\SharedMultiPatternMatch.cs" />
    <Compile Include="BasicFunctions\SharedMultiPatternMatch\SharedMultiPatternMatcherForm.cs">
      <SubType>Form</SubType>
    </Compile>
    <Compile Include="BasicFunctions\SharedMultiPatternMatch\SharedMultiPatternMatcherForm.designer.cs">
      <DependentUpon>SharedMultiPatternMatcherForm.cs</DependentUpon>
    </Compile>
    <Compile Include="BasicFunctions\Threshold\ImgProcessThreshold.cs">
      <SubType>UserControl</SubType>
    </Compile>
    <Compile Include="BasicFunctions\Threshold\ImgProcessThreshold.Designer.cs">
      <DependentUpon>ImgProcessThreshold.cs</DependentUpon>
    </Compile>
    <Compile Include="BasicFunctions\Threshold\Threshold.cs" />
    <Compile Include="BasicFunctions\Threshold\ThresholdForm.cs">
      <SubType>Form</SubType>
    </Compile>
    <Compile Include="BasicFunctions\Threshold\ThresholdForm.Designer.cs">
      <DependentUpon>ThresholdForm.cs</DependentUpon>
    </Compile>
    <Compile Include="BasicFunctions\Utilities.cs" />
    <Compile Include="BasicFunctions\VarCalculation\ImgProcessVarCalculation.cs">
      <SubType>UserControl</SubType>
    </Compile>
    <Compile Include="BasicFunctions\VarCalculation\ImgProcessVarCalculation.Designer.cs">
      <DependentUpon>ImgProcessVarCalculation.cs</DependentUpon>
    </Compile>
    <Compile Include="BasicFunctions\VarCalculation\VarCalculationForm.cs">
      <SubType>Form</SubType>
    </Compile>
    <Compile Include="BasicFunctions\VarCalculation\VarCalculationForm.Designer.cs">
      <DependentUpon>VarCalculationForm.cs</DependentUpon>
    </Compile>
    <Compile Include="BasicFunctions\VarCalculation\VarCalculator.cs" />
    <Compile Include="BasicFunctions\VarCalculation\VarCalculatorFor2.cs" />
    <Compile Include="CCD_Light\CcdBasicFunctionUI.cs">
      <SubType>UserControl</SubType>
    </Compile>
    <Compile Include="CCD_Light\CcdBasicFunctionUI.designer.cs">
      <DependentUpon>CcdBasicFunctionUI.cs</DependentUpon>
    </Compile>
    <Compile Include="CCD_Light\CcdExpTimeUI.cs">
      <SubType>UserControl</SubType>
    </Compile>
    <Compile Include="CCD_Light\CcdExpTimeUI.designer.cs">
      <DependentUpon>CcdExpTimeUI.cs</DependentUpon>
    </Compile>
    <Compile Include="CCD_Light\CCD\CameraBase.cs" />
    <Compile Include="CCD_Light\CCD\CameraFunction_UI.cs" />
    <Compile Include="CCD_Light\CCD\HikCamera.cs" />
    <Compile Include="CCD_Light\CCD\PylonCamera_V62.cs" />
    <Compile Include="CCD_Light\CCD\PylonCamera_V61.cs" />
    <Compile Include="CCD_Light\CCD\VirtualCamera.cs" />
    <Compile Include="CCD_Light\CCD_Light_Modual.cs" />
    <Compile Include="CCD_Light\Lens\ComputarLens_Controller.cs" />
    <Compile Include="CCD_Light\Lens\ComputarUSB\ConfigVal.cs" />
    <Compile Include="CCD_Light\Lens\ComputarUSB\DevAddr.cs" />
    <Compile Include="CCD_Light\Lens\ComputarUSB\LensCtrl.cs" />
    <Compile Include="CCD_Light\Lens\ComputarUSB\SLABCP2112.cs" />
    <Compile Include="CCD_Light\Lens\ComputarUSB\UsbCtrl.cs" />
    <Compile Include="CCD_Light\Lens\LensControlUI.cs">
      <SubType>UserControl</SubType>
    </Compile>
    <Compile Include="CCD_Light\Lens\LensControlUI.Designer.cs">
      <DependentUpon>LensControlUI.cs</DependentUpon>
    </Compile>
    <Compile Include="CCD_Light\LightIntensityUI.cs">
      <SubType>UserControl</SubType>
    </Compile>
    <Compile Include="CCD_Light\LightIntensityUI.designer.cs">
      <DependentUpon>LightIntensityUI.cs</DependentUpon>
    </Compile>
    <Compile Include="CCD_Light\Light\LightController.cs" />
    <Compile Include="CCD_Light\Light\LightControllerList.cs" />
    <Compile Include="CCD_Light\Light\NaroLightController.cs" />
    <Compile Include="CCD_Light\Light\OPTController.cs" />
    <Compile Include="CCD_Light\Light\OPTControllerAPI.cs" />
    <Compile Include="CCD_Light\Light\VirtualLightController.cs" />
    <Compile Include="CombinationUse\TryGroup.cs" />
    <Compile Include="Component.cs" />
    <Compile Include="MsgAnalysis.cs" />
    <Compile Include="NIViewer\NIViewer.cs">
      <SubType>Form</SubType>
    </Compile>
    <Compile Include="NIViewer\NIViewer.Designer.cs">
      <DependentUpon>NIViewer.cs</DependentUpon>
    </Compile>
    <Compile Include="ProcessSessionBuilder\InputConstructorDataForm.cs">
      <SubType>Form</SubType>
    </Compile>
    <Compile Include="ProcessSessionBuilder\InputConstructorDataForm.Designer.cs">
      <DependentUpon>InputConstructorDataForm.cs</DependentUpon>
    </Compile>
    <Compile Include="ProcessSessionBuilder\InputConstructorDataForm_ArrayInput.cs">
      <SubType>Form</SubType>
    </Compile>
    <Compile Include="ProcessSessionBuilder\InputConstructorDataForm_ArrayInput.Designer.cs">
      <DependentUpon>InputConstructorDataForm_ArrayInput.cs</DependentUpon>
    </Compile>
    <Compile Include="ProcessSessionBuilder\ProcessSessionBuilder.cs" />
    <Compile Include="ProcessSessionBuilder\ProcessSessionBuilderUI.cs">
      <SubType>UserControl</SubType>
    </Compile>
    <Compile Include="ProcessSessionBuilder\ProcessSessionBuilderUI.Designer.cs">
      <DependentUpon>ProcessSessionBuilderUI.cs</DependentUpon>
    </Compile>
    <Compile Include="Properties\AssemblyInfo.cs" />
    <EmbeddedResource Include="BasicFunctions\1D_Barcode\1D_BarcodeInspectForm.resx">
      <DependentUpon>1D_BarcodeInspectForm.cs</DependentUpon>
    </EmbeddedResource>
    <EmbeddedResource Include="BasicFunctions\1D_Barcode\1D_BarcodeInspectUI.resx">
      <DependentUpon>1D_BarcodeInspectUI.cs</DependentUpon>
    </EmbeddedResource>
    <EmbeddedResource Include="BasicFunctions\1D_Barcode\1D_BarcodeReaderForm.resx">
      <DependentUpon>1D_BarcodeReaderForm.cs</DependentUpon>
    </EmbeddedResource>
    <EmbeddedResource Include="BasicFunctions\1D_Barcode\1D_BarcodeReaderUI.resx">
      <DependentUpon>1D_BarcodeReaderUI.cs</DependentUpon>
    </EmbeddedResource>
    <EmbeddedResource Include="BasicFunctions\1D_Barcode\Inspect1D_BarcodeParameterUI.resx">
      <DependentUpon>Inspect1D_BarcodeParameterUI.cs</DependentUpon>
    </EmbeddedResource>
    <EmbeddedResource Include="BasicFunctions\1D_Barcode\Read1D_BarcodeParameterUI.resx">
      <DependentUpon>Read1D_BarcodeParameterUI.cs</DependentUpon>
    </EmbeddedResource>
    <EmbeddedResource Include="BasicFunctions\Brightness\BeightnessSettingForm.resx">
      <DependentUpon>BeightnessSettingForm.cs</DependentUpon>
    </EmbeddedResource>
    <EmbeddedResource Include="BasicFunctions\Brightness\ImgProcessBCG_UI.resx">
      <DependentUpon>ImgProcessBCG_UI.cs</DependentUpon>
    </EmbeddedResource>
    <EmbeddedResource Include="BasicFunctions\BrightParticleCenter\BrightParticleCenterFinderForm.resx">
      <DependentUpon>BrightParticleCenterFinderForm.cs</DependentUpon>
    </EmbeddedResource>
    <EmbeddedResource Include="BasicFunctions\BrightParticleCenter\ImgProcessBrightParticleCenter.resx">
      <DependentUpon>ImgProcessBrightParticleCenter.cs</DependentUpon>
    </EmbeddedResource>
    <EmbeddedResource Include="BasicFunctions\ContourAnalysis\ContourAnalysisForm.resx">
      <DependentUpon>ContourAnalysisForm.cs</DependentUpon>
    </EmbeddedResource>
    <EmbeddedResource Include="BasicFunctions\ContourAnalysis\ContourAnalysisParameterUI.resx">
      <DependentUpon>ContourAnalysisParameterUI.cs</DependentUpon>
    </EmbeddedResource>
    <EmbeddedResource Include="BasicFunctions\ContourAnalysis\ContourAnalysisUI.resx">
      <DependentUpon>ContourAnalysisUI.cs</DependentUpon>
    </EmbeddedResource>
    <EmbeddedResource Include="BasicFunctions\DataMatrix\DataMatrixReaderForm.resx">
      <DependentUpon>DataMatrixReaderForm.cs</DependentUpon>
    </EmbeddedResource>
    <EmbeddedResource Include="BasicFunctions\DataMatrix\DataMatrixReaderParameterUI.resx">
      <DependentUpon>DataMatrixReaderParameterUI.cs</DependentUpon>
    </EmbeddedResource>
    <EmbeddedResource Include="BasicFunctions\DataMatrix\DataMatrixReaderUI.resx">
      <DependentUpon>DataMatrixReaderUI.cs</DependentUpon>
    </EmbeddedResource>
    <EmbeddedResource Include="BasicFunctions\DefectInspection\GoldenTemplateComparisonForm.resx">
      <DependentUpon>GoldenTemplateComparisonForm.cs</DependentUpon>
    </EmbeddedResource>
    <EmbeddedResource Include="BasicFunctions\DefectInspection\GoldenTemplateComparisonUI.resx">
      <DependentUpon>GoldenTemplateComparisonUI.cs</DependentUpon>
    </EmbeddedResource>
    <EmbeddedResource Include="BasicFunctions\DefectInspection\GoldenTemplateParamterUI.resx">
      <DependentUpon>GoldenTemplateParamterUI.cs</DependentUpon>
    </EmbeddedResource>
    <EmbeddedResource Include="BasicFunctions\EdgeDetector\AdvancedEdgeDetectorParameterUI.resx">
      <DependentUpon>AdvancedEdgeDetectorParameterUI.cs</DependentUpon>
    </EmbeddedResource>
    <EmbeddedResource Include="BasicFunctions\EdgeDetector\EdgeDetectorForm.resx">
      <DependentUpon>EdgeDetectorForm.cs</DependentUpon>
    </EmbeddedResource>
    <EmbeddedResource Include="BasicFunctions\EdgeDetector\EdgeDetectorUI.resx">
      <DependentUpon>EdgeDetectorUI.cs</DependentUpon>
    </EmbeddedResource>
    <EmbeddedResource Include="BasicFunctions\EdgeDetector\SimpleEdgeDetectorParameterUI.resx">
      <DependentUpon>SimpleEdgeDetectorParameterUI.cs</DependentUpon>
    </EmbeddedResource>
    <EmbeddedResource Include="BasicFunctions\FindCircularEdge\CircularEdgeFinderForm.resx">
      <DependentUpon>CircularEdgeFinderForm.cs</DependentUpon>
    </EmbeddedResource>
    <EmbeddedResource Include="BasicFunctions\FindCircularEdge\CircularEdgeParameterUI.resx">
      <DependentUpon>CircularEdgeParameterUI.cs</DependentUpon>
    </EmbeddedResource>
    <EmbeddedResource Include="BasicFunctions\FindCircularEdge\ImgProcessCircularEdge.resx">
      <DependentUpon>ImgProcessCircularEdge.cs</DependentUpon>
    </EmbeddedResource>
    <EmbeddedResource Include="BasicFunctions\FindLineEdge\ImgProcessLineEdge.resx">
      <DependentUpon>ImgProcessLineEdge.cs</DependentUpon>
    </EmbeddedResource>
    <EmbeddedResource Include="BasicFunctions\FindLineEdge\LineEdgeFinderForm.resx">
      <DependentUpon>LineEdgeFinderForm.cs</DependentUpon>
    </EmbeddedResource>
    <EmbeddedResource Include="BasicFunctions\FindLineEdge\LineEdgeParameterUI.resx">
      <DependentUpon>LineEdgeParameterUI.cs</DependentUpon>
    </EmbeddedResource>
    <EmbeddedResource Include="BasicFunctions\Frame\RefFrameControl.resx">
      <DependentUpon>RefFrameControl.cs</DependentUpon>
    </EmbeddedResource>
    <EmbeddedResource Include="BasicFunctions\GeometricEdgePatternMatch\GeometricEdgeBasedPatternMatcherForm.resx">
      <DependentUpon>GeometricEdgeBasedPatternMatcherForm.cs</DependentUpon>
    </EmbeddedResource>
    <EmbeddedResource Include="BasicFunctions\GeometricEdgePatternMatch\GeometricEdgePatternMatchParameterUI.resx">
      <DependentUpon>GeometricEdgePatternMatchParameterUI.cs</DependentUpon>
    </EmbeddedResource>
    <EmbeddedResource Include="BasicFunctions\GeometricEdgePatternMatch\ImgProcessGeometricEdgePatternMatch.resx">
      <DependentUpon>ImgProcessGeometricEdgePatternMatch.cs</DependentUpon>
    </EmbeddedResource>
    <EmbeddedResource Include="BasicFunctions\GrayLookupTable\GrayLookupTableForm.resx">
      <DependentUpon>GrayLookupTableForm.cs</DependentUpon>
    </EmbeddedResource>
    <EmbeddedResource Include="BasicFunctions\GrayLookupTable\ImgProcessGrayLookupTable.resx">
      <DependentUpon>ImgProcessGrayLookupTable.cs</DependentUpon>
    </EmbeddedResource>
    <EmbeddedResource Include="BasicFunctions\GrayMorthology\GrayMorthologyForm.resx">
      <DependentUpon>GrayMorthologyForm.cs</DependentUpon>
    </EmbeddedResource>
    <EmbeddedResource Include="BasicFunctions\GrayMorthology\ImgProcessGrayMorthology.resx">
      <DependentUpon>ImgProcessGrayMorthology.cs</DependentUpon>
    </EmbeddedResource>
    <EmbeddedResource Include="BasicFunctions\HistogramCal\HistogramCalSettingForm.resx">
      <DependentUpon>HistogramCalSettingForm.cs</DependentUpon>
    </EmbeddedResource>
    <EmbeddedResource Include="BasicFunctions\HistogramCal\ImgProcessHistogramCal.resx">
      <DependentUpon>ImgProcessHistogramCal.cs</DependentUpon>
    </EmbeddedResource>
    <EmbeddedResource Include="BasicFunctions\ImageConfirmWindow.resx">
      <DependentUpon>ImageConfirmWindow.cs</DependentUpon>
    </EmbeddedResource>
    <EmbeddedResource Include="BasicFunctions\ImgSharpness\ImgProcessImgSharpness.resx">
      <DependentUpon>ImgProcessImgSharpness.cs</DependentUpon>
    </EmbeddedResource>
    <EmbeddedResource Include="BasicFunctions\ImgSharpness\ImgSharpnessForm.resx">
      <DependentUpon>ImgSharpnessForm.cs</DependentUpon>
    </EmbeddedResource>
    <EmbeddedResource Include="BasicFunctions\Morthology\ImgProcessMorthology.resx">
      <DependentUpon>ImgProcessMorthology.cs</DependentUpon>
    </EmbeddedResource>
    <EmbeddedResource Include="BasicFunctions\Morthology\MorthologyForm.resx">
      <DependentUpon>MorthologyForm.cs</DependentUpon>
    </EmbeddedResource>
    <EmbeddedResource Include="BasicFunctions\MultiPatternMatch\ImgProcessMultiPatternMatch.resx">
      <DependentUpon>ImgProcessMultiPatternMatch.cs</DependentUpon>
    </EmbeddedResource>
    <EmbeddedResource Include="BasicFunctions\MultiPatternMatch\MultiPatternMatcherForm.resx">
      <DependentUpon>MultiPatternMatcherForm.cs</DependentUpon>
    </EmbeddedResource>
    <EmbeddedResource Include="BasicFunctions\OCR\ImgProcessOCRReader.resx">
      <DependentUpon>ImgProcessOCRReader.cs</DependentUpon>
    </EmbeddedResource>
    <EmbeddedResource Include="BasicFunctions\OCR\OCRReaderForm.resx">
      <DependentUpon>OCRReaderForm.cs</DependentUpon>
    </EmbeddedResource>
    <EmbeddedResource Include="BasicFunctions\ParticleAnalysis\ImgProcessParticleAnalysis.resx">
      <DependentUpon>ImgProcessParticleAnalysis.cs</DependentUpon>
    </EmbeddedResource>
    <EmbeddedResource Include="BasicFunctions\ParticleAnalysis\ParticleAnalysisForm.resx">
      <DependentUpon>ParticleAnalysisForm.cs</DependentUpon>
    </EmbeddedResource>
    <EmbeddedResource Include="BasicFunctions\ParticleFilter\ImgProcessParticleFilter.resx">
      <DependentUpon>ImgProcessParticleFilter.cs</DependentUpon>
    </EmbeddedResource>
    <EmbeddedResource Include="BasicFunctions\ParticleFilter\ParticleFilterForm.resx">
      <DependentUpon>ParticleFilterForm.cs</DependentUpon>
    </EmbeddedResource>
    <EmbeddedResource Include="BasicFunctions\PatternMatch\ImgProcessPatternMatch.resx">
      <DependentUpon>ImgProcessPatternMatch.cs</DependentUpon>
    </EmbeddedResource>
    <EmbeddedResource Include="BasicFunctions\PatternMatch\PatternMatcherForm.resx">
      <DependentUpon>PatternMatcherForm.cs</DependentUpon>
    </EmbeddedResource>
    <EmbeddedResource Include="BasicFunctions\PatternMatch\PatternMatchParameterUI.resx">
      <DependentUpon>PatternMatchParameterUI.cs</DependentUpon>
    </EmbeddedResource>
    <EmbeddedResource Include="BasicFunctions\QRCode\QrCodeReaderSettingForm.resx">
      <DependentUpon>QrCodeReaderSettingForm.cs</DependentUpon>
    </EmbeddedResource>
    <EmbeddedResource Include="BasicFunctions\QRCode\QRReaderParameterUI.resx">
      <DependentUpon>QRReaderParameterUI.cs</DependentUpon>
    </EmbeddedResource>
    <EmbeddedResource Include="BasicFunctions\QRCode\QRReaderUI.resx">
      <DependentUpon>QRReaderUI.cs</DependentUpon>
    </EmbeddedResource>
    <EmbeddedResource Include="BasicFunctions\Quantify\ImgProcessQuantify.resx">
      <DependentUpon>ImgProcessQuantify.cs</DependentUpon>
    </EmbeddedResource>
    <EmbeddedResource Include="BasicFunctions\Quantify\QuantifyForm.resx">
      <DependentUpon>QuantifyForm.cs</DependentUpon>
    </EmbeddedResource>
    <EmbeddedResource Include="BasicFunctions\Quantify\QuantifyParameterUI.resx">
      <DependentUpon>QuantifyParameterUI.cs</DependentUpon>
    </EmbeddedResource>
    <EmbeddedResource Include="BasicFunctions\Rotate\ImageRotationSettingForm.resx">
      <DependentUpon>ImageRotationSettingForm.cs</DependentUpon>
    </EmbeddedResource>
    <EmbeddedResource Include="BasicFunctions\Rotate\ImgProcessRotation.resx">
      <DependentUpon>ImgProcessRotation.cs</DependentUpon>
    </EmbeddedResource>
    <EmbeddedResource Include="BasicFunctions\SharedMultiPatternMatch\ImgProcessSharedMultiPatternMatch.resx">
      <DependentUpon>ImgProcessSharedMultiPatternMatch.cs</DependentUpon>
    </EmbeddedResource>
    <EmbeddedResource Include="BasicFunctions\SharedMultiPatternMatch\SharedMultiPatternMatcherForm.resx">
      <DependentUpon>SharedMultiPatternMatcherForm.cs</DependentUpon>
    </EmbeddedResource>
    <EmbeddedResource Include="BasicFunctions\Threshold\ImgProcessThreshold.resx">
      <DependentUpon>ImgProcessThreshold.cs</DependentUpon>
    </EmbeddedResource>
    <EmbeddedResource Include="BasicFunctions\Threshold\ThresholdForm.resx">
      <DependentUpon>ThresholdForm.cs</DependentUpon>
    </EmbeddedResource>
    <EmbeddedResource Include="BasicFunctions\VarCalculation\ImgProcessVarCalculation.resx">
      <DependentUpon>ImgProcessVarCalculation.cs</DependentUpon>
    </EmbeddedResource>
    <EmbeddedResource Include="BasicFunctions\VarCalculation\VarCalculationForm.resx">
      <DependentUpon>VarCalculationForm.cs</DependentUpon>
    </EmbeddedResource>
    <EmbeddedResource Include="CCD_Light\CcdBasicFunctionUI.resx">
      <DependentUpon>CcdBasicFunctionUI.cs</DependentUpon>
    </EmbeddedResource>
    <EmbeddedResource Include="CCD_Light\CcdExpTimeUI.resx">
      <DependentUpon>CcdExpTimeUI.cs</DependentUpon>
    </EmbeddedResource>
    <EmbeddedResource Include="CCD_Light\Lens\LensControlUI.resx">
      <DependentUpon>LensControlUI.cs</DependentUpon>
    </EmbeddedResource>
    <EmbeddedResource Include="CCD_Light\LightIntensityUI.resx">
      <DependentUpon>LightIntensityUI.cs</DependentUpon>
    </EmbeddedResource>
    <EmbeddedResource Include="NIViewer\NIViewer.resx">
      <DependentUpon>NIViewer.cs</DependentUpon>
    </EmbeddedResource>
    <EmbeddedResource Include="ProcessSessionBuilder\InputConstructorDataForm.resx">
      <DependentUpon>InputConstructorDataForm.cs</DependentUpon>
    </EmbeddedResource>
    <EmbeddedResource Include="ProcessSessionBuilder\InputConstructorDataForm_ArrayInput.resx">
      <DependentUpon>InputConstructorDataForm_ArrayInput.cs</DependentUpon>
    </EmbeddedResource>
    <EmbeddedResource Include="ProcessSessionBuilder\ProcessSessionBuilderUI.resx">
      <DependentUpon>ProcessSessionBuilderUI.cs</DependentUpon>
    </EmbeddedResource>
    <EmbeddedResource Include="Properties\Resources.resx">
      <Generator>ResXFileCodeGenerator</Generator>
      <LastGenOutput>Resources.Designer.cs</LastGenOutput>
      <SubType>Designer</SubType>
    </EmbeddedResource>
    <Compile Include="Properties\Resources.Designer.cs">
      <AutoGen>True</AutoGen>
      <DependentUpon>Resources.resx</DependentUpon>
      <DesignTime>True</DesignTime>
    </Compile>
    <EmbeddedResource Include="Resources\Language\CcdBasicFunctionUI.en-US.resx" />
    <EmbeddedResource Include="Resources\Language\CcdBasicFunctionUI.zh-TW.resx" />
    <EmbeddedResource Include="Resources\Language\CcdExpTimeUI.en-US.resx" />
    <EmbeddedResource Include="Resources\Language\CcdExpTimeUI.zh-TW.resx" />
    <EmbeddedResource Include="Resources\Language\ProcessSessionBuilderUI.en-US.resx" />
    <EmbeddedResource Include="Resources\Language\ProcessSessionBuilderUI.zh-TW.resx" />
    <None Include="Properties\Settings.settings">
      <Generator>SettingsSingleFileGenerator</Generator>
      <LastGenOutput>Settings.Designer.cs</LastGenOutput>
    </None>
    <Compile Include="Properties\Settings.Designer.cs">
      <AutoGen>True</AutoGen>
      <DependentUpon>Settings.settings</DependentUpon>
      <DesignTimeSharedInput>True</DesignTimeSharedInput>
    </Compile>
  </ItemGroup>
  <ItemGroup>
    <None Include="App.config" />
  </ItemGroup>
  <ItemGroup />
  <ItemGroup>
    <None Include="Resources\icon-viewer-back.png" />
  </ItemGroup>
  <ItemGroup>
    <None Include="Resources\icon-viewer-expand.png" />
  </ItemGroup>
  <ItemGroup>
    <None Include="Resources\icon-viewer-grab.png" />
  </ItemGroup>
  <ItemGroup>
    <None Include="Resources\icon-viewer-link.png" />
  </ItemGroup>
  <ItemGroup>
    <None Include="Resources\icon-viewer-live.png" />
  </ItemGroup>
  <ItemGroup>
    <None Include="Resources\icon-viewer-out.png" />
  </ItemGroup>
  <ItemGroup>
    <None Include="Resources\icon-viewer-pause.png" />
  </ItemGroup>
  <ItemGroup>
    <None Include="Resources\icon-viewer-snap.png" />
  </ItemGroup>
  <ItemGroup>
    <None Include="Resources\icon-viewer-stop.png" />
  </ItemGroup>
  <ItemGroup>
    <None Include="Resources\icon-viewer-view.png" />
  </ItemGroup>
  <ItemGroup>
    <None Include="Resources\icon-viewer-open.png" />
  </ItemGroup>
  <ItemGroup>
    <None Include="Resources\icon-viewer-save.png" />
  </ItemGroup>
  <ItemGroup>
    <ProjectReference Include="..\mtd-share-lib-iocontrol\IoControl.csproj">
      <Project>{AD71FACB-6CB5-48D2-BB3E-5A30D1BA2476}</Project>
      <Name>IoControl</Name>
    </ProjectReference>
    <ProjectReference Include="..\mtd-share-lib-mtdframework\MtdFramework.csproj">
      <Project>{122C603F-FD9C-443B-9A7C-2DB195FAA88B}</Project>
      <Name>MtdFramework</Name>
    </ProjectReference>
    <ProjectReference Include="..\mtd-share-lib-mtdlibrary\MtdLibrary.csproj">
      <Project>{4f7b8c77-628e-484d-9b74-0a921dff0070}</Project>
      <Name>MtdLibrary</Name>
    </ProjectReference>
    <ProjectReference Include="..\MtdLibrary.Data\MtdLibrary.Data.csproj">
      <Project>{F00E2224-15ED-43D0-B2F2-F213CEBFC1BB}</Project>
      <Name>MtdLibrary.Data</Name>
    </ProjectReference>
    <ProjectReference Include="..\MtdLibrary.DisplayControl.Base\MtdLibrary.DisplayControl.Base.csproj">
      <Project>{0838D717-B727-454A-927E-45A44BE65942}</Project>
      <Name>MtdLibrary.DisplayControl.Base</Name>
    </ProjectReference>
    <ProjectReference Include="..\MtdLibrary.Tool\MtdLibrary.Tool.csproj">
      <Project>{FE293083-4576-4BC3-81CB-849B2AAF2744}</Project>
      <Name>MtdLibrary.Tool</Name>
    </ProjectReference>
  </ItemGroup>
  <Import Project="$(MSBuildToolsPath)\Microsoft.CSharp.targets" />
  <PropertyGroup>
    <PostBuildEvent>copy $(ProjectDir)lib\*.dll $(TargetDir) /y</PostBuildEvent>
  </PropertyGroup>
  <!-- To modify your build process, add your task inside one of the targets below and uncomment it. 
       Other similar extension points exist, see Microsoft.Common.targets.
  <Target Name="BeforeBuild">
  </Target>
  <Target Name="AfterBuild">
  </Target>
  -->
</Project>

```