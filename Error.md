我發現我在`D:\TestCsharpMotion\SharedLibraries\mtd-share-lib-mtdcv`裡面還有這個`Component.cs`檔案沒有重構成功，因此出現了以下的錯誤:

```
using System;
using System.Collections.Generic;
using System.Collections.ObjectModel;
using System.Linq;
using System.Windows.Forms;

namespace MtdCV.Core
{
    // 🔧 Placeholder 類別
    public class VisionImage { }

    public class Ini
    {
        public Ini(string path) { }
        public string GetValue(string section, string key, string defaultValue) => defaultValue;
    }

    public class NIViewer
    {
        public void Show() { }
    }

    public class InputParameter { }

    public class InputConstructorDataForm : Form
    {
        public InputConstructorDataForm(InputParameter param, string[] names) { }
    }

    public class InputConstructorDataForm_ArrayInput : Form
    {
        public InputConstructorDataForm_ArrayInput(InputParameter param, string name) { }
    }

    // 🧩 MessageContainer 類別
    public class MessageContainer
    {
        private string name = "";
        public string Name => name;

        private MessageContainer msg_previous = null;
        public string msg = "";

        public MessageContainer(string name) { this.name = name; }

        public void LinkBaseContainer(MessageContainer _msg_container) => this.msg_previous = _msg_container;

        public string GetAllPreviousMessage() => msg_previous?.msg ?? "";

        public List<string> GetAllActionNames()
        {
            List<string> temp = new List<string> { Name };
            MessageContainer _container = msg_previous;
            while (_container != null)
            {
                temp.Add(_container.Name);
                _container = _container.msg_previous;
            }
            return temp;
        }
    }

    // 🧩 Component 抽象類別
    public abstract class Component
    {
        public MessageContainer msg_container = null;
        public abstract bool Process(VisionImage image);
        public abstract bool Process(VisionImage image, string preImgPSMsg);
        public abstract List<string> GetAllPreviousActionNames();
    }

    // 🧩 DecoratorProcess 類別
    public abstract class DecoratorProcess : Component
    {
        protected string name = "";
        protected string type = "";
        private bool bResultFailStillContinueNextAlgorithm = false;

        public bool IsResultFailStillContinueNextAlgorithm => bResultFailStillContinueNextAlgorithm;
        public string Name => name;
        public string Type => type;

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
            return System.Reflection.Assembly.GetAssembly(typeof(DecoratorProcess))
                .GetTypes()
                .Where(t => t.IsClass && !t.IsAbstract && t.IsSubclassOf(typeof(DecoratorProcess)))
                .ToList();
        }

        public static string TypeName_CH() => "TypeName_CH 子類別未加入內容";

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

        public virtual string[] GetConstructParameters() => null;

        public virtual void ShowSettingWindow(NIViewer niViewer) { }

        public bool RunPreviousProcesses(VisionImage image, string preImgPSMsg)
        {
            bool bOK = true;
            if (previousImgProcess != null)
                bOK &= previousImgProcess.Process(image, preImgPSMsg);

            msg_container.msg = msg_container.GetAllPreviousMessage();
            if (string.IsNullOrEmpty(msg_container.msg) && !string.IsNullOrEmpty(preImgPSMsg))
                msg_container.msg = preImgPSMsg;

            return bOK;
        }

        public override bool Process(VisionImage image) => RunPreviousProcesses(image, preImgPSMsg);

        public override bool Process(VisionImage image, string preImgPSMsg)
        {
            this.preImgPSMsg = preImgPSMsg;
            bool result = Process(image);
            this.preImgPSMsg = "";
            return result;
        }

        public void AddProcess(Component component)
        {
            previousImgProcess = component;
            msg_container.LinkBaseContainer(component?.msg_container);
        }

        public void RemoveProcess()
        {
            previousImgProcess = null;
            msg_container.LinkBaseContainer(null);
        }

        public void InheritProcessResult(Component component)
        {
            msg_container.LinkBaseContainer(component.msg_container);
        }

        public void ClearInherentProcessResult(Component component)
        {
            msg_container = null;
        }

        public override List<string> GetAllPreviousActionNames() => msg_container.GetAllActionNames();

        public virtual void ReadModelSettingFile(string receipeName) { }
    }

    // 🧩 ImgProcessSession 類別
    public class ImgProcessSession : Collection<DecoratorProcess>
    {
        private string _msg = "";
        public string Msg => _msg;

        public ImgProcessSession PreImgProcessSession { get; protected set; } = null;

        public void SetPreProcessSession(ImgProcessSession process)
        {
            PreImgProcessSession = process;
        }

        public new void Add(DecoratorProcess process)
        {
            if (process == null) return;
            if (Count > 0)
                process.AddProcess(this[Count - 1]);
            else
                process.RemoveProcess();
            base.Add(process);
        }

        public new void RemoveAt(int index)
        {
            if (index < 0 || index >= Count)
                throw new ArgumentException("index超過範圍", "錯誤");

            if (Count > index + 1)
            {
                if (index > 0)
                    this[index + 1].AddProcess(this[index - 1]);
                else
                    this[index + 1].AddProcess(null);
            }
            base.RemoveAt(index);
        }

        public new void Insert(int index, DecoratorProcess item)
        {
            if (index >= Count)
                throw new ArgumentException("index超過範圍", "錯誤");

            this[index].AddProcess(item);
            if (index > 0)
                item.AddProcess(this[index - 1]);
            base.Insert(index, item);
        }

        public new void Clear()
        {
            foreach (DecoratorProcess process in this)
                process.RemoveProcess();
            base.Clear();
        }

        public bool run(VisionImage image)
        {
            _msg = "";
            string previousMsg = PreImgProcessSession?.Msg ?? "";
            bool result = this[Count - 1].Process(image, previousMsg);
            _msg = this[Count - 1].msg_container.msg;
            return result;
        }

        public DecoratorProcess GetLastProcessComponent() => Count > 0 ? this[Count - 1] : null;

        public void InheritProcessResult(ImgProcessSession session_previous)
        {
            if (Count == 0) return;
            this[0].InheritProcessResult(session_previous.GetLastProcessComponent());
        }

        public DecoratorProcess GetMember(string name)
        {
            return this.FirstOrDefault(member => member.Name == name);
        }

        public List<string> GetAllProcess_Type_and_Name()
        {
            return Count > 0
                ? this.Select(p => $"{p.Type}:{p.Name}").ToList()
                : null;
        }
    }
}


```