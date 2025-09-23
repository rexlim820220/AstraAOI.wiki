<html><head></head><body><p>你現在的專案架構已經很清楚，若你想透過 <code>git diff</code> 來檢查或提交修改的程式碼，這裡是完整的操作流程與建議：</p>
<hr>
<h2>✅ 如何使用 <code>git diff</code> 加入修改的程式</h2>
<h3>🧩 前提條件</h3>
<ul>
<li>你已經在 <code>TestCsharpMotion</code> 資料夾下執行 <code>git init</code> 並建立了 Git 專案</li>
<li>所有原始檔案已經被加入並 commit 過一次（即有乾淨的 base）</li>
</ul>
<hr>
<h3>🪛 修改流程步驟</h3>
<ol>
<li><p><strong>修改你的程式碼</strong></p>
<ul>
<li>例如你在 <code>ArmController.cs</code> 加入了對 RC+ 或 Pylon 的模擬邏輯</li>
<li>或你在 <code>StateMachine.cs</code> 加入了新的狀態或流程</li>
</ul></li>
<li><p><strong>執行 <code>git diff</code> 查看變更</strong></p>
<pre><code class="language-bash">git diff
</code></pre>
<p>這會顯示所有尚未加入 staging 的修改內容，格式如下：</p>
<pre><code class="language-diff">diff --git a/TestCsharpMotion/ArmController.cs b/TestCsharpMotion/ArmController.cs
index 1234567..89abcde 100644
--- a/TestCsharpMotion/ArmController.cs
+++ b/TestCsharpMotion/ArmController.cs
@@ -10,6 +10,10 @@ public class ArmController
     public void Pick() =&gt; Console.WriteLine("夾爪夾取物品");
     public void MoveTo(string position) =&gt; Console.WriteLine($"手臂移動到位置 {position}");
     public void Place() =&gt; Console.WriteLine("夾爪放下物品");
+
+    public void SimulateRCPlusCommand(string cmd)
+    {
+        Console.WriteLine($"[RC+] 模擬執行命令: {cmd}");
+    }
</code></pre></li>
<li><p><strong>加入修改到 staging 區</strong></p>
<pre><code class="language-bash">git add TestCsharpMotion/ArmController.cs
</code></pre></li>
<li><p><strong>提交修改</strong></p>
<pre><code class="language-bash">git commit -m "Add RC+ simulation method to ArmController"
</code></pre></li>
</ol>
<hr>
<h2>🧠 建議 commit message 模板</h2>

修改內容 | 建議 commit message
-- | --
加入 RC+ 模擬方法 | Add RC+ simulation method to ArmController
整合 Pylon 相機模組 | Integrate PylonCamera_V62 from SharedLibraries into CameraModule
重構流程為狀態機 | Refactor workflow logic into StateMachine with FSM structure
引入 SharedLibraries | Reference shared camera and IO libraries from SharedLibraries folder


<hr>
<h2>🛠 小提醒</h2>
<ul>
<li>如果你要引用 <code>SharedLibraries</code> 裡的 <code>.cs</code> 檔案，請確認：
<ul>
<li><code>TestCsharpMotion.csproj</code> 中有包含這些檔案或資料夾</li>
<li>或你將 <code>SharedLibraries</code> 加入為另一個專案並在 <code>.sln</code> 中引用</li>
</ul></li>
</ul>
<hr>
</body></html>