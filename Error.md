```
feat(entrypoint): restructure project startup and error handling modules

- Added Startup.cs to decouple GUI and camera initialization
- Introduced ErrorHandler.cs for centralized exception display
- Updated Program.cs with clean entrypoint and [STAThread] attribute
- Created UI/ folder for future WinForms integration
- Locked SDK version via global.json
- Updated .csproj with correct StartupObject and DLL references

```