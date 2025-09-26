那我再問聰明的你一個問題:`TestCsharpMotion.csproj`和`TestCsharpMotion.csproj.user`的差異在哪裡?為什麼會有`TestCsharpMotion.csproj.user`?我可以在不影響專案執行架構的前提下刪掉`TestCsharpMotion.csproj.user`嗎?

另外，這是我目前未staged的commit:
```
PS D:\TestCsharpMotion> git status
On branch main
Your branch is up to date with 'origin/main'.

Changes not staged for commit:
  (use "git add <file>..." to update what will be committed)
  (use "git restore <file>..." to discard changes in working directory)
        modified:   SharedLibraries/mtd-share-lib-mtdcv/MtdCV.csproj
        modified:   TestCsharpMotion.csproj
        modified:   TestCsharpMotion/Program.cs

Untracked files:
  (use "git add <file>..." to include in what will be committed)
        TestCsharpMotion/Assem_Form.cs
        TestCsharpMotion/Assem_Form.designer.cs

no changes added to commit (use "git add" and/or "git commit -a")
PS D:\TestCsharpMotion> git diff
diff --git a/SharedLibraries/mtd-share-lib-mtdcv/MtdCV.csproj b/SharedLibraries/mtd-share-lib-mtdcv/MtdCV.csproj
index b0b0770..d354c73 100644
--- a/SharedLibraries/mtd-share-lib-mtdcv/MtdCV.csproj
+++ b/SharedLibraries/mtd-share-lib-mtdcv/MtdCV.csproj
@@ -1,7 +1,7 @@
 ﻿<Project SDK="Microsoft.NET.SDK">
   <PropertyGroup>
     <OutputType>Library</OutputType>
-    <TargetFramework>net5.0</TargetFramework>
+    <TargetFramework>net5.0-windows</TargetFramework>
        <RootNamespace>MtdCV</RootNamespace>
     <AssemblyName>MtdCV</AssemblyName>
   </PropertyGroup>
diff --git a/TestCsharpMotion.csproj b/TestCsharpMotion.csproj
index 1435982..ed13430 100644
--- a/TestCsharpMotion.csproj
+++ b/TestCsharpMotion.csproj
@@ -1,8 +1,9 @@
 <Project Sdk="Microsoft.NET.Sdk">

   <PropertyGroup>
-    <OutputType>Exe</OutputType>
-    <TargetFramework>net5.0</TargetFramework>
+    <OutputType>WinExe</OutputType>
+    <TargetFramework>net5.0-windows</TargetFramework>
+       <UseWindowsForms>true</UseWindowsForms>
     <Platforms>AnyCPU;x64</Platforms>
   </PropertyGroup>

diff --git a/TestCsharpMotion/Program.cs b/TestCsharpMotion/Program.cs
index 14c79db..8eba3ee 100644
--- a/TestCsharpMotion/Program.cs
+++ b/TestCsharpMotion/Program.cs
@@ -1,18 +1,24 @@
 ﻿using System;
+using System.Windows.Forms;

 namespace TestSensorVision
 {
-    class Program
+    static class Program
     {
+        [STAThread]
         static void Main(string[] args)
         {
-            Console.WriteLine("=== TestSensorVision Simulation Started ===");
+            Application.EnableVisualStyles();
+            Application.SetCompatibleTextRenderingDefault(false);
+            /*
+             * Console.WriteLine("=== TestSensorVision Simulation Started ===");

             var workflow = new StateMachine();
             workflow.Run();

             Console.WriteLine("=== Simulation Ended ===");
             Console.ReadLine();
+            */
         }
     }
 }
\ No newline at end of file
```
我有辦法先推上去repo嗎?這是一個階段性地完成了嗎?如果是，我的commit message要寫甚麼?