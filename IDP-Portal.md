你提供的錯誤訊息非常完整，這讓我可以精準地幫你分析。這些錯誤主要來自兩個方向：**編譯器環境不一致**與**缺少必要的組件或設定**。以下是詳細評估與解法：

---

## 🧠 錯誤類型總覽

### ❌ MSB4062：無法載入 Microsoft.Build.Tasks.AL
> 無法從組件 `Microsoft.Build.Tasks.Core` 載入 `Microsoft.Build.Tasks.AL` 工作

**可能原因：**
- 你的電腦缺少某些 .NET Framework SDK 元件（不是 .NET Core）
- 原專案可能是用 **.NET Framework**（例如 4.7.2）而不是 **.NET Core/.NET 5**
- `AL` 是 Assembly Linker，通常用於嵌入資源或產生 satelite assemblies

**解法：**
- 安裝 Visual Studio 的「.NET Framework 開發工具」工作負載
- 或手動安裝 `.NET Framework Targeting Pack`（例如 4.7.2）

---

### ❌ MSB3822 / MSB3823：System.Resources.Extensions 缺失
> 非字串資源需要 `System.Resources.Extensions` 組件，但找不到

**可能原因：**
- 專案使用了 `.resx` 檔案中非字串資源（例如圖片、物件）
- 你的電腦缺少 `System.Resources.Extensions.dll`

**解法：**
- 在專案中加入 NuGet 套件：

```bash
dotnet add package System.Resources.Extensions
```

- 或在 `.csproj` 中加入：

```xml
<ItemGroup>
  <PackageReference Include="System.Resources.Extensions" Version="5.0.0" />
</ItemGroup>
```

---

### ❌ MSB3823：需要設定 `GenerateResourceUsePreserializedResources`
> 非字串資源需要設定 `GenerateResourceUsePreserializedResources = true`

**解法：**
在有 `.resx` 的專案中（例如 `MtdLibrary.csproj`），加入以下設定：

```xml
<PropertyGroup>
  <GenerateResourceUsePreserializedResources>true</GenerateResourceUsePreserializedResources>
</PropertyGroup>
```

---

## ✅ 建議的修復步驟

1. **確認原專案使用的 .NET 版本與 SDK**
   - 是 .NET Framework 還是 .NET Core？
   - 若是 .NET Framework，請使用 Visual Studio 開啟並建置

2. **安裝必要的 SDK 或工作負載**
   - Visual Studio → 安裝 `.NET Framework 開發工具`
   - 或安裝 `.NET Framework Targeting Pack`（例如 4.7.2）

3. **補齊 NuGet 套件**
   - `System.Resources.Extensions`
   - 其他可能缺的：`Microsoft.Build.Tasks.Core`

4. **修正 `.csproj` 設定**
   - 加入 `GenerateResourceUsePreserializedResources`
   - 確保所有資源檔 `.resx` 都正確設定

---

## 📝 Git Commit 建議（修復後）

```bash
git commit -m "Fix build errors by adding System.Resources.Extensions and correcting resource settings"
```

或中文版本：

```bash
git commit -m "修正建置錯誤：加入 System.Resources.Extensions 套件並調整資源設定"
```

---

如果你願意提供 `MtdLibrary.csproj` 的內容，我可以幫你直接補上正確的設定段落。或者你想知道如何在 Visual Studio 裡快速修復這些錯誤，我也可以一步步帶你操作。要不要我幫你補一份修正後的 `.csproj` 範例？