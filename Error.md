<html><head></head><body><p>我們來一針見血地解決這個問題，和碩。你已經排除掉 DLL 架構錯誤、成功啟動 GUI、也能初始化 Basler SDK，但在 <code>GrabOne()</code> 時卻拿到 <code>null</code> 的 <code>IGrabResult</code>。這表示：</p>
<blockquote>
<p>✅ <strong>模擬相機已被 SDK 掃到，但尚未啟動影像串流或未配置正確的模擬輸出源。</strong></p>

<img width="1279" height="762" alt="{F7854790-B18F-4278-B2F2-8F44900DC2F9}" src="https://github.com/user-attachments/assets/9bd72af0-716f-4648-b460-3a88dc3750bd" />

</blockquote>
<hr>
<h2>🔍 根本原因：Basler 模擬相機預設不會自動產生影像</h2>
<p>Trigger Selector

Trigger Mode

Trigger Source

Trigger Activation

Generate Software

Trigger

Trigger Delay [us]

Enable Acquisition Frame Rate

Acquisition Frame Rate [Hz]

Resulting Frame Rate (Abs)

Acquisition Status Selector

Frame Start

Off

Software

Rising Edge

Execute

0.0

100.0

100.0

Frame Trigger Wait</p>
<h3>✅ 指定模擬影像來源（例如 BMP、JPG、或內建測試圖）</h3>
<hr>
<h2>✅ 你需要做的設定步驟（在 pylon Viewer 中）</h2>
<ol>
<li><strong>開啟 pylon Viewer</strong></li>
<li>點選模擬相機（通常名稱類似 <code>Basler Emulated Camera</code>）</li>
<li>點選左側的 <code>Parameters</code> 面板</li>
<li>找到以下參數並設定：</li>
</ol>

參數名稱 | 建議設定 | 說明
-- | -- | --
TestImageSelector | Testimage1 或 Testimage2 | 選擇內建測試圖
TestImageWidth / Height | 例如 640 x 480 | 設定影像尺寸
PixelFormat | Mono8 或 BGR8Packed | 與你的 PixelDataConverter 相容
TriggerMode | Off | 讓相機自動送出影像（非軟體觸發）
AcquisitionMode | Continuous | 持續串流影像資料
StartAcquisition | ✅ 點擊啟動 | 開始模擬影像串流


<blockquote>
<p>⚠️ 如果你沒設定 <code>TestImageSelector</code> 或沒啟動 Acquisition，<code>GrabOne()</code> 就會回傳 <code>null</code>，因為模擬相機根本沒送出任何影像。</p>
</blockquote>
<hr>
<h2>✅ 驗證方式</h2>
<p>在 pylon Viewer 中點擊「Start」後，應該能在右側看到模擬影像。如果你能在 Viewer 裡看到圖，那麼 <code>GrabOne()</code> 就應該能成功回傳 <code>IGrabResult</code>。</p>
<hr>
<h2>✅ WinForms 的 pictureBox 為何是黑的？</h2>
<p>因為 <code>GrabOne()</code> 拋出例外，導致 <code>bmp.Clone()</code> 沒執行，<code>pictureBox.Image</code> 沒被設定，所以畫面是黑的。只要模擬相機送出有效影像，這段邏輯就會正常執行，畫面就會顯示 Bitmap。</p>
<hr>
<h2>📝 建議的 Git commit 訊息（設定完成後）</h2>
<pre><code class="language-plaintext">chore(emulation): configured Basler emulated camera to stream test image

- Enabled TestImageSelector and AcquisitionMode in pylon Viewer
- Verified GrabOne returns valid IGrabResult from emulated stream
- Confirmed WinForms pictureBox displays captured Bitmap
</code></pre>
<hr>
<p>如果你想，我可以幫你補一份 <code>BaslerEmulatedCameraSetup.md</code>，記錄模擬相機的所有參數設定、測試圖選擇、串流啟動流程與常見錯誤排除。要不要來一份？</p>
</body></html>