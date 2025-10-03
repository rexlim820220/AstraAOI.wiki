好了，改完了`IOTable.csv`和`TY_AXM25Form.designer.cs`後，我們來重構原本的`TY_AXM25Form.cs`吧。以下是原本的`TY_AXM25Form.cs`的內容:

```
using System;
using System.Collections.Generic;
using System.ComponentModel;
using System.Data;
using System.Drawing;
using System.Linq;
using System.Text;
using System.Threading.Tasks;
using System.Windows.Forms;
using System.Resources;
using MtdFramework;
using ConfigParameter;
using AutoProcess;
using MtdLibrary;
using AMS.Profile;

namespace TY_AXM25_DOE
{
    public partial class TY_AXM25Form : MtdFormBase
    {
        private AXM25Machine machine;
        Ini config;
        

        public int loopTimes = 30;
        public int autoRetryTimes { get; set; }
        public TY_AXM25Form()
        {
            machine = new AXM25Machine(this);
            equipment = machine;
            InitializeComponent();
            //otherLanguageManager = new ResourceManager("TY_AXM25_DOE.Resources.Languange.TY_AXM25Form", typeof(TY_AXM25Form).Assembly);
           
        }

        private void Assem_Form_Load(object sender, EventArgs e)
        {
            numUD_LoopTimes.Value = loopTimes;
            if (machine.StateMachine_Robot != null)
            {
                robotThreadCommunicationControl.LinkThreadCommunicationControl(typeof(Communication_Robot), machine.threadCommunicationVar);
                robotThreadStepRunUI.LinkThreadStepRunUI(machine.StateMachine_Robot, null, this);
                tbTimes.Text = Convert.ToString(0);
                machine.UpdateText += update;
            }
            if (machine.StateMachine_Cable !=null)
            {
                clampThreadStepRunUI.LinkThreadStepRunUI(machine.StateMachine_Cable, null, this);

            }
            
        }

        private void numUD_LoopTimes_ValueChanged(object sender, EventArgs e)
        {
            loopTimes = (int)numUD_LoopTimes.Value;
            autoRetryTimes = (int)numUD_LoopTimes.Value;
        }
        private void cbRobotStart_CheckedChanged(object sender, EventArgs e)
        {
            if (cbRobotStart.CheckState == CheckState.Checked)
            {
                DialogResult robotStart = MessageBox.Show("勾選\"手臂開始訊號\"手臂將會開始移動, 請注意!", "手臂開始訊號",
                                                                    MessageBoxButtons.OKCancel, MessageBoxIcon.Exclamation,
                                                                    MessageBoxDefaultButton.Button2, MessageBoxOptions.ServiceNotification);
                if (robotStart == DialogResult.OK)
                {
                    machine.threadCommunicationVar.robotStart = true;
                }
                else
                {
                    machine.threadCommunicationVar.robotStart = false;
                }
            }
            else
            {
                machine.threadCommunicationVar.robotStart = false;
            }

            string logMsg = (machine.threadCommunicationVar.robotStart) ? "勾選手臂開始訊號" : "未勾選手臂開始訊號";
            MessageLog.GetMessageLog().MotionLog("主頁面", Categories.MANUAL, "", logMsg, false);
        }

        public void CancelCheck()
        {
            machine.threadCommunicationVar.robotStart = false;
        }
        public void ResetTimes()
        {
            tbTimes.Text = Convert.ToString(0);
        }
        public void update()
        {
            if (tbTimes.InvokeRequired)
            {
                tbTimes.Invoke((MethodInvoker)delegate
                {
                    tbTimes.Text = Convert.ToString(machine.threadCommunicationVar.robotTimes);
                });
            }
            else
            {
                tbTimes.Text = Convert.ToString(machine.threadCommunicationVar.robotTimes);
            }
        }
        private void mainPage_Click(object sender, EventArgs e)
        {

        }

    }
}
```

你可以根據我們剛剛的修改，判斷哪些是要保留的嗎?另外，如果你覺得有疑慮，或是有可能用到想要加回去`TY_AXM25Form.designer.cs`，你可以隨時跟我討論。