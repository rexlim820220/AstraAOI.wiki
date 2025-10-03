以下是整理後的 `README.md` 內容，已經進行了分類、標題層級調整，以及適當的段落分隔，讓內容更加清晰易讀：

---

# 硬體初始化與配置

## 相依參考專案

1. MtdLibrary
2. IoControl

---

## 硬體自動初始化參數設置

此功能會根據 `Config.ini` 內的硬體設定自動生成硬體物件，並與顯示元件進行連結。這是一個選擇性功能，若不使用該功能，可以手動編寫程式碼來進行初始化和連結。

### 自動初始化程式碼範例

1. `AutoInitialCCD.BuildNiViewers(CONFIG_FILE_PATH, Controls)`
   用來建立顯示元件。

2. `AutoInitialCCD.BuildCameras(CONFIG_FILE_PATH, Controls)`
   用來建立相機物件。建立後可使用 `AutoInitialCCD.cameras[NAME]` 透過相機名稱來取得物件。

3. `AutoInitialLightController.BuildLightControllers(CONFIG_FILE_PATH, DO)`
   用來建立光源控制器物件。建立後可使用 `AutoInitialLightController.lightControllers[NAME]` 透過名稱來取得物件。

4. `AutoInitialCCD_LightModule.BuildCCDLightModules(CONFIG_FILE_PATH, Controls)`
   用來建立相機光源模組物件。建立後可使用 `AutoInitialCCD_LightModule.ccdlightmodules[NAME]` 透過名稱來取得物件。

5. `AutoInitialImageProcess.BuildProcessSessionBuilder(CONFIG_FILE_PATH, Controls)`
   用來自動生成影像處理編輯元件，並與 Form 上的控制元件進行連結。影像處理元件也會與相機影像進行連結。透過 `AutoInitialImageProcess.processSessionBuilders[NAME]` 可以取得對應的元件。

---

## 配置檔案說明

### Camera.ini - 相機裝置設定

**範例說明：**

* **Section 名稱**: 對應 `Config.ini` 中的硬體名稱。

* **CameraType**: 相機類型，支援以下選項：

  * `Pylon` 或 `Pylon_V61`：Basler 相機，需安裝 Pylon 6.1。
  * `Pylon_V62`：Basler 相機，需安裝 Pylon 6.2。
  * `HikVision`：海康相機。
  * `Virtual`：無硬體裝置，虛擬相機。

* **CameraEquipmentName**: 相機設置名稱，用於連接軟體時識別裝置。

* **PackageSize**: Basler 相機的傳輸封包大小，建議值為 `6000`。

---

### LightControl.ini - 光源控制器設定

**範例說明：**

* **Section 名稱**: 固定為 `LightController`，若使用虛擬光控器，則名稱為 `virtual`。

* **XXX_Type**: 光源控制器類型，支援以下選項：

  * `OPT` / `NARO` / `VIRTUAL`（虛擬光控器）。

* **XXX_IP**: 若使用 `OPT` 光控器並使用 TCP/IP 通訊，填寫 IP 地址。

* **XXX_SerialName**: 若使用 `NARO` 光控器或 `OPT` 且使用 COM 通訊，填寫 COM 端口名稱。

---

#### 光源控制器的其他設定

* **XXX_LinkType**: 僅 `OPT` 支援，通訊方式，選項包括：

  * `Ethernet`
  * `SerialPort`

* **XXX_TriggerByDo**: T/F，是否由 DO 觸發光源。若為 `T`，則需設定 `XXX_TriggerDO_Names`。

* **XXX_TriggerDO_Names**: 觸發 DO 的名稱，會在光源開啟時觸發 DO。

* **XXX_UsageNames**: 定義一個或多個拍照情境名稱，對應多組光控器的 Channel 設定。

* **LightChannels_OOO**: 拍照情境 `OOO` 使用的光控器 Channel 設定。Channel 從 1 開始。

**範例**:
`LightChannels_OOO=XXX_A:1,3,4|XXX_B:1,3`
表示情境 `OOO` 使用光控器 `XXX_A` 的 Channel 1, 3, 4，及光控器 `XXX_B` 的 Channel 1, 3。

---

### CameraLightControlModule.ini - 相機光源模組設定

**範例說明：**

* **Camera**: 使用的相機名稱。
* **LightController**: 使用的光源控制器名稱，可以是多個，名稱之間以逗號分隔。
* **UsageName**: 相機光源模組的拍照情境名稱。
* **ImagePath**: 拍照時的自動存儲路徑。
* **WithSnapButton**: T/F，是否需要在 Form 上顯示額外的拍照按鈕。

---

### NIViewer.ini - 畫面顯示視窗設定

**範例說明：**

* **TabControl 名稱**: 需在 Form 上設置一個名稱為 `tcCCDDisplaySelect` 的 TabControl，程式會將 `NiViewer` 生成在其上。

* **OfficalMode**: T/F，是否連接顯示相機拍照內容。如果為 F，則視窗可顯示圖檔。

* **TabPageText**: 顯示元件的名稱，將生成在 `tcCCDDisplaySelect` 下的 Tab 頁面中。

* **CCD_Name**: 在 `OfficialMode` 為 T 時顯示的相機名稱。

---

### ImageProcessSessionBuilder.ini - 影像處理元件設定

**範例說明：**

* **SessionBuilderIniFilePath**: 影像處理流程檔案路徑，該檔案會在程式編輯後自動生成。
* **ParameterFilePath**: 影像處理參數檔案路徑，可以與 `SessionBuilderIniFilePath` 相同。
* **Camera**: 影像來源相機名稱。
* **PreProcessSessionName**: 若該影像處理是接續某影像處理結果，則填入該影像處理名稱，否則填寫 `NA`。

---

這樣整理後的 `README.md` 應該更容易理解與使用。如果需要進一步調整或補充更多細節，請隨時告訴我！
