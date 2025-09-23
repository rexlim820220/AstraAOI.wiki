為甚麼我得到的結果都是像下面的亂碼啊?

```

PS D:\TY_AXM25_DOE> cd .\SharedLibraries\
PS D:\TY_AXM25_DOE\SharedLibraries> findstr /s /i /n "Basler" *.*
mtd-share-lib-mtdalignment\bin\Debug\Basler.Pylon.dll:22977:臒煓苪繼,d|?h~腫?H\?>??????????4?0k倏

 !":?????????FINDSTR: 寫入錯誤
PS D:\TY_AXM25_DOE\SharedLibraries> findstr /s /i /n "pylon" *.*
mtd-share-lib-mtdalignment\App.config:17:        <assemblyIdentity name="PylonC.NET" publicKeyToken="a77e8471c5919d5a" culture="neutral"/>
mtd-share-lib-mtdalignment\bin\Debug\Basler.Pylon.dll:22977:臒煓苪繼,d|?h~腫?H\?>??????????4?0k倏

 !":?????????FINDSTR: 寫入錯誤
PS D:\TY_AXM25_DOE\SharedLibraries> findstr /s /i /n "Pylon" *.*
mtd-share-lib-mtdalignment\App.config:17:        <assemblyIdentity name="PylonC.NET" publicKeyToken="a77e8471c5919d5a" culture="neutral"/>
mtd-share-lib-mtdalignment\bin\Debug\Basler.Pylon.dll:22977:臒煓苪繼,d|?h~腫?H\?>??????????4?0k倏

 !":?????????FINDSTR: 寫入錯誤
PS D:\TY_AXM25_DOE\SharedLibraries> findstr /s /i /n "Basler.Pylon" *.*
mtd-share-lib-mtdalignment\bin\Debug\Basler.Pylon.dll:22978:檄("?D?P? "?x?卞檢 d:\jenkinscore\workspace\pylon-release_release_6.2.0@2\packages\genicamforpylon.3.1.0.5246\lib\native\library\cpp\include\base\gcutilities.hINTEGRAL_CAST failed"?d?? CameraFinderEnumeration by serial number '%hs' returned %u results. Using first result.ConfigurationRequired device info object not available.PylonNET.InfoFINDSTR: 寫入錯誤
PS D:\TY_AXM25_DOE\SharedLibraries> findstr /s /i /n "System.Net.Http" *.*
AdvMotProject\AdvMotProject.csproj:47:    <Reference Include="System.Net.Http" />
AdvMotProject\obj\Debug\AdvMotProject.csprojResolveAssemblyReference.cache:6:hC:\Program Files (x86)\Reference Assemblies\Microsoft\Framework\.NETFramework\v4.7.2\System.Net.Http.dll
iC:\Program Files (x86)\Reference Assemblies\Microsoft\Framework\.NETFramework\v4.7.2\Microsoft.CSharp.dll
aC:\Program Files (x86)\Reference Assemblies\Microsoft\Framework\.NETFramework\v4.7.2\mscorlib.dlldC:\Program Files (x86)\Reference Assemblies\Microsoft\Framework\.NETFramework\v4.7.2\System.Core.dllcC:\Program Files (x86)\Reference Assemblies\Microsoft\Framework\.NETFramework\v4.7.2\System.Xml.dll
AdvMotProject\obj\Debug\DesignTimeResolveAssemblyReferencesInput.cache:7:?D:\TY_AXM25_DOE\SharedLibraries\AdvMotProject\lib\AdvMotAPI.dlliC:\Program Files (x86)\Reference Assemblies\Microsoft\Framework\.NETFramework\v4.7.2\Microsoft.CSharp.dllC:\Program Files (x86)\Reference Assemblies\Microsoft\Framework\.NETFramework\v4.7.2\mscorlib.dlldC:\Program Files (x86)\Reference Assemblies\Microsoft\Framework\.NETFramework\v4.7.2\System.Core.dllvC:\Program Files (x86)\Reference Assemblies\Microsoft\Framework\.NETFramework\v4.7.2\System.Data.DataSetExtensions.dlldC:\Program Files (x86)\Reference Assemblies\Microsoft\Framework\.NETFramework\v4.7.2\System.Data.dll_C:\Program Files (x86)\Reference Assemblies\Microsoft\Framework\.NETFramework\v4.7.2\System.dll hC:\Program Files (x86)\Reference Assemblies\Microsoft\Framework\.NETFramework\v4.7.2\System.Net.Http.dll!cC:\Program Files (x86)\Reference Assemblies\Microsoft\Framework\.NETFramework\v4.7.2\System.Xml.dll"hC:\Program Files (x86)\Reference Assemblies\Microsoft\Framework\.NETFramework\v4.7.2\System.Xml.Linq.dll?System.Collections.Generic.List`1[[System.Collections.Generic.KeyValuePair`2[[System.String, mscorlib, Version=4.0.0.0, Culture=neutral, PublicKeyToken=b77a5c561934e089],[System.Collections.Generic.List`1[[System.Collections.Generic.KeyValuePair`2[[System.String, mscorlib, Version=4.0.0.0, Culture=neutral, PublicKeyToken=b77a5c561934e089],[System.String, mscorlib, Version=4.0.0.0, Culture=neutral, PublicKeyToken=b77a5c561934e089]], mscorlib, Version=4.0.0.0, Culture=neutral, PFINDSTR: 寫入錯誤
```