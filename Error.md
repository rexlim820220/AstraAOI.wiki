你完全抓到問題核心了，和碩。這個錯誤訊息：

> **"Object reference not set to an instance of an object."**

代表你在 `BtnGrab_Click` 的某個地方，**使用了一個尚未初始化的物件**。根據你提供的程式碼與 GUI 截圖，最可能的原因是：

---

## 🔍 問題來源分析：`_camera.GrabOne(5000)` 回傳了 `null`

你目前的 `GrabOne()` 方法是這樣設計的：

```csharp
public Bitmap GrabOne(int timeoutMs = 5000)
{
    if (_camera == null || !_camera.IsOpen)
        throw new InvalidOperationException("Camera is not open.");

    using IGrabResult result = _camera.StreamGrabber.RetrieveResult(timeoutMs, TimeoutHandling.ThrowException);
    if (!result.GrabSucceeded)
        throw new Exception("Grab failed.");

    return new Bitmap(result.Width, result.Height, PixelFormat.Format24bppRgb); // ← 這裡可能是空白圖
}
```

這段邏輯有幾個潛在問題：

1. **你回傳的 Bitmap 是空白的，沒有填入影像資料**
2. **如果 `GrabOne()` 回傳 `null` 或 `Bitmap` 建構失敗，`bmp.Clone()` 就會爆炸**
3. **你沒有使用 `PixelDataConverter` 將 `IGrabResult` 轉成真正的影像**

---

## ✅ 解法一：補上 `PixelDataConverter` 將影像資料轉成 Bitmap

```csharp
public Bitmap GrabOne(int timeoutMs = 5000)
{
    if (_camera == null || !_camera.IsOpen)
        throw new InvalidOperationException("Camera is not open.");

    using IGrabResult result = _camera.StreamGrabber.RetrieveResult(timeoutMs, TimeoutHandling.ThrowException);
    if (!result.GrabSucceeded)
        throw new Exception("Grab failed.");

    PixelDataConverter converter = new PixelDataConverter();
    Bitmap bitmap = new Bitmap(result.Width, result.Height, PixelFormat.Format24bppRgb);
    BitmapData bmpData = bitmap.LockBits(new Rectangle(0, 0, bitmap.Width, bitmap.Height),
                                          ImageLockMode.WriteOnly, bitmap.PixelFormat);

    converter.OutputPixelFormat = PixelType.BGR8packed;
    converter.Convert(bmpData.Scan0, bmpData.Stride * bitmap.Height, result);

    bitmap.UnlockBits(bmpData);
    return bitmap;
}
```

這樣你就能拿到真正的影像資料，而不是空白圖。

---

## ✅ 解法二：在 `BtnGrab_Click` 中加入 null 檢查

```csharp
using (var bmp = _camera.GrabOne(5000))
{
    if (bmp == null)
        throw new Exception("GrabOne returned null bitmap.");

    pictureBox.Image?.Dispose();
    pictureBox.Image = (Bitmap)bmp.Clone();
}
```

這樣可以防止 `bmp.Clone()` 對 null 呼叫而爆炸。

---

## ✅ 解法三：在 `GrabOne()` 中加入防禦性檢查

```csharp
if (result.PixelData == null || result.Width == 0 || result.Height == 0)
    throw new Exception("Invalid image data.");
```

---

## 📝 建議的 Git commit 訊息

```plaintext
fix(grab): resolved null reference exception by converting IGrabResult to valid Bitmap

- Added PixelDataConverter to extract image data from grab result
- Added null checks and defensive error handling in GrabOne and BtnGrab_Click
- Verified image display in WinForms PictureBox
```
