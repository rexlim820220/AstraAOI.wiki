你是怎麼查到`MachineComponent`這個類別名稱的呢?事實上，他僅被定義在`SharedLibraries\mtd-share-lib-mtdframework\MtdEquipmentBase.cs`中，但是無法引用，原因是:
```
        /// <summary>
        /// 初始化IO，請呼叫SetMachineComponent，並執行initDio，
        /// 請確保equimentBase 中的 basicComponents 為 MachineComponent的父類別 ( basicComponents = MachineComponent)，
        /// 程式建構時用
        /// </summary>
```

我直接給你看`MtdEquipmentBase.cs`的內容吧，或多或少對你有幫助:

```
using System;
using System.Collections.Generic;
using System.Linq;
using System.Text;
using System.Threading.Tasks;
using MtdComponent;
using MtdLibrary;
using System.Windows.Forms;
using System.Reflection;

namespace MtdFramework
{
    public interface MtdEquipmentBaseInterface
    {
        object Invoke(Delegate method);
        object Invoke(Delegate method, params object[] args);
        object BeginInvoke(Delegate method);
        object BeginInvoke(Delegate method, params object[] args);

        bool StartMachine();
        bool ResumeMachine();
        bool StopMachine(MtdEquipmentBase.StopType stopType);
        bool PauseMachine(MtdEquipmentBase.PauseType pauseType);
        bool ResetMachine();

    }
    public abstract class MtdEquipmentBase: MtdEquipmentBaseInterface
    {
        protected MtdFormBase mtdFormBase = null;
        protected PassWordCheck passWordCheckForm = null;
        //Event
        public event EventHandler<EventArgs> stopEventHandler;
        public event EventHandler<EventArgs> resumeEventHandler;
        public event EventHandler<EventArgs> pauseEventHandler;
        //IO Components
        public BasicComponent basicComponents = null;

        //System Check
        public SystemCheck systemCheck = null;
        public ErrTable errTable = null;
        public AlarmState alarm = null;

        //Delete Log Timer
        private static TimeSpan deleteLogTimeSpan = new TimeSpan(1, 0, 0, 0);
        private System.Timers.Timer deleteLogTimer = new System.Timers.Timer(deleteLogTimeSpan.TotalMilliseconds);

        //CT Counter
        protected ConfigBase configBase = null;
        public CTcounter mCTcounter = null;
        public ProductNumberCounter productCounter = null;
        public MessageLog msgLog = null;

        //System Status
        private bool bInitialDone = false;

        /// <summary>
        /// 更新畫面上的Model選項，程式建構時用
        /// </summary>
        protected abstract void initGui();
        /// <summary>
        /// 回傳程式版本號，程式建構時用
        /// </summary>
        protected abstract Version ReturnSoftwareVersion();
        /// <summary>
        /// 運行database程式，程式建構時用
        /// </summary>
        protected abstract bool RunDatabaseProgram();
        /// <summary>
        /// 將Config儲存於軟體中，請確定在之前有呼叫SetMachineConfig，程式建構時用
        /// </summary>
        protected abstract bool ReadConfigFile();
        /// <summary>
        /// 設定不良品種類，顯示於主畫面中，程式建構時用
        /// </summary>
        protected abstract string[] SetFailType();
        /// <summary>
        /// 初始化IO，請呼叫SetMachineComponent，並執行initDio，
        /// 請確保equimentBase 中的 basicComponents 為 MachineComponent的父類別 ( basicComponents = MachineComponent)，
        /// 程式建構時用
        /// </summary>
        protected abstract bool InitialDIOComponents();
        /// <summary>
        /// 初始化其他設備，Ex. 手臂、相機等，程式建構時用
        /// </summary>
        protected abstract bool InitialOtherDevices();
        /// <summary>
        /// 初始化各個StateMachine，包含各流程需要用的參數，程式建構時用
        /// </summary>
        protected abstract bool InitThreads();
        private void DeleteLogTimer_Elapsed(object sender, System.Timers.ElapsedEventArgs e)
        {
            msgLog.DeleteOldLogFiles();
        }

        public bool InitialEquipment(MtdFormBase mtdFormBase)
        {
            this.mtdFormBase = mtdFormBase;
            try
            {
                mCTcounter = new CTcounter(mtdFormBase.tbCycleTime);                
                Version version = ReturnSoftwareVersion();
                string stationInfo;
                ErrInfo errorInfo = new ErrInfo();
                if (ReadConfigFile())
                {
                    RunDatabaseProgram();
                    try
                    {
                        //Pass Word Form initial
                        passWordCheckForm = PassWordCheck.SetPassWordCheck(configBase.PassWord);
                        //Log File Path
                        msgLog = MessageLog.SetMessageLog(mtdFormBase.tbMsg, mtdFormBase.tbErrBox,
                                                          configBase.LogPath, configBase.TestLogPath,
                                                          configBase.TestResultPath, configBase.BigDataPath,
                                                          configBase.DeviceId, mtdFormBase.lbMsg);
                        //Error Table
                        errTable = ErrTable.SetErrTable(configBase.ErrTable);
                        stationInfo = string.Format("{0}-{1} [ v{2} ]", configBase.Line, configBase.StationName, version);
                        //Program Version Information
                        mtdFormBase.lbVersionNum.Text = string.Format("Version {0}", version);
                        msgLog.Log(ErrorInfo.Create(ErrorInfo.Initial.SoftwareVerion, stationInfo));
                        //Initial Product Counter
                        productCounter = new ProductNumberCounter(SetFailType(), configBase.NumberLogPath, mtdFormBase.lbInputQty, mtdFormBase.lbPassQty, mtdFormBase.lbFailQty, mtdFormBase.dataGridView1, mtdFormBase.btnCleanCountNumber);
                        //productCounter.AutoResetDayNight(8, 20);
                        productCounter.ReadNumberLog();
                        productCounter.UpdateUI();
                        //Initial deleteLogTimer
                        msgLog.DeleteOldLogFiles();
                        deleteLogTimer.AutoReset = false;
                        deleteLogTimer.Elapsed += DeleteLogTimer_Elapsed;
                        deleteLogTimer.Start();
                    }
                    catch (Exception ex)
                    {
                        MessageBox.Show("讀取config檔異常\n\r" + ex, "錯誤", MessageBoxButtons.OK, MessageBoxIcon.Error,
                                MessageBoxDefaultButton.Button1, MessageBoxOptions.ServiceNotification);
                        return false;
                    }
                }
                else
                {
                    try
                    {
                        msgLog = MessageLog.SetMessageLog(mtdFormBase.tbMsg, mtdFormBase.tbErrBox,
                                                          configBase.LogPath, configBase.TestLogPath,
                                                          configBase.TestResultPath, configBase.BigDataPath,
                                                          configBase.DeviceId,mtdFormBase.lbMsg);
                        msgLog.Log(errorInfo = ErrorInfo.Create(ErrorInfo.Initial.OpenConfigFile));
                        MessageBox.Show(errorInfo.Display, Categories.INITIAL.ToString(), MessageBoxButtons.OK, MessageBoxIcon.Error,
                                    MessageBoxDefaultButton.Button1, MessageBoxOptions.DefaultDesktopOnly);
                    }
                    catch (Exception ex)
                    {
                        MessageBox.Show("讀取config檔異常\n\r" + ex, "錯誤", MessageBoxButtons.OK, MessageBoxIcon.Error,
                            MessageBoxDefaultButton.Button1, MessageBoxOptions.ServiceNotification);
                    }
                    return false;
                }
                if (!InitialDIOComponents())
                {
                    MessageBox.Show("IO初始化異常", "錯誤", MessageBoxButtons.OK, MessageBoxIcon.Error,
                                MessageBoxDefaultButton.Button1, MessageBoxOptions.ServiceNotification);
                    return false;
                }

                alarm = new AlarmState(basicComponents.colorLight, mtdFormBase.lbErrorMsg, mtdFormBase.lbState);
                systemCheck = SystemCheck.SetSystemCheck(basicComponents, alarm, configBase);
                systemCheck.stopEventHandler += SystemCheck_stopEventHandler;
                systemCheck.pauseEventHandler += SystemCheck_pauseEventHandler;
                systemCheck.resumeEventHandler += SystemCheck_resumeEventHandler;

                if (!InitialOtherDevices())
                {
                    MessageBox.Show("其他裝置初始化異常", "錯誤", MessageBoxButtons.OK, MessageBoxIcon.Error,
                                MessageBoxDefaultButton.Button1, MessageBoxOptions.ServiceNotification);
                    return false;
                }

                if (!InitThreads())
                {
                    MessageBox.Show("流程初始化異常", "錯誤", MessageBoxButtons.OK, MessageBoxIcon.Error,
                                         MessageBoxDefaultButton.Button1, MessageBoxOptions.DefaultDesktopOnly);
                    return false;
                }

                if (!InitModel())
                {
                    MessageBox.Show("模組初始化異常", "錯誤", MessageBoxButtons.OK, MessageBoxIcon.Error,
                                         MessageBoxDefaultButton.Button1, MessageBoxOptions.DefaultDesktopOnly);
                    return false;
                }

                initGui();
                alarm.Alarm(ErrorInfo.Create(ErrorInfo.Initial.SoftwareVerion), 0);
                bInitialDone = true;
                systemCheck.StartCheck();

                return true;
            }
            catch (Exception ex)
            {
                MessageBox.Show("Initial System Exception Error\n\r" + ex.ToString(), "錯誤", MessageBoxButtons.OK, MessageBoxIcon.Error,
                    MessageBoxDefaultButton.Button1, MessageBoxOptions.ServiceNotification);
                return false;
            }
        }
        /// <summary>
        /// 所有設備回初始狀態，切換機種用
        /// </summary> 
        /// <returns></returns>
        protected abstract bool AllDeviceGoHome();
        /// <summary>
        /// 初始化Model，程式建構時用
        /// </summary>
        protected abstract bool InitModel();
        /// <summary>
        /// 切換機種時會執行，切換機種用
        /// </summary>
        /// <returns></returns>
        protected abstract bool ReceipeChange();

        public void ModelChangeWithGoHome()
        {
            if (!bInitialDone) { return; }//not trigger when initial

            if (MessageBox.Show("是否確定切換機種?\n\r機種切換時Robot將先回HOME點,請注意", "提示", MessageBoxButtons.OKCancel, MessageBoxIcon.Question,
                MessageBoxDefaultButton.Button1, MessageBoxOptions.ServiceNotification) == DialogResult.Cancel)
            {
                return;
            }
            if (!AllDeviceGoHome())
            {
                MessageBox.Show("切換模組前復歸失敗", "錯誤", MessageBoxButtons.OK);
                return;
            }
            if (ReceipeChange())
            {
                configBase.LastReceipe = mtdFormBase.cbModel.SelectedItem.ToString();
                if (!AllDeviceGoHome())
                {
                    MessageBox.Show("切換模組後復歸失敗", "錯誤", MessageBoxButtons.OK);
                    return;
                }
            }
            else
            {
                MessageBox.Show("切換模組失敗", "錯誤", MessageBoxButtons.OK);
                for (int i = 0; i < mtdFormBase.cbModel.Items.Count; i++)
                {
                    if (configBase.LastReceipe == mtdFormBase.cbModel.Items[i].ToString())
                    {
                        mtdFormBase.cbModel.SelectedIndex = i;
                    }
                }
                ReceipeChange();
                return;
            }
        }

        private void SystemCheck_resumeEventHandler(object sender, EventArgs e)
        {
            ResumeMachine();
        }

        private void SystemCheck_pauseEventHandler(object sender, EventArgs e)
        {
            PauseMachine(PauseType.safety);
        }

        private void SystemCheck_stopEventHandler(object sender, EventArgs e)
        {
            StopMachine(StopType.safety);
        }

        /// <summary>
        /// 開始流程，UI上的按鈕觸發
        /// </summary>
        /// <returns></returns>
        public abstract bool StartThread();  
        public bool StartMachine()
        {
            systemCheck.Start();
            alarm.Alarm(ErrorInfo.Create(ErrorInfo.Manual.StartOk), 0);
            alarm.Alarm(ErrorInfo.Create(), 0);
            mCTcounter.CTStart();
            if (!StartThread())
            {
                systemCheck.ManualStop();
                return false;
            }
            return true;
        }
        public enum StopType
        {
            manual = 0,
            safety
        }

        /// <summary>
        /// 停止流程後需要做的事
        /// </summary>
        /// <returns></returns>
        public virtual bool StopThread() { return true; }
        public bool StopMachine(StopType stopType)
        {
            switch(stopType)
            {
                case StopType.manual:
                    systemCheck.ManualStop();
                    alarm.Alarm(ErrorInfo.Create(ErrorInfo.Manual.StopOk), 0);
                    break;
                case StopType.safety:
                    systemCheck.SafetyStop();
                    break;
            }
            if (!StopThread()) return false;
            if (stopEventHandler != null)
                stopEventHandler(this, new EventArgs());
            mCTcounter.CTstop();
            return true;
        }
        
        public enum PauseType
        {
            manual = 0,
            safety
        }
        /// <summary>
        /// 暫停流程後需要做的事
        /// </summary>
        /// <returns></returns>      
        public virtual bool PauseThread() { return true; }
        public bool PauseMachine(PauseType pauseType)
        { 
            switch (pauseType)
            {
                case PauseType.manual:
                    systemCheck.ManualPause();
                    alarm.Alarm(ErrorInfo.Create(ErrorInfo.Manual.PauseOk), 0);
                    break;
                case PauseType.safety:
                    systemCheck.SafetyPause();
                    break;
            }
            if (!PauseThread()) return false;
            if (pauseEventHandler != null)
                pauseEventHandler(this, new EventArgs());
            return true;
        }
        /// <summary>
        /// 繼續流程後需要做的事
        /// </summary>
        /// <returns></returns>
        public virtual bool ResumeThread() { return true; }      
        public bool ResumeMachine()
        {
            if (!ResumeThread()) return false;
            if (resumeEventHandler != null)
                resumeEventHandler(this, new EventArgs());
            systemCheck.Start();
            alarm.Alarm(ErrorInfo.Create(ErrorInfo.Manual.ResumeOk), 0);
            alarm.Alarm(ErrorInfo.Create(), 0);
            return true;
        }
        /// <summary>
        /// 復歸流程，UI上的按鈕觸發
        /// </summary>
        /// <returns></returns>
        public abstract bool ResetMachine();
        /// <summary>
        /// 結束程式時關閉設備，UI上的按鈕觸發
        /// </summary>
        /// <returns></returns>
        public abstract bool DisposeSystem();
        /// <summary>
        /// 設定流程低速度，UI上的按鈕觸發
        /// </summary>
        /// <returns></returns>
        public abstract bool SetAutoRunningLowSpeed();
        /// <summary>
        /// 設定流程高速度，UI上的按鈕觸發
        /// </summary>
        /// <returns></returns>
        public abstract bool SetAutoRunningHighSpeed();

        public object Invoke(Delegate method)
        {
            if (mtdFormBase != null)
                return mtdFormBase.Invoke(method);
            else
                return null;
        }

        public object Invoke(Delegate method, params object[] args)
        {
            if (mtdFormBase != null)
                return mtdFormBase.Invoke(method, args);
            else
                return null;
        }

        public object BeginInvoke(Delegate method)
        {
            if (mtdFormBase != null)
                return mtdFormBase.BeginInvoke(method);
            else
                return null;
        }

        public object BeginInvoke(Delegate method, params object[] args)
        {
            if (mtdFormBase != null)
                return mtdFormBase.BeginInvoke(method, args);
            else
                return null;
        }
    }
}
```

這樣現在還剩5個問題了，加油:

1. 找不到類型或命名空間名稱 'MachineComponent' (是否遺漏了 using 指示詞或組件參考?) (SimpleArmMachine.cs)
2. 找不到類型或命名空間名稱 'MachineComponent' (是否遺漏了 using 指示詞或組件參考?) (SimpleArmMachine.cs)
3. 找不到類型或命名空間名稱 'MachineComponent' (是否遺漏了 using 指示詞或組件參考?) (TY_AXM25Form.cs)
4. 名稱 'MachineComponent' 不存在於目前的內容中 (TY_AXM25Form.cs)
5. 'AlarmState' 未包含 'None' 的定義 (TY_AXM25Form.cs)
