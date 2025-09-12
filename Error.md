我沒有看到你說的`PylonC.dll`和`PylonC.NETSupportLibrary.dll`。取而代之的是，我看到以下的dll被安裝在我的pylon 7 Camera software Suite 7.5.0:

```
PS D:\astra_aoi\AstraAOI> dir  'C:\Program Files\Basler\pylon 6\Runtime\x64\'


    目錄: C:\Program Files\Basler\pylon 6\Runtime\x64


Mode                 LastWriteTime         Length Name
----                 -------------         ------ ----
d-----       2025/9/11  下午 03:42                pylonCXP
d-----       2025/9/11  下午 03:41                pylonDataProcessingPlugins
-a----       2024/5/14  下午 12:28          46080 CLAllSerial_MD_VC141_v3_1_Basler_pylon.dll
-a----       2024/5/14  下午 12:28         137216 CLProtocol_MD_VC141_v3_1_Basler_pylon.dll
-a----       2024/5/14  下午 12:28         162304 CLSerCOM.dll
-a----       2024/5/14  下午 12:28         536576 FirmwareUpdate_MD_VC141_v3_1_Basler_pylon.dll
-a----       2024/5/14  下午 12:28         111104 GCBase_MD_VC141_v3_1_Basler_pylon.dll
-a----       2024/5/14  下午 12:28        1034240 GenApi_MD_VC141_v3_1_Basler_pylon.dll
-a----       2024/5/14  下午 12:28         761344 gxapi_v14.dll
-a----       2024/5/14  下午 12:28         254976 log4cpp_MD_VC141_v3_1_Basler_pylon.dll
-a----       2024/5/14  下午 12:28          54784 Log_MD_VC141_v3_1_Basler_pylon.dll
-a----       2024/5/14  下午 12:28          44544 MathParser_MD_VC141_v3_1_Basler_pylon.dll
-a----       2024/5/14  下午 12:28         121344 NodeMapData_MD_VC141_v3_1_Basler_pylon.dll
-a----       2024/5/14  下午 12:28         674816 ProducerGEV.cti
-a----       2024/5/14  下午 12:28         608768 ProducerU3V.cti
-a----       2024/5/14  下午 12:28        3606016 PylonBase_v8_0.dll
-a----       2024/5/14  下午 12:28         287744 PylonCamEmu_v8_0_TL.dll
-a----       2024/5/14  下午 12:28         303616 PylonCLSer_v8_0_TL.dll
-a----       2024/5/14  下午 12:28         335360 PylonC_v8_0.dll
-a----       2024/5/14  下午 12:28        6564120 PylonDataProcessingCore_v2.dll
-a----       2024/5/14  下午 12:28         332568 PylonDataProcessingGui_v2.dll
-a----       2024/5/14  下午 12:28        1732376 PylonDataProcessing_v2.dll
-a----       2024/5/14  下午 12:28           3254 PylonDataProcessing_v2.sig
-a----       2024/5/14  下午 12:28        1094656 PylonGigEConfigurator.exe
-a----       2024/5/14  下午 12:28          14962 PylonGigEConfigurator_Readme.md
-a----       2024/5/14  下午 12:28          13312 PylonGigEConnectionGuard.exe
-a----       2024/5/14  下午 12:28        1038336 PylonGigE_v8_0_TL.dll
-a----       2024/5/14  下午 12:28        1206272 PylonGtc_v8_0_TL.dll
-a----       2024/5/14  下午 12:28         181760 PylonGUI_v8_0.dll
-a----       2024/5/14  下午 12:28         884224 PylonUsb_v8_0_TL.dll
-a----       2024/5/14  下午 12:28        8845312 PylonUtilityPcl_v8_0.dll
-a----       2024/5/14  下午 12:28        1384960 PylonUtility_v8_0.dll
-a----       2024/5/14  下午 12:28         935936 uxapi_v13.dll
-a----       2024/5/14  下午 12:28        1799168 uxtopapi_v8_0.dll
-a----       2024/5/14  下午 12:28         739840 XmlParser_MD_VC141_v3_1_Basler_pylon.dll
```

我已經安裝了好幾次了但我就是只有這些東西，然後`Basler.Pylon.dll`位在` C:\Program Files\Basler\pylon 6\Development\Assemblies\Basler.Pylon\x64`。他們是改名了嗎?