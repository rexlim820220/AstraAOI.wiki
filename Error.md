# MainForm implementation with InitializeComponent

你說得對。WinForms 規範是把 UI 初始化放在 partial 類別的 InitializeComponent 內，由 Designer 檔維護。以下提供一組可直接用於 .NET 5 的 MainForm 實作（分為 MainForm.cs 與 MainForm.Designer.cs），並示範如何注入相機控制介面與最小化 UI 控制邏輯。

---

## Interface abstraction for camera

為了降低對 Basler 型別的耦合、提升可測試性，我們先以介面包一層，回傳標準 Bitmap（而不是 IGrabResult），讓 UI 不必知道底層 SDK 細節。

```csharp
// AstraAOI/CameraControl/ICameraController.cs
using System;
using System.Drawing;

namespace AstraAOI.CameraControl
{
    public interface ICameraController : IDisposable
    {
        bool IsOpen { get; }
        void Open();
        void Close();

        // 拍一張影像並回傳 Bitmap，方便 UI 顯示與測試替身注入
        Bitmap GrabOne(int timeoutMs = 5000);
    }
}
```

---

## MainForm.cs

```csharp
// AstraAOI/UI/MainForm.cs
using System;
using System.Drawing;
using System.Windows.Forms;
using AstraAOI.CameraControl;

namespace AstraAOI.UI
{
    public partial class MainForm : Form
    {
        private readonly ICameraController _camera;

        public MainForm(ICameraController camera)
        {
            _camera = camera ?? throw new ArgumentNullException(nameof(camera));
            InitializeComponent();
            WireEvents();
        }

        private void WireEvents()
        {
            this.Load += MainForm_Load;
            this.FormClosed += MainForm_FormClosed;
            btnGrab.Click += BtnGrab_Click;
        }

        private void MainForm_Load(object sender, EventArgs e)
        {
            lblStatus.Text = _camera.IsOpen ? "Camera: Open" : "Camera: Closed";
        }

        private void BtnGrab_Click(object sender, EventArgs e)
        {
            try
            {
                ToggleUi(false);
                lblStatus.Text = "Grabbing...";
                using (var bmp = _camera.GrabOne(5000))
                {
                    // 需要複製一份，避免 using 區塊釋放後 PictureBox 仍引用同一個物件
                    pictureBox.Image?.Dispose();
                    pictureBox.Image = (Bitmap)bmp.Clone();
                }
                lblStatus.Text = "Grab OK";
            }
            catch (Exception ex)
            {
                lblStatus.Text = "Grab Failed";
                ErrorHandler.Show("Grab failure", ex.Message);
            }
            finally
            {
                ToggleUi(true);
            }
        }

        private void MainForm_FormClosed(object sender, FormClosedEventArgs e)
        {
            // 不在這裡關相機，由 Startup 在 Application.Run 之後統一關閉
            // 但若你想防禦性處理，也可在這裡 Close()，並在 Startup.Close 前做狀態判斷
        }

        private void ToggleUi(bool enabled)
        {
            btnGrab.Enabled = enabled;
        }
    }
}
```

---

## MainForm.Designer.cs

```csharp
// AstraAOI/UI/MainForm.Designer.cs
using System.ComponentModel;
using System.Drawing;
using System.Windows.Forms;

namespace AstraAOI.UI
{
    partial class MainForm
    {
        private IContainer components = null;

        // UI controls
        private PictureBox pictureBox;
        private Button btnGrab;
        private Label lblStatus;

        protected override void Dispose(bool disposing)
        {
            if (disposing)
            {
                if (pictureBox?.Image != null)
                {
                    pictureBox.Image.Dispose();
                    pictureBox.Image = null;
                }
                components?.Dispose();
            }
            base.Dispose(disposing);
        }

        private void InitializeComponent()
        {
            this.components = new Container();
            this.pictureBox = new PictureBox();
            this.btnGrab = new Button();
            this.lblStatus = new Label();

            // MainForm
            this.SuspendLayout();
            this.Text = "AstraAOI - Main";
            this.StartPosition = FormStartPosition.CenterScreen;
            this.ClientSize = new Size(960, 600);
            this.MinimumSize = new Size(800, 500);

            // pictureBox
            this.pictureBox.BackColor = Color.Black;
            this.pictureBox.Location = new Point(16, 16);
            this.pictureBox.Name = "pictureBox";
            this.pictureBox.Size = new Size(800, 540);
            this.pictureBox.SizeMode = PictureBoxSizeMode.Zoom;
            this.pictureBox.TabStop = false;

            // btnGrab
            this.btnGrab.Location = new Point(832, 16);
            this.btnGrab.Name = "btnGrab";
            this.btnGrab.Size = new Size(100, 36);
            this.btnGrab.Text = "Grab";
            this.btnGrab.UseVisualStyleBackColor = true;

            // lblStatus
            this.lblStatus.AutoSize = true;
            this.lblStatus.Location = new Point(832, 68);
            this.lblStatus.Name = "lblStatus";
            this.lblStatus.Size = new Size(95, 15);
            this.lblStatus.Text = "Camera: Closed";

            // add controls
            this.Controls.Add(this.pictureBox);
            this.Controls.Add(this.btnGrab);
            this.Controls.Add(this.lblStatus);

            this.ResumeLayout(false);
            this.PerformLayout();
        }
    }
}
```

---

## Notes and integration

- Program 与 Startup：你已有實作。Startup 建議在 Application.Run 後做 camera.Close（已完成）。
- .csproj 確認：
  - TargetFramework net5.0-windows
  - UseWindowsForms true
  - 指定 StartupObject 為 AstraAOI.Program
- 測試替身：你可以在單元測試注入一個 FakeCamera 實作 ICameraController，回傳固定 Bitmap，達成 UI 自動化測試或手動驗證。

```xml
<!-- AstraAOI/AstraAOI.csproj (片段) -->
<PropertyGroup>
  <OutputType>Exe</OutputType>
  <TargetFramework>net5.0-windows</TargetFramework>
  <UseWindowsForms>true</UseWindowsForms>
  <StartupObject>AstraAOI.Program</StartupObject>
  <Nullable>enable</Nullable>
  <PlatformTarget>x64</PlatformTarget>
</PropertyGroup>
```

---

## Suggested commit message

```text
feat(ui): add WinForms MainForm with InitializeComponent and camera injection

- Implemented partial MainForm with Designer InitializeComponent
- Added picture preview, status label, and Grab action
- Decoupled UI from SDK via ICameraController (Bitmap-based)
- Preserved startup lifecycle (open in Startup, close after Application.Run)
```