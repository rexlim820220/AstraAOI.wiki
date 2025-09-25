我發現我在`D:\TestCsharpMotion\SharedLibraries\mtd-share-lib-mtdcv`裡面還有這個`Component.cs`檔案沒有重構成功，因此出現了以下的錯誤:

```


D:\TestCsharpMotion\SharedLibraries\mtd-share-lib-mtdcv\Component.cs(1,7): error CS0246: 找不到類型或命名空間名稱 'MtdLibrary' (是否遺漏了 using 指示詞或組件參考?) [D:\TestCsharpMotion\SharedLibraries\mtd-share-lib-mtdcv\MtdCV.csproj]
D:\TestCsharpMotion\SharedLibraries\mtd-share-lib-mtdcv\Component.cs(2,7): error CS0246: 找不到類型或命名空間名稱 'NationalInstruments' (是否遺漏了 using 指示詞或組件參考?) [D:\TestCsharpMotion\SharedLibraries\mtd-share-lib-mtdcv\MtdCV.csproj]
D:\TestCsharpMotion\SharedLibraries\mtd-share-lib-mtdcv\MsgAnalysis.cs(1,7): error CS0246: 找不到類型或命名空間名稱 'NationalInstruments' (是否遺漏了 using 指示詞或組件參考?) [D:\TestCsharpMotion\SharedLibraries\mtd-share-lib-mtdcv\MtdCV.csproj]
D:\TestCsharpMotion\SharedLibraries\mtd-share-lib-mtdcv\MsgAnalysis.cs(2,7): error CS0246: 找不到類型或命名空間名稱 'NationalInstruments' (是否遺漏了 using 指示詞或組件參考?) [D:\TestCsharpMotion\SharedLibraries\mtd-share-lib-mtdcv\MtdCV.csproj]
D:\TestCsharpMotion\SharedLibraries\mtd-share-lib-mtdcv\Component.cs(55,38): error CS0246: 找不到類型或命名空間名稱 'VisionImage' (是否遺漏了 using 指示詞或組件參考?) [D:\TestCsharpMotion\SharedLibraries\mtd-share-lib-mtdcv\MtdCV.csproj]
D:\TestCsharpMotion\SharedLibraries\mtd-share-lib-mtdcv\Component.cs(56,38): error CS0246: 找不到類型或命名空間名稱 'VisionImage' (是否遺漏了 using 指示詞或組件參考?) [D:\TestCsharpMotion\SharedLibraries\mtd-share-lib-mtdcv\MtdCV.csproj]
D:\TestCsharpMotion\SharedLibraries\mtd-share-lib-mtdcv\Component.cs(88,147): error CS0246: 找不到類型或命名空間名稱 'Ini' (是否遺漏了 using 指示詞或組件參考?) [D:\TestCsharpMotion\SharedLibraries\mtd-share-lib-mtdcv\MtdCV.csproj]
D:\TestCsharpMotion\SharedLibraries\mtd-share-lib-mtdcv\Component.cs(88,165): error CS0246: 找不到類型或命名空間名稱 'NIViewer' (是否遺漏了 using 指示詞或組件參考?) [D:\TestCsharpMotion\SharedLibraries\mtd-share-lib-mtdcv\MtdCV.csproj]
D:\TestCsharpMotion\SharedLibraries\mtd-share-lib-mtdcv\Component.cs(93,23): error CS0246: 找不到類型或命名空間名稱 'InputParameter' (是否遺漏了 using 指示詞或組件參考?) [D:\TestCsharpMotion\SharedLibraries\mtd-share-lib-mtdcv\MtdCV.csproj]
D:\TestCsharpMotion\SharedLibraries\mtd-share-lib-mtdcv\Component.cs(101,23): error CS0246: 找不到類型或命名空間名稱 'InputParameter' (是否遺漏了 using 指示詞或組件參考?) [D:\TestCsharpMotion\SharedLibraries\mtd-share-lib-mtdcv\MtdCV.csproj]
D:\TestCsharpMotion\SharedLibraries\mtd-share-lib-mtdcv\Component.cs(109,92): error CS0246: 找不到類型或命名空間名稱 'Ini' (是否遺漏了 using 指示詞或組件參考?) [D:\TestCsharpMotion\SharedLibraries\mtd-share-lib-mtdcv\MtdCV.csproj]
D:\TestCsharpMotion\SharedLibraries\mtd-share-lib-mtdcv\Component.cs(109,110): error CS0246: 找不到類型或命名空間名稱 'NIViewer' (是否遺漏了 using 指示詞或組件參考?) [D:\TestCsharpMotion\SharedLibraries\mtd-share-lib-mtdcv\MtdCV.csproj]
D:\TestCsharpMotion\SharedLibraries\mtd-share-lib-mtdcv\Component.cs(119,47): error CS0246: 找不到類型或命名空間名稱 'NIViewer' (是否遺漏了 using 指示詞或組件參考?) [D:\TestCsharpMotion\SharedLibraries\mtd-share-lib-mtdcv\MtdCV.csproj]
D:\TestCsharpMotion\SharedLibraries\mtd-share-lib-mtdcv\Component.cs(121,42): error CS0246: 找不到類型或命名空間名稱 'VisionImage' (是否遺漏了 using 指示詞或組件參考?) [D:\TestCsharpMotion\SharedLibraries\mtd-share-lib-mtdcv\MtdCV.csproj]
D:\TestCsharpMotion\SharedLibraries\mtd-share-lib-mtdcv\Component.cs(136,38): error CS0246: 找不到類型或命名空間名稱 'VisionImage' (是否遺漏了 using 指示詞或組件參考?) [D:\TestCsharpMotion\SharedLibraries\mtd-share-lib-mtdcv\MtdCV.csproj]
D:\TestCsharpMotion\SharedLibraries\mtd-share-lib-mtdcv\Component.cs(260,25): error CS0246: 找不到類型或命名空間名稱 'VisionImage' (是否遺漏了 using 指示詞或組件參考?) [D:\TestCsharpMotion\SharedLibraries\mtd-share-lib-mtdcv\MtdCV.csproj]
D:\TestCsharpMotion\SharedLibraries\mtd-share-lib-mtdcv\Component.cs(141,38): error CS0246: 找不到類型或命名空間名稱 'VisionImage' (是否遺漏了 using 指示詞或組件參考?) [D:\TestCsharpMotion\SharedLibraries\mtd-share-lib-mtdcv\MtdCV.csproj]
```

