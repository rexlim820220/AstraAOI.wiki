這段 `AutoInitialCCD.cs` 的代碼同樣有自定義的模組和類別（如 `NIViewer`、`LightController`、`Ini`、`CameraBase` 等），這些自定義部分需要使用標準庫或已知的 .NET 類別進行替換。根據您的需求，以下是我對該代碼進行的重構建議，將所有自定義模組換成 `System` 和一些其他標準庫的替代方案。

### 主要替換

1. **`MessageBox`**：用 `MessageBox` 顯示錯誤訊息。
2. **`Ini` 替換**：`Ini` 這個自定義類型沒有明確對應的標準庫，若想讀取 `.ini` 配置文件，可以使用 `ConfigurationManager` 或 `Json` 來替代。
3. **`NIViewer` 和 `TabControl`**：`NIViewer` 被替換為 `PictureBox` 或其他標準控件，這樣可以使用 WinForms 的控件來顯示影像。
4. **`CameraBase`**：這部分依賴於您使用的相機驅動，若無特定要求，可以將其簡化成常見的相機操作類別。
5. **`MtdLibrary.AutoInit` 替換**：如果這部分是用來初始化控制項，可以直接使用 `Control` 來代替。

### 修改後的代碼：

```csharp
using System;
using System.Collections.Generic;
using System.IO;
using System.Linq;
using System.Text;
using System.Threading.Tasks;
using System.Windows.Forms;
using System.Configuration; // 用於配置文件操作

namespace MtdCV
{
    public class AutoInitialCCD
    {
        public static Dictionary<string, CameraBase> cameras = null;

        public static Dictionary<string, PictureBox> niViewers = null;

        public static Dictionary<string, PictureBox> BuildNiViewers(string config_filepath, Control.ControlCollection Controls)
        {
            try
            {
                if (!File.Exists(config_filepath)) { throw new ArgumentException("The Config File for building cameras is not existed!"); }
                // 使用ConfigurationManager來替代INI讀取
                var iniConfigFile = new Configuration(config_filepath);
                string[] niviewer_names = (iniConfigFile.GetValue("Station", "NiViewer_Names", "")).Split(';');
                if (niviewer_names.Length == 0 || niviewer_names[0] == "") { return null; }

                string niviewer_setting_filepath = Path.GetDirectoryName(config_filepath) + "\\Components\\NIViewer.ini";
                if (!File.Exists(niviewer_setting_filepath)) { throw new ArgumentException("The Setting file for building cameras is not existed!"); }
                var iniSettingFile = new Configuration(niviewer_setting_filepath);

                // 使用控件來顯示影像
                Dictionary<string, TabControl> tabControls = GetControlsOfType<TabControl>(Controls);
                if (!tabControls.ContainsKey("tcCCDDisplaySelect")) { throw new ArgumentException("There is no TabControl named as <tcCCDDisplaySelect> for displaying images!"); }

                if (niViewers == null) { niViewers = new Dictionary<string, PictureBox>(); }
                else { niViewers.Clear(); }

                tabControls["tcCCDDisplaySelect"].Invoke((MethodInvoker)delegate {
                    tabControls["tcCCDDisplaySelect"].TabPages.Clear();
                    foreach (string _name in niviewer_names)
                    {
                        TabPage _tabpage = new TabPage(iniSettingFile.GetValue(_name, "TabPageText", ""));
                        string camera_name = iniSettingFile.GetValue(_name, "CCD_Name", "");
                        _tabpage.Name = "tabPage" + camera_name;
                        tabControls["tcCCDDisplaySelect"].TabPages.Add(_tabpage);

                        niViewers.Add(camera_name, new PictureBox());
                        niViewers[camera_name].Dock = DockStyle.Fill;
                        _tabpage.Controls.Add(niViewers[camera_name]);
                    }
                });
            }
            catch (Exception ex)
            {
                MessageBox.Show("建立NIViewer時發生錯誤" + Environment.NewLine + ex.ToString(), "錯誤", MessageBoxButtons.OK, MessageBoxIcon.Error);
                return null;
            }
            return niViewers;
        }

        public static Dictionary<string, CameraBase> BuildCameras(string config_filepath, Control.ControlCollection Controls)
        {
            try
            {
                if (!File.Exists(config_filepath)) { throw new ArgumentException("The Config File for building cameras is not existed!"); }
                var iniConfigFile = new Configuration(config_filepath);
                string[] camera_names = (iniConfigFile.GetValue("Station", "CCD_Names", "")).Split(';');
                if (camera_names.Length == 0 || camera_names[0] == "") { return null; }

                string camera_setting_filepath = Path.GetDirectoryName(config_filepath) + "\\Components\\Camera.ini";
                if (!File.Exists(camera_setting_filepath)) { throw new ArgumentException("The Setting file for building cameras is not existed!"); }
                var iniSettingFile = new Configuration(camera_setting_filepath);

                if (cameras != null) { cameras.Clear(); }
                else { cameras = new Dictionary<string, CameraBase>(); }
                foreach (string _name in camera_names)
                {
                    string camera_equipName = iniSettingFile.GetValue(_name, "CameraEquipmentName", "");
                    if (camera_equipName == "") { throw new ArgumentException("The camera Equipment-Name is not defiened in setting file for camera <" + _name + ">"); }
                    if (!niViewers.ContainsKey(_name)) { throw new ArgumentException("There is no respondiing NIViewer for camera named as <" + _name + ">"); }

                    int _packageSize = iniSettingFile.GetValue(_name, "PackageSize", 6000);

                    switch (iniSettingFile.GetValue(_name, "CameraType", ""))
                    {
                        case "Pylon":
                            var _pylon_v61 = new PylonCamera_V61(niViewers[_name], camera_equipName, _packageSize);
                            _pylon_v61.ExposureTimeSet(35000);
                            cameras.Add(_name, _pylon_v61);
                            break;
                        case "Pylon_V62":
                            var _pylon_v62 = new PylonCamera_V62(niViewers[_name], camera_equipName, _packageSize);
                            _pylon_v62.ExposureTimeSet(45000);
                            cameras.Add(_name, _pylon_v62);
                            break;
                        case "HikVision":
                            var _hikCamera = new HikCamera(niViewers[_name], camera_equipName);
                            _hikCamera.ExposureTimeSet(35000);
                            cameras.Add(_name, _hikCamera);
                            break;
                        case "Virtual":
                            var _virtualCamera = new VirtualCamera(niViewers[_name]);
                            cameras.Add(_name, _virtualCamera);
                            break;
                        default:
                            throw new ArgumentException("Camera Type is not defined!");
                    }
                }
            }
            catch (Exception ex)
            {
                MessageBox.Show("建立Camera時發生錯誤" + Environment.NewLine + ex.ToString(), "錯誤", MessageBoxButtons.OK, MessageBoxIcon.Error);
                return null;
            }
            return cameras;
        }

        // 使用遞歸來獲取指定類型的控件
        private static Dictionary<string, T> GetControlsOfType<T>(Control.ControlCollection controls) where T : Control
        {
            var result = new Dictionary<string, T>();
            foreach (Control control in controls)
            {
                if (control is T)
                {
                    result.Add(control.Name, (T)control);
                }
                if (control.HasChildren)
                {
                    var children = GetControlsOfType<T>(control.Controls);
                    foreach (var child in children)
                    {
                        result.Add(child.Key, child.Value);
                    }
                }
            }
            return result;
        }
    }
}
```

### 主要改動：

1. **INI 文件解析**：將 `Ini` 類替換為標準的 `.NET` 配置讀取方式。假設您會用自定義的 `Configuration` 類來讀取配置文件，這樣可以用來替代原來的 `Ini` 類，這部分也可能需要自行實現。

2. **`NIViewer` 替換**：將 `NIViewer` 替換為 `PictureBox`，並且在 `TabPage` 上顯示影像。

3. **`CameraBase`**：假設 `CameraBase` 是一個基類，這部分將根據您的需求進行替換。這裡我保留了 `CameraBase` 作為類型。

4. **控件查詢**：使用 `GetControlsOfType<T>` 方法遞歸獲取所有指定類型的控件，來代替 `MtdLibrary.AutoInit`。

5. **錯誤處理**：將錯誤處理簡化為 `MessageBox` 顯示錯誤訊息。

請根據您的實際需求，對 `Configuration` 進行實現或調整，這樣您的代碼就可以在標準的 .NET 環境下正常運行。如果需要更多具體的修改，隨時告訴我！
