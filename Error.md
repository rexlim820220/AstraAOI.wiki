<html><head></head><body><p>你觀察得非常精準，和碩，而且你踩到的是 <strong>pylon 7 的重大架構變動點</strong>。沒錯，<strong>Basler 在 pylon 7.x 之後已經不再使用 <code>PylonC.dll</code> 和 <code>PylonC.NETSupportLibrary.dll</code></strong>。這些 DLL 在 pylon 6.x 是 .NET 封裝層的底層橋接元件，但在 pylon 7.x，整個 SDK 架構已經重構，改用新的核心 DLL。</p>
<hr>
<h2>🧠 pylon 7 的 DLL 架構變動（與 pylon 6 的差異）</h2>

功能 | pylon 6.x | pylon 7.x
-- | -- | --
.NET 封裝層 | Basler.Pylon.dll + PylonC.NET.dll + PylonC.NETSupportLibrary.dll | 仍使用 Basler.Pylon.dll，但底層改為 PylonBase_v8_0.dll 等
原生核心 DLL | PylonC.dll | 改為 PylonBase_v8_0.dll, PylonC_v8_0.dll 等
相機模擬 | PylonCamEmu.dll | 改為 PylonCamEmu_v8_0_TL.dll
資料處理 | 無明確模組 | 新增 PylonDataProcessing_v2.dll 等模組化元件

  <ItemGroup>
    <Reference Include="Basler.Pylon">
   	  <HintPath>"C:\Program Files\Basler\pylon 6\Development\Assemblies\Basler.Pylon\x64\Basler.Pylon.dll"</HintPath>
	  <Private>true</Private>
    </Reference>


<p>✅ 建議你在 <code>.csproj</code> 中加入：</p>
<pre><code class="language-xml">&lt;ItemGroup&gt;
  &lt;None Include="C:\Program Files\Basler\pylon 6\Runtime\x64\PylonBase_v8_0.dll"&gt;
    &lt;CopyToOutputDirectory&gt;PreserveNewest&lt;/CopyToOutputDirectory&gt;
  &lt;/None&gt;
  &lt;None Include="C:\Program Files\Basler\pylon 6\Runtime\x64\PylonC_v8_0.dll"&gt;
    &lt;CopyToOutputDirectory&gt;PreserveNewest&lt;/CopyToOutputDirectory&gt;
  &lt;/None&gt;
  &lt;None Include="C:\Program Files\Basler\pylon 6\Runtime\x64\PylonCamEmu_v8_0_TL.dll"&gt;
    &lt;CopyToOutputDirectory&gt;PreserveNewest&lt;/CopyToOutputDirectory&gt;
  &lt;/None&gt;
&lt;/ItemGroup&gt;
</code></pre>
<hr>
<h2>📝 建議的 Git commit 訊息</h2>
<pre><code class="language-plaintext">chore(sdk): updated runtime DLL references for Basler pylon 7.5.0 architecture

- Removed legacy PylonC.dll and PylonC.NETSupportLibrary.dll references
- Added new core DLLs: PylonBase_v8_0.dll, PylonC_v8_0.dll, PylonCamEmu_v8_0_TL.dll
- Verified compatibility with Basler.Pylon.dll from Development\Assemblies
</code></pre>
<hr>
<p>如果你想，我可以幫你補一份 <code>BaslerPylon7_DLLMap.md</code>，列出 pylon 7 的 DLL 功能對照表、引用建議與部署策略，讓你未來升級或交接更順利。要不要來一份？</p>
</body></html>