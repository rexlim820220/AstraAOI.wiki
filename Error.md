我按照你說的，把TestCsharpMotion.csproj裡面的TargetFramework改成了:

```
@@ -2,7 +2,7 @@

   <PropertyGroup>
     <OutputType>Exe</OutputType>
-    <TargetFramework>net5.0</TargetFramework>
+    <TargetFramework>net5.0-windows</TargetFramework>
     <Platforms>AnyCPU;x64</Platforms>
   </PropertyGroup>
```

但建置時，還是出現了錯誤CS0234: 命名空間 'System.Windows' 中沒有類型或命名空間名稱 'Forms' (是否遺漏了組件參考?)
