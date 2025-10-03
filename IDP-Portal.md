git commit -m "Fix config.ini encoding and path to resolve missing section error"

絕對可以！你現在看到的那些檔案（`.exe`, `.dll`, `.pdb`, `.log`, `obj/`, `bin/` 等）都是編譯產物或執行時生成的檔案，**不應該加入版本控制**。以下是一份適用於 C#/.NET 專案的 `.gitignore`，可以幫你乾淨地忽略這些內容：

---

### 📄 `.gitignore` 建議內容

```gitignore
# Build artifacts
bin/
obj/
*.exe
*.dll
*.pdb
*.cache
*.log
*.config
*.db
*.csv
*.json
*.xml
*.resources
*.user
*.vspscc
*.csproj.user
*.csproj.CopyComplete
*.csproj.FileListAbsolute.txt
*.csproj.CoreCompileInputs.cache
*.csproj.GenerateResource.cache
*.csproj.AssemblyReference.cache

# Debug folders and logs
Debug/
Release/
*.log
RawData/
*.TestLog/
*.BigDataTestLog/

# NuGet packages
*.nupkg
packages/
*.nuspec

# Visual Studio folders
.vs/
*.suo
*.sln.docstates
*.sln.ide

# Resharper and Rider
.idea/
*.DotSettings.user

# Localization
*.zh-TW/
*.en-US/

# Temporary files
*.tmp
*.bak
*.swp

# Others
dll/
```

---

### ✅ 使用方式

1. 在你的專案根目錄建立 `.gitignore` 檔案（如果尚未存在）
2. 將上述內容貼入並儲存
3. 清理已追蹤的編譯檔案（一次性操作）：

```bash
git rm -r --cached .
git add .
git commit -m "Apply .gitignore to remove build artifacts from version control"
```

---

這樣你的 Git 專案就會乾淨許多，只保留原始碼與必要設定。如果你有特殊的資料夾（例如 `Para/` 或 `Database/`）想保留 `.ini` 或 `.csv`，我也可以幫你加上例外條件。要不要我幫你加上「保留 config.ini」的設定？

```
git commit -m "Fix virtualDio access in Assem_Form.cs by adding public methods to VirtualIOCard

- Added GetInputState and SetInputState to VirtualIOCard to encapsulate virtualDio operations.
- Updated BtnSimulateItemA_Click and BtnSimulateItemC_Click in Assem_Form.cs to use new public methods.
- Tested sensor simulation and automation flow with IOTable.csv (Upper_In_Sensor, Upper_Out_Sensor).
```