請幫我移除所有的錯誤，先讓他編過。

```
using MtdLibrary.Tool;
using NationalInstruments.Vision;
using System;
using System.Collections.Generic;
using System.Collections.ObjectModel;
using System.Linq;

namespace MtdCV
{
    public class MessageContainer
    {
        private string name = "";
        public string Name { get { return name; } }

        private MessageContainer msg_previous = null;
        public string msg = "";
        public MessageContainer(string name) { this.name = name; }

        /// <summary>
        /// Link to previous image processing message container 
        /// </summary>
        /// <param name="_msg_container"> Previous message container of image processing </param>
        public void LinkBaseContainer(MessageContainer _msg_container) { this.msg_previous = _msg_container; }

        /// <summary>
        /// Get all previous image processing result message
        /// </summary>
        /// <returns> Previous image processing result message </returns>
        public string GetAllPreviousMessage()
        {
            if (msg_previous == null) { return ""; }
            return msg_previous.msg;
        }

        /// <summary>
        /// Get all image processing name from result message
        /// </summary>
        /// <returns> Name list of image processing </returns>
        public List<string> GetAllActionNames()
        {
            List<string> temp = new List<string>();
            MessageContainer _container = msg_previous;
            temp.Add(Name);
            while (_container != null)
            {
                temp.Add(_container.Name);
                _container = _container.msg_previous;
            }
            return temp;
        }
    }
    public abstract class Component
    {
        public MessageContainer msg_container = null;
        public abstract bool Process(VisionImage image);
        public abstract bool Process(VisionImage image, string preImgPSMsg);
        public abstract List<string> GetAllPreviousActionNames();
    }

    public abstract class DecoratorProcess : Component
    {
        protected string name = "";
        protected string type = "";
        private bool bResultFailStillContinueNextAlgorithm = false;
        public bool IsResultFailStillContinueNextAlgorithm { get { return bResultFailStillContinueNextAlgorithm; } }
        public string Name { get { return name; } }
        public string Type { get { return type; } }

        protected Component previousImgProcess = null;
        protected string preImgPSMsg = "";

        public DecoratorProcess(string name, string type, bool bResultFailStillContinueNextAlgorithm = false)
        {
            this.name = name;
            this.type = type;
            this.bResultFailStillContinueNextAlgorithm = bResultFailStillContinueNextAlgorithm;
            msg_container = new MessageContainer(name);
        }

        public static List<Type> GetInheritedClasses()
        {
            //if you want the abstract classes drop the !TheType.IsAbstract but it is probably to instance so its a good idea to keep it.
            return System.Reflection.Assembly.GetAssembly(typeof(DecoratorProcess)).GetTypes().Where(TheType => TheType.IsClass && !TheType.IsAbstract && TheType.IsSubclassOf(typeof(DecoratorProcess))).ToList();
        }

        public static string TypeName_CH() { return "TypeName_CH 子類別未加入內容"; }

        public static ImgProcessSession AddProcIntoSession(ImgProcessSession session, string receipeName, string processPara, string sessionInfo, Ini parameterIni, NIViewer niViewer)
        {
            throw new Exception("AddProcIntoSession 子類別未加入內容");
        }

        public static InputParameter ShowInputParameterWindow(string[] constructParameterNames)
        {
            InputParameter temp = new InputParameter();
            InputConstructorDataForm inputForm = new InputConstructorDataForm(temp, constructParameterNames);
            inputForm.ShowDialog();
            return temp;
        }

        public static InputParameter ShowInputParameterArrayWindow(string arrayParameterName)
        {
            InputParameter temp = new InputParameter();
            InputConstructorDataForm_ArrayInput inputForm = new InputConstructorDataForm_ArrayInput(temp, arrayParameterName);
            inputForm.ShowDialog();
            return temp;
        }

        public static DecoratorProcess CreateWithInputWin(string receipeName, string type, Ini parameterIni, NIViewer niViewer, ImgProcessSession session)
        {
            throw new Exception("CreateWithInputWin 子類別未加入內容");
        }

        public virtual string[] GetConstructParameters()
        {
            return null;
        }

        public virtual void ShowSettingWindow(NIViewer niViewer) { return; }

        public bool RunPreviousProcesses(VisionImage image, string preImgPSMsg)
        {
            bool bOK = true;
            if (previousImgProcess != null) { bOK &= this.previousImgProcess.Process(image, preImgPSMsg); }
            msg_container.msg = msg_container.GetAllPreviousMessage();
            if (msg_container.msg == "" && preImgPSMsg != "")
                msg_container.msg = preImgPSMsg;
            return bOK;
        }

        /// <summary>
        /// Process a series of previous image processing
        /// </summary>
        /// <param name="image"> Image data </param>
        /// <returns> Image processing completed successfully </returns>
        public override bool Process(VisionImage image)
        {
            return RunPreviousProcesses(image, preImgPSMsg);
        }

        public override bool Process(VisionImage image, string preImgPSMsg)
        {
            this.preImgPSMsg = preImgPSMsg;
            bool _result = Process(image);
            this.preImgPSMsg = "";
            return _result;
        }

        public void AddProcess(Component component)
        {
            this.previousImgProcess = component;
            if (component == null)
            {
                this.msg_container.LinkBaseContainer(null);
            }
            else { this.msg_container.LinkBaseContainer(component.msg_container); }
        }

        public void RemoveProcess()
        {
            this.previousImgProcess = null;
            this.msg_container.LinkBaseContainer(null);
        }

        public void InheritProcessResult(Component component)
        {
            this.msg_container.LinkBaseContainer(component.msg_container);
        }

        public void ClearInherentProcessResult(Component component)
        {
            this.msg_container = null;
        }

        /// <summary>
        /// Get all image processing name from result message
        /// </summary>
        /// <returns> Name list of image processing </returns>
        public override List<string> GetAllPreviousActionNames()
        {
            return msg_container.GetAllActionNames();
            //List<string> temp = new List<string>();
            //temp.Add(name);
            //if (imgprocess != null)
            //{
            //    temp.AddRange(imgprocess.GetAllPreviousActionNames());
            //}
            //return temp;
        }

        public virtual void ReadModelSettingFile(string receipeName)
        { }
    }
    public class ImgProcessSession : Collection<DecoratorProcess>
    {
        private string _msg = "";
        public string Msg { get { return _msg; } }

        public ImgProcessSession PreImgProcessSession { get; protected set; } = null;
        public void SetPreProcessSession(ImgProcessSession process)
        {
            this.PreImgProcessSession = process;
        }

        /// <summary>
        /// Add image processing to program flow
        /// </summary>
        /// <param name="_process"> Image processing algorithm </param>
        public new void Add(DecoratorProcess _process)
        {
            if (_process == null) { return; }
            if (this.Count > 0) { _process.AddProcess(this[Count - 1]); }
            else { _process.RemoveProcess(); }
            base.Add(_process);
        }

        public new void RemoveAt(int index)
        {
            if (index < 0) { return; }
            if (index >= this.Count) { throw new System.ArgumentException("index超過範圍", "錯誤"); }
            if (this.Count > (index + 1))
            {
                if (index > 0)
                {
                    this[index + 1].AddProcess(this[index - 1]);
                }
                else
                {
                    this[index + 1].AddProcess(null);
                }
            }
            base.RemoveAt(index);
        }

        /// <summary>
        /// Insert image processing to program flow
        /// </summary>
        /// <param name="index"> Index of image process session </param>
        /// <param name="item"> Image process object </param>
        public new void Insert(int index, DecoratorProcess item)
        {
            if (index >= this.Count) { throw new System.ArgumentException("index超過範圍", "錯誤"); }
            if (this.Count > 0) { this[index].AddProcess(item); }
            if (index > 0)
            {
                item.AddProcess(this[index - 1]);
            }
            base.Insert(index, item);
        }

        public new void Clear()
        {
            foreach (DecoratorProcess _m in this)
            {
                _m.RemoveProcess();
            }
            base.Clear();
        }

        public bool run(VisionImage image)
        {
            _msg = "";
            string previousMsg = "";
            if (PreImgProcessSession != null)
                previousMsg = PreImgProcessSession.Msg;
            bool _result = this[Count - 1].Process(image, previousMsg);
            _msg = this[Count - 1].msg_container.msg;
            return _result;
        }

        public DecoratorProcess GetLastProcessComponent()
        {
            if (Count > 0) { return this[Count - 1]; }
            else { return null; }
        }

        public void InheritProcessResult(ImgProcessSession session_previous)
        {
            if (this.Count == 0) { return; }
            else
            {
                this[0].InheritProcessResult(session_previous.GetLastProcessComponent());
            }
        }

        public DecoratorProcess GetMember(string name)
        {
            foreach (DecoratorProcess member in this.Items)
            {
                if (member.Name == name) { return member; }
            }
            return null;
        }

        public List<string> GetAllProcess_Type_and_Name()
        {
            if (this.Count > 0)
            {
                List<string> temp = new List<string>();
                for (int i = 0; i < this.Count; i++)
                {
                    temp.Add(this[i].Type + ":" + this[i].Name);
                }
                return temp;
            }
            return null;
        }

        public void ReadModelParameter(string receipeName)
        {
            foreach (DecoratorProcess member in this.Items)
            {
                member.ReadModelSettingFile(receipeName);
            }
        }
    }
}

```