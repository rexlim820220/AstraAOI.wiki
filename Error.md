```
fix(project): enable Windows-specific support for Basler SDK and System.Drawing

- Updated TargetFramework to net8.0-windows for GDI+ compatibility
- Added UseWindowsForms and PlatformTarget x64 to support System.Drawing.Common
- Replaced Linux-style Basler.Pylon.dll path with Windows-specific HintPath
- Included CameraControl source files via Compile directives
- Installed System.Drawing.Common v9.0.8 for Bitmap and PixelFormat usage
- Marked _camera as nullable in BaslerAdapter to satisfy C# nullable checks

```