```
PS D:\TestCsharpMotion> git branch
  DEV
* task/sharedlibs-integration
PS D:\TestCsharpMotion> git push origin task/sharedlibs-integration
Enumerating objects: 5, done.
Counting objects: 100% (5/5), done.
Delta compression using up to 8 threads
Compressing objects: 100% (3/3), done.
Writing objects: 100% (3/3), 309 bytes | 34.00 KiB/s, done.
Total 3 (delta 2), reused 0 (delta 0), pack-reused 0 (from 0)
remote:
remote: To create a merge request for task/sharedlibs-integration, visit:
remote:   http://172.18.220.93:180/Pisces_Zhang/testsensorvision/-/merge_requests/new?merge_request%5Bsource_branch%5D=task%2Fsharedlibs-integration
remote:
To ssh://172.18.220.93:122/Pisces_Zhang/testsensorvision.git
   56c9026..41217cc  task/sharedlibs-integration -> task/sharedlibs-integration
PS D:\TestCsharpMotion> git diff
diff --git a/SharedLibraries/mtd-share-lib-iocontrol/IOCardCollection.cs b/SharedLibraries/mtd-share-lib-iocontrol/IOCardCollection.cs
index 9b26397..694ba38 100644
--- a/SharedLibraries/mtd-share-lib-iocontrol/IOCardCollection.cs
+++ b/SharedLibraries/mtd-share-lib-iocontrol/IOCardCollection.cs
@@ -32,9 +32,7 @@ namespace IoControl {
         public bool AddNewCard(CardType cardType, int cardIndex) {
 #if(!VirtualIO)
             IOCard ioCard = null;
-            if (cardType == CardType.AMAX_4856)
-                ioCard = new IOCard_EtherCAT(cardType, cardIndex);
-            else
+            if (cardType != CardType.AMAX_4856)
                 ioCard = new RealIOCard(cardType, cardIndex);
 #else
             if (virtualForm == null) {
diff --git a/SharedLibraries/mtd-share-lib-motorcontrol/MotorControl.csproj b/SharedLibraries/mtd-share-lib-motorcontrol/MotorControl.csproj
index 4417446..7aa0be0 100644
--- a/SharedLibraries/mtd-share-lib-motorcontrol/MotorControl.csproj
+++ b/SharedLibraries/mtd-share-lib-motorcontrol/MotorControl.csproj
@@ -181,6 +181,10 @@
       <Project>{68d8d005-c200-4190-bc70-0f8e18972925}</Project>
       <Name>MtdStateMachine</Name>
     </ProjectReference>
+    <ProjectReference Include="..\MtdLibrary.MqttComm\MtdLibrary.MqttComm.csproj">
+      <Project>{d4858c99-7ba2-49d2-955d-c6ef7e0ba867}</Project>
+      <Name>MtdLibrary.MqttComm</Name>
+    </ProjectReference>
     <ProjectReference Include="..\MtdLibrary.Tool\MtdLibrary.Tool.csproj">
       <Project>{fe293083-4576-4bc3-81cb-849b2aaf2744}</Project>
       <Name>MtdLibrary.Tool</Name>
diff --git a/SharedLibraries/mtd-share-lib-mtdcv/MtdCV.csproj b/SharedLibraries/mtd-share-lib-mtdcv/MtdCV.csproj
index fcc213b..92176f2 100644
--- a/SharedLibraries/mtd-share-lib-mtdcv/MtdCV.csproj
+++ b/SharedLibraries/mtd-share-lib-mtdcv/MtdCV.csproj
@@ -617,15 +617,11 @@
     </Compile>
     <Compile Include="BasicFunctions\VarCalculation\VarCalculator.cs" />
     <Compile Include="BasicFunctions\VarCalculation\VarCalculatorFor2.cs" />
-    <Compile Include="CCD_Light\CcdBasicFunctionUI.cs">
-      <SubType>UserControl</SubType>
-    </Compile>
+    <Compile Include="CCD_Light\CcdBasicFunctionUI.cs" />
     <Compile Include="CCD_Light\CcdBasicFunctionUI.designer.cs">
       <DependentUpon>CcdBasicFunctionUI.cs</DependentUpon>
     </Compile>
-    <Compile Include="CCD_Light\CcdExpTimeUI.cs">
-      <SubType>UserControl</SubType>
-    </Compile>
+    <Compile Include="CCD_Light\CcdExpTimeUI.cs" />
     <Compile Include="CCD_Light\CcdExpTimeUI.designer.cs">
       <DependentUpon>CcdExpTimeUI.cs</DependentUpon>
     </Compile>
@@ -682,9 +678,7 @@
       <DependentUpon>InputConstructorDataForm_ArrayInput.cs</DependentUpon>
     </Compile>
     <Compile Include="ProcessSessionBuilder\ProcessSessionBuilder.cs" />
-    <Compile Include="ProcessSessionBuilder\ProcessSessionBuilderUI.cs">
-      <SubType>UserControl</SubType>
-    </Compile>
+    <Compile Include="ProcessSessionBuilder\ProcessSessionBuilderUI.cs" />
     <Compile Include="ProcessSessionBuilder\ProcessSessionBuilderUI.Designer.cs">
       <DependentUpon>ProcessSessionBuilderUI.cs</DependentUpon>
     </Compile>
@@ -987,6 +981,10 @@
     <None Include="Resources\icon-viewer-save.png" />
   </ItemGroup>
   <ItemGroup>
+    <ProjectReference Include="..\AdvMotProject\AdvMotProject.csproj">
+      <Project>{2ec0050f-afe9-4fa4-a7f1-c4a97739514f}</Project>
+      <Name>AdvMotProject</Name>
+    </ProjectReference>
     <ProjectReference Include="..\mtd-share-lib-iocontrol\IoControl.csproj">
       <Project>{AD71FACB-6CB5-48D2-BB3E-5A30D1BA2476}</Project>
       <Name>IoControl</Name>
@@ -1003,14 +1001,6 @@
       <Project>{F00E2224-15ED-43D0-B2F2-F213CEBFC1BB}</Project>
       <Name>MtdLibrary.Data</Name>
     </ProjectReference>
-    <ProjectReference Include="..\MtdLibrary.DisplayControl.Base\MtdLibrary.DisplayControl.Base.csproj">
-      <Project>{0838D717-B727-454A-927E-45A44BE65942}</Project>
-      <Name>MtdLibrary.DisplayControl.Base</Name>
-    </ProjectReference>
-    <ProjectReference Include="..\MtdLibrary.Tool\MtdLibrary.Tool.csproj">
-      <Project>{FE293083-4576-4BC3-81CB-849B2AAF2744}</Project>
-      <Name>MtdLibrary.Tool</Name>
-    </ProjectReference>
   </ItemGroup>
   <Import Project="$(MSBuildToolsPath)\Microsoft.CSharp.targets" />
   <PropertyGroup>
@@ -1023,4 +1013,4 @@
   <Target Name="AfterBuild">
   </Target>
   -->
-</Project>
+</Project>
\ No newline at end of file
PS D:\TestCsharpMotion> git status
On branch task/sharedlibs-integration
Changes not staged for commit:
  (use "git add <file>..." to update what will be committed)
  (use "git restore <file>..." to discard changes in working directory)
        modified:   SharedLibraries/mtd-share-lib-iocontrol/IOCardCollection.cs
        modified:   SharedLibraries/mtd-share-lib-motorcontrol/MotorControl.csproj
        modified:   SharedLibraries/mtd-share-lib-mtdcv/MtdCV.csproj

no changes added to commit (use "git add" and/or "git commit -a")
```