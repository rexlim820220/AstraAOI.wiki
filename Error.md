```
PS D:\astra_aoi> git diff AstraAOI/AstraAOI.csproj  CameraControl/BaslerAdapter.cs
diff --git a/AstraAOI/AstraAOI.csproj b/AstraAOI/AstraAOI.csproj
index f9a9da9..5e69040 100644
--- a/AstraAOI/AstraAOI.csproj
+++ b/AstraAOI/AstraAOI.csproj
@@ -2,15 +2,24 @@

   <PropertyGroup>
     <OutputType>Exe</OutputType>
-    <TargetFramework>net9.0</TargetFramework>
+    <TargetFramework>net8.0-windows</TargetFramework>
+       <PlatformTarget>x64</PlatformTarget>
+       <UseWindowsForms>true</UseWindowsForms>
     <ImplicitUsings>enable</ImplicitUsings>
     <Nullable>enable</Nullable>
+       <ImplicitUsings>enable</ImplicitUsings>
   </PropertyGroup>

   <ItemGroup>
     <Reference Include="Basler.Pylon">
-      <HintPath>/opt/pylon7/lib64/Basler.Pylon.dll</HintPath>
+      <HintPath>C:\Users\Pisces_Zhang\source\repos\AXM25\AXM_AssemMachine\AXM_AssemMachine\bin\Debug\Basler.Pylon.dll</HintPath>
     </Reference>
+       <Compile Include="..\CameraControl\BaslerAdapter.cs" />
+    <Compile Include="..\CameraControl\ICameraController.cs" />
+  </ItemGroup>
+
+  <ItemGroup>
+    <PackageReference Include="System.Drawing.Common" Version="9.0.8" />
   </ItemGroup>

 </Project>
diff --git a/CameraControl/BaslerAdapter.cs b/CameraControl/BaslerAdapter.cs
index 507abbb..2901893 100644
--- a/CameraControl/BaslerAdapter.cs
+++ b/CameraControl/BaslerAdapter.cs
@@ -1,9 +1,10 @@
 // BaslerAdapter.cs
 using Basler.Pylon;
+using System.Drawing;

 public class BaslerAdapter : ICameraController
 {
-    private Camera _camera;
+    private Camera? _camera;

     public void Open()
     {
```