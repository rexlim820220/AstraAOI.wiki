fix(camera): resolve PixelFormat reference error and nullable warnings

- Added missing `using System.Drawing.Imaging` to BaslerAdapter.cs to fix CS0103 (PixelFormat not found)
- Marked `_camera` as nullable and added null-forgiving operator to suppress CS8602 warnings
- Verified System.Drawing.Common v9.0.8 is referenced in AstraAOI.csproj
- Confirmed TargetFramework is set to `net8.0-windows` to enable GDI+ support
