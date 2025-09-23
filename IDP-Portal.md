以下是`AutoInitialCCD.cs`的內容，他有一樣的問題，請你幫我一樣用using System的標準函式庫重新建構它的內容:

```
using System;
using System.Collections.Generic;
using System.Linq;
using System.Text;
using System.Threading.Tasks;
using AMS.Profile;
using System.Windows.Forms;

namespace MtdCV
{
    public class AutoInitialCCD
    {
        public static Dictionary<string, CameraBase> cameras = null;

        public static Dictionary<string, NIViewer> niViewers = null;

        public static Dictionary<string, NIViewer> BuildNiViewers(string config_filepath, Control.ControlCollection Controls)
        {
            try
            {
                if (!System.IO.File.Exists(config_filepath)) { throw new ArgumentException("The Config File for building cameras is not existed!"); }
                Ini iniConfigFile = new Ini(config_filepath);
                string[] niviewer_names = (iniConfigFile.GetValue("Station", "NiViewer_Names", "")).Split(';');
                if (niviewer_names.Length == 0 || niviewer_names[0] == "") { return null; }

                string niviewer_setting_filepath = System.IO.Path.GetDirectoryName(config_filepath) + "\\Components\\NIViewer.ini";
                if (!System.IO.File.Exists(niviewer_setting_filepath)) { throw new ArgumentException("The Setting file for building cameras is not existed!"); }
                Ini iniSettingFile = new Ini(niviewer_setting_filepath);

                Dictionary<string, TabControl> tabControls = MtdLibrary.AutoInit.GetAllTypeControls<TabControl>(Controls);
                if (!tabControls.ContainsKey("tcCCDDisplaySelect")) { throw new ArgumentException("There is not TabControl named as<tcCCDDisplaySelect> for displaying images!"); }

                if (niViewers == null) { niViewers = new Dictionary<string, NIViewer>(); }
                else { niViewers.Clear(); }

                tabControls["tcCCDDisplaySelect"].Invoke((MethodInvoker)delegate {
                    tabControls["tcCCDDisplaySelect"].TabPages.Clear();
                    foreach (string _name in niviewer_names)
                    {
                        TabPage _tabpage = new TabPage(iniSettingFile.GetValue(_name, "TabPageText", ""));
                        string camera_name = iniSettingFile.GetValue(_name, "CCD_Name", "");
                        _tabpage.Name = "tabPage" + camera_name;
                        tabControls["tcCCDDisplaySelect"].TabPages.Add(_tabpage);
                        if (iniSettingFile.GetValue(_name, "OfficalMode", "T") == "T")
                        {
                            niViewers.Add(camera_name, new NIViewer(iniSettingFile.GetValue(_name, "TabPageText", ""), iniSettingFile.GetValue(_name, "CCD_Name", "")));
                        }
                        else { niViewers.Add(camera_name, new NIViewer(iniSettingFile.GetValue(_name, "TabPageText", ""))); }
                        niViewers[camera_name].PasteComponentsToContainer(_tabpage);
                    }
                });
            }
            catch (Exception ex)
            {
                Console.WriteLine("建立NIViewer時發生錯誤" + Environment.NewLine + ex.ToString(), "錯誤", MessageBoxButtons.OK, MessageBoxIcon.Error,
                    MessageBoxDefaultButton.Button1, MessageBoxOptions.ServiceNotification);
                return null;
            }
            return niViewers;
        }

        public static Dictionary<string, MtdCV.CameraBase> BuildCameras(string config_filepath, Control.ControlCollection Controls)
        {
            try
            {
                if (!System.IO.File.Exists(config_filepath)) { throw new ArgumentException("The Config File for building cameras is not existed!"); }
                Ini iniConfigFile = new Ini(config_filepath);
                string[] camera_names = (iniConfigFile.GetValue("Station", "CCD_Names", "")).Split(';');
                if (camera_names.Length == 0 || camera_names[0] == "") { return null; }

                string camera_setting_filepath = System.IO.Path.GetDirectoryName(config_filepath) + "\\Components\\Camera.ini";
                if (!System.IO.File.Exists(camera_setting_filepath)) { throw new ArgumentException("The Setting file for building cameras is not existed!"); }
                Ini iniSettingFile = new Ini(camera_setting_filepath);

                if (cameras != null) { cameras.Clear(); }
                else { cameras = new Dictionary<string, MtdCV.CameraBase>(); }
                foreach (string _name in camera_names)
                {
                    string camera_equipName = iniSettingFile.GetValue(_name, "CameraEquipmentName", "");
                    if (camera_equipName == "") { throw new ArgumentException("The camera Equipment-Name is not defiened in setting file for camera <" + _name + ">"); }
                    if (!niViewers.ContainsKey(_name)) { throw new ArgumentException("There is no respondiing NIViewer for camera named as <" + _name + ">"); }

                    //Parameters for Pylon transport
                    int _packageSize = iniSettingFile.GetValue(_name, "PackageSize", -1);
                    if (_packageSize < 0)
                    {
                        iniSettingFile.SetValue(_name, "PackageSize", 6000);
                        _packageSize = 6000;
                    }

                    switch (iniSettingFile.GetValue(_name, "CameraType", ""))
                    {
                        case "Pylon":
                        case "Pylon_V61":                            
                            MtdCV.PylonCamera_V61 _pylon_v61 = new MtdCV.PylonCamera_V61(niViewers[_name], camera_equipName, _packageSize);
                            _pylon_v61.ExposureTimeSet(35000);
                            cameras.Add(_name, _pylon_v61);
                            break;
                        case "Pylon_V62":
                            MtdCV.PylonCamera_V62 _pylon_v62 = new MtdCV.PylonCamera_V62(niViewers[_name], camera_equipName, _packageSize);
                            _pylon_v62.ExposureTimeSet(45000);
                            cameras.Add(_name, _pylon_v62);
                            break;
                        case "HikVision":
                            MtdCV.HikCamera _hikCamera = new MtdCV.HikCamera(niViewers[_name], camera_equipName);
                            _hikCamera.ExposureTimeSet(35000);
                            cameras.Add(_name, _hikCamera);
                            break;
                        case "Virtual":
                            MtdCV.VirtualCamera _virtualCamera = new MtdCV.VirtualCamera(niViewers[_name]);
                            cameras.Add(_name, _virtualCamera);
                            break;
                        default:
                            throw new ArgumentException("Camera Type is not difined!");
                    }
                }
            }
            catch (Exception ex)
            {
                Console.WriteLine("建立Camera時發生錯誤" + Environment.NewLine + ex.ToString(), "錯誤", MessageBoxButtons.OK, MessageBoxIcon.Error,
                    MessageBoxDefaultButton.Button1, MessageBoxOptions.ServiceNotification);
                return null;
            }
            return cameras;
        }
    }

    public class AutoInitialLightController
    {
        public static Dictionary<string, LightController> lightControllers = null;
        public static Dictionary<string, LightController> BuildLightControllers(string config_filepath, Dictionary<string, MtdLibrary.IDIO.IOutputControl> DO)
        {
            try
            {
                if (!System.IO.File.Exists(config_filepath)) { throw new ArgumentException("The Config File for building lightControllers is not existed!"); }
                Ini iniConfigFile = new Ini(config_filepath);
                string[] _names = (iniConfigFile.GetValue("Station", "LightController_Names", "")).Split(';');
                if (_names.Length == 0 || _names[0] == "") { return null; }//No LightController

                string lightController_setting_filepath = System.IO.Path.GetDirectoryName(config_filepath) + "\\Components\\LightControl.ini";
                if (!System.IO.File.Exists(lightController_setting_filepath)) { throw new ArgumentException("The Setting file for building lightControllers is not existed!"); }
                Ini iniSettingFile = new Ini(lightController_setting_filepath);

                if (lightControllers == null) { lightControllers = new Dictionary<string, MtdCV.LightController>(); }
                else { lightControllers.Clear(); }                

                foreach (string _name in _names)
                {
                    //TriggerByDO
                    List<MtdLibrary.IDIO.IOutputControl> _do = null;
                    if (iniSettingFile.GetValue("LightController", _name + "_TriggerByDo", "F") == "T")
                    {
                        _do = new List<MtdLibrary.IDIO.IOutputControl>();
                        foreach (string _trigger in iniSettingFile.GetValue("LightController", _name + "_TriggerDO_Names", "").Split(';'))
                        {
                            _do.Add(DO[_trigger]);
                        }
                    }

                    MtdCV.LightController _light = null;
                    switch((LightControllerType)Enum.Parse(typeof(LightControllerType), iniSettingFile.GetValue("LightController", _name + "_Type", LightControllerType.NARO.ToString())))
                    {
                        case LightControllerType.VIRTUAL:
                            _light = new MtdCV.VirtualLightController(_name, iniConfigFile.GetValue("Station", "LastReceipe", "NULL"), iniSettingFile, _do);
                            break;
                        case LightControllerType.OPT:
                            _light = new MtdCV.OPTLightController(_name, iniConfigFile.GetValue("Station", "LastReceipe", "NULL"), iniSettingFile, _do);
                            break;
                        case LightControllerType.NARO:
                            _light = new MtdCV.NAROLightController(_name, iniConfigFile.GetValue("Station", "LastReceipe", "NULL"), iniSettingFile, _do);
                            break;
                    }
                    lightControllers.Add(_name, _light);                    
                }
            }
            catch (Exception ex)
            {
                Console.WriteLine("建立光源物件時發生錯誤" + Environment.NewLine + ex.ToString(), "錯誤", MessageBoxButtons.OK, MessageBoxIcon.Error,
                    MessageBoxDefaultButton.Button1, MessageBoxOptions.ServiceNotification);
                return null;
            }
            return lightControllers;
        }
    }

    public class AutoInitialCCD_LightModule
    {
        public static Dictionary<string, MtdCV.CCD_Light_Module> ccdlightmodules = null;
        public static Dictionary<string, MtdCV.CCD_Light_Module> BuildCCDLightModules(string config_filepath, Control.ControlCollection Controls)
        {
            try
            {
                if (!System.IO.File.Exists(config_filepath)) { throw new ArgumentException("The Config File for building CcdLightControllerModules is not existed!"); }
                Ini iniConfigFile = new Ini(config_filepath);
                string[] _names = iniConfigFile.GetValue("Station", "CcdLightModule_Names", "").Split(';');
                if (_names.Length == 0 || _names[0] == "") { return null; }

                string ccdlightmodules_setting_filerpath = System.IO.Path.GetDirectoryName(config_filepath) + "\\Components\\CameraLightControlModule.ini";
                string light_setting_filerpath = System.IO.Path.GetDirectoryName(config_filepath) + "\\Components\\LightControl.ini";

                if (!System.IO.File.Exists(ccdlightmodules_setting_filerpath)) { throw new ArgumentException("There is no setting file for camera-light-module at path:" + ccdlightmodules_setting_filerpath); }
                Ini iniSettingFile = new Ini(ccdlightmodules_setting_filerpath);

                if (!System.IO.File.Exists(light_setting_filerpath)) { throw new ArgumentException("There is no setting file for light-control at path:" + ccdlightmodules_setting_filerpath); }
                Ini lightIniSettingFile = new Ini(light_setting_filerpath);

                if (ccdlightmodules == null) { ccdlightmodules = new Dictionary<string, MtdCV.CCD_Light_Module>(); }
                else { ccdlightmodules.Clear(); }

                Dictionary<string, TabControl> _tabControls = MtdLibrary.AutoInit.GetAllTypeControls<TabControl>(Controls);
                Dictionary<string, TabPage> _tabPages = MtdLibrary.AutoInit.GetAllTypeControls<TabPage>(Controls);
                Dictionary<string, Button> _buttons = MtdLibrary.AutoInit.GetAllTypeControls<Button>(Controls);
                Dictionary<string, MtdCV.CcdBasicFunctionUI> ccdFunctUIs = MtdLibrary.AutoInit.GetAllTypeControls<MtdCV.CcdBasicFunctionUI>(Controls);
                Dictionary<string, MtdCV.CcdExpTimeUI> ccdExpTimeUIs = MtdLibrary.AutoInit.GetAllTypeControls<MtdCV.CcdExpTimeUI>(Controls);
                Dictionary<string, MtdCV.LightIntensityUI> lightIntensityUIs = MtdLibrary.AutoInit.GetAllTypeControls<MtdCV.LightIntensityUI>(Controls);

                foreach (string _name in _names)
                {
                    //Get Camera
                    CameraBase _camera = null;                    
                    string _cameraName = iniSettingFile.GetValue(_name, "Camera", "");
                    if(AutoInitialCCD.cameras == null)
                    {
                        throw new ArgumentException("Exception for building CCD_Light_Module. Threre is no camera-object(AutoInitialCCD.cameras==null)");
                    }
                    else if(!AutoInitialCCD.cameras.ContainsKey(_cameraName))
                    {
                        throw new ArgumentException("Exception for building CCD_Light_Module[" + _name + "]. Can not find the camera-object named as [" + _cameraName + "]" + Environment.NewLine +
                                                    "The followings are existed cameras:" + Environment.NewLine + 
                                                    String.Join(Environment.NewLine, AutoInitialCCD.cameras.Keys));
                    }
                    _camera = AutoInitialCCD.cameras[_cameraName];

                    //Get LightController
                    List<MtdCV.LightController> lightCtrls = GetModuleUsedLighrControllers(_name, iniSettingFile);
                    
                    //Get UsageName
                    if (iniSettingFile.GetValue(_name, "UsageName", "") == "") { throw new ArgumentException("The Usagename of CCD_Light_Module named as <" + _name + "> is not defined in setting file!"); }
                    if (iniSettingFile.GetValue(_name, "ImagePath", "") == "") { throw new ArgumentException("The ImagePath of CCD_Light_Module named as <" + _name + "> is not defined in setting file!"); }
                    CCD_Light_Module _module = new CCD_Light_Module(_camera,
                                                                    iniSettingFile.GetValue(_name, "UsageName", ""),
                                                                    lightCtrls,
                                                                    iniSettingFile.GetValue(_name, "ImagePath", ""),
                                                                    iniSettingFile.GetValue(_name, "WithSnapButton", "F") == "T"); //AutoInitialCCD.niViewers[_cameraName],
                    //Link Snap
                    Button btn_snap = null;
                    if (iniSettingFile.GetValue(_name, "WithSnapButton", "F") == "T")
                    {
                        if (!_buttons.ContainsKey("btn" + _name + "Snap") && !(ccdFunctUIs.ContainsKey("ccdBasicFunctionUI_" + _name))) { throw new ArgumentException("There is no Button names as <btn" + _name + "Snap> in main Forms for manual capturing image!"); }
                    }
                    if (_buttons.ContainsKey("btn" + _name + "Snap")) { btn_snap = _buttons["btn" + _name + "Snap"]; }
                    _module.LinkDisplayUI(_tabControls["tcCCDDisplaySelect"], _tabPages["tabPage" + _cameraName], btn_snap);
                    //Link Basic Function UI(Save/Load Image; Relink; Grab)
                    if (ccdFunctUIs.ContainsKey("ccdBasicFunctionUI_" + _name))
                    {
                        ccdFunctUIs["ccdBasicFunctionUI_" + _name].LinkCCD(AutoInitialCCD.niViewers[_cameraName], _module);
                    }
                    //Link Exptime adjust UI
                    if (!ccdExpTimeUIs.ContainsKey("ccdExpTimeUI_" + _name)) { throw new ArgumentException("There is no CcdExpTimeUI names as < ccdExpTimeUI_" + _name + "> in main Forms for adjusting Exposure Time of CCD!"); }
                    ccdExpTimeUIs["ccdExpTimeUI_" + _name].LinkExpTime(_module.LightCtrls, iniSettingFile.GetValue(_name, "UsageName", ""));
                    
                    //Link LightController                  
                    LinkLightIntensityUI(lightCtrls, lightIniSettingFile, _name, _module.UsageName, lightIntensityUIs);                           
                    
                    _module.LightCtrls.ReadLightSettings();
                    //Finally, add to dictionary
                    ccdlightmodules.Add(_name, _module);
                }
            }
            catch (Exception ex)
            {
                Console.WriteLine("建立相機光源模組時發生錯誤" + Environment.NewLine + ex.ToString(), "錯誤", MessageBoxButtons.OK, MessageBoxIcon.Error,
                    MessageBoxDefaultButton.Button1, MessageBoxOptions.ServiceNotification);
                return null;
            }
            return ccdlightmodules;
        }

        private static List<LightController> GetModuleUsedLighrControllers(string module_name, Ini iniSettingFile)
        {
            List<MtdCV.LightController> lightCtrls = new List<LightController>();
            foreach (string _lightControllerName in iniSettingFile.GetValue(module_name, "LightController", "").Split(','))
            {
                if (AutoInitialLightController.lightControllers == null)
                {
                    throw new ArgumentException("Exception for building CCD_Light_Module. Threre is no LighrController-object(AutoInitialLightController.lightControllers==null)");
                }
                else if (!AutoInitialLightController.lightControllers.ContainsKey(_lightControllerName))
                {
                    throw new ArgumentException("Exception for building CCD_Light_Module[" + module_name + "].  Can not find the LightController-object named as [" + _lightControllerName + "]" + Environment.NewLine +
                                                "The followings are existed LightControllers:" + Environment.NewLine +
                                                String.Join(Environment.NewLine, AutoInitialLightController.lightControllers.Keys));
                }
                lightCtrls.Add(AutoInitialLightController.lightControllers[_lightControllerName]);
            }
            return lightCtrls;
        }

        private static void LinkLightIntensityUI(List<LightController> lightCtrls, Ini lightIniSettingFile,string receipeName, string UsageName, Dictionary<string, MtdCV.LightIntensityUI> lightIntensityUIs)
        {
            try
            {
                string _lightCtrl_ChannelsSTR = lightIniSettingFile.GetValue("LightController", "LightChannels_" + UsageName, "");
                foreach (LightController ctrl in lightCtrls)
                {
                    if (ctrl.Name == LightController.VIRTUALNAME)
                        continue;
                    if (!_lightCtrl_ChannelsSTR.Contains(ctrl.Name + ":"))
                        throw new Exception("The Channels for the LightController [" + ctrl.Name + "] in usage of [" + UsageName + "] have not been written in config file[LightControl.ini]!");
                    //Get Channels
                    foreach (string ctrl2Channels in _lightCtrl_ChannelsSTR.Split('|'))
                    {
                        if (!ctrl2Channels.Contains(ctrl.Name))
                            continue;
                        string[] _lightCtrl_Channels = ctrl2Channels.Split(':')[1].Split(',');
                        for (int _idx = 0; _idx < _lightCtrl_Channels.Length; _idx++)
                        {
                            string intensityCtrlName = "lightIntensityUI_" + UsageName + "_" + ctrl.Name + "_" + _idx.ToString();
                            if (!lightIntensityUIs.ContainsKey(intensityCtrlName))
                            {
                                if (ctrl.Name != LightController.VIRTUALNAME)
                                    throw new ArgumentException("There is no LightIntensityUIs names as < " + intensityCtrlName + " > in main Forms for adjusting light intesity!");
                            }
                            else
                            {
                                lightIntensityUIs[intensityCtrlName].LinkLightIntensityUI(ctrl, UsageName, _idx);
                            }
                        }
                    }
                }
            }
            catch(Exception ex) {
                throw ex; }
        }
                
    }

}

```