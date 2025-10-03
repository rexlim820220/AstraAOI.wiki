|嚴重性|程式碼|說明|
|-----|------|---|
|錯誤|CS7036|未提供任何可對應到 'VirtualIOCard.VirtualIOCard(CardType, int, VirtualDioForm)' 之必要型式參數 'cardType' 的引數|
|錯誤|CS0246|找不到類型或命名空間名稱 'IIOCard' (是否遺漏了 using 指示詞或組件參考?)|
|錯誤|CS0246|找不到類型或命名空間名稱 'IIOCard' (是否遺漏了 using 指示詞或組件參考?)|
|錯誤|CS0246|找不到類型或命名空間名稱 'IIOCard' (是否遺漏了 using 指示詞或組件參考?)|
|錯誤|CS0246|找不到類型或命名空間名稱 'IIOCard' (是否遺漏了 using 指示詞或組件參考?)|
|錯誤|CS0246|找不到類型或命名空間名稱 'IIOCard' (是否遺漏了 using 指示詞或組件參考?)|
|錯誤|CS0246|找不到類型或命名空間名稱 'IIOCard' (是否遺漏了 using 指示詞或組件參考?)|
|錯誤|CS0246|找不到類型或命名空間名稱 'IIOCard' (是否遺漏了 using 指示詞或組件參考?)|
|錯誤|CS0246|找不到類型或命名空間名稱 'ErrorCode' (是否遺漏了 using 指示詞或組件參考?)|
|錯誤|CS0246|找不到類型或命名空間名稱 'ErrorCode' (是否遺漏了 using 指示詞或組件參考?)|
|錯誤|CS1503|引數 2: 無法從 'IoControl.VirtualIOCard' 轉換成 'IIOCard'|
|錯誤|CS8370|在 C# 7.3 中無法使用 '建立具目標類型的物件' 功能。請使用語言版本 9.0 或更高的版本。|
|錯誤|CS8370|在 C# 7.3 中無法使用 '建立具目標類型的物件' 功能。請使用語言版本 9.0 或更高的版本。|
|錯誤|CS8370|在 C# 7.3 中無法使用 '建立具目標類型的物件' 功能。請使用語言版本 9.0 或更高的版本。|
|錯誤|CS0103|名稱 'ErrorMessage' 不存在於目前的內容中|
|錯誤|CS0103|名稱 'ErrorCode' 不存在於目前的內容中|
|錯誤|CS0103|名稱 'ErrorCode' 不存在於目前的內容中	TestCsharpMotion|
|錯誤|CS1061|'VirtualIOCard' 未包含 'SetInputState' 的定義，也找不到可接受類型 'VirtualIOCard' 第一個引數的可存取擴充方法 'SetInputState' (是否遺漏 using 指示詞或組件參考?)|
|錯誤|CS1061|'VirtualIOCard' 未包含 'SetInputState' 的定義，也找不到可接受類型 'VirtualIOCard' 第一個引數的可存取擴充方法 'SetInputState' (是否遺漏 using 指示詞或組件參考?)|
|錯誤|CS1061|'VirtualIOCard' 未包含 'GetInputState' 的定義，也找不到可接受類型 'VirtualIOCard' 第一個引數的可存取擴充方法 'GetInputState' (是否遺漏 using 指示詞或組件參考?)|
|錯誤|CS1061|'VirtualIOCard' 未包含 'GetInputState' 的定義，也找不到可接受類型 'VirtualIOCard' 第一個引數的可存取擴充方法 'GetInputState' (是否遺漏 using 指示詞或組件參考?)|


```

## 相依參考專案

1. MtdLibrary
2. IoControl

###	硬體自動初始化參數設置

透過讀取Config.ini內所寫硬體或元件,自動生成硬體物件或與顯示元件做連結。此為選用功能, 亦可自行寫程式碼來做初始化與連結等。
 
使用自動初始化時如下程式碼所示
 
1.	`AutoInitialCCD.BuildNiViewers(CONFIG_FILE_PATH,Controls)`:先建立顯示元件
2.	`AutoInitialCCD.BuildCameras(CONFIG_FILE_PATH, Controls)`:建立相機物件;建立成功後可以透過設定名稱取出相機物件`AutoInitialCCD.cameras[NAME]`
3.	`AutoInitialLightController.BuildLightControllers(CONFIG_FILE_PATH, DO)`:建立光源控制器物件;建立成功後可以透過設定名稱取出光控器物件`AutoInitialLightController.lightControllers[NAME]`
4.	`AutoInitialCCD_LightModule.BuildCCDLightModules(CONFIG_FILE_PATH, Controls)`:建立相機光源模組物件;建立成功後可以透過設定名稱取出物`AutoInitialCCD_LightModule.ccdlightmodules[NAME]`
5.	`AutoInitialImageProcess.BuildProcessSessionBuilder(CONFIG_FILE_PATH, Controls);`:自動生成影像處理編輯元件並與Form上Control做連結;同時該影像處理編輯元件與設定相機影像連結; 相同可透過名稱取出元件`AutoInitialImageProcess.processSessionBuilders[NAME]`

###	Camera.ini 相機裝置
 
範例如上

- Section名稱為Config.ini中所寫硬體名稱
  - CameraType; 相機類型;支援以下
  - Pylon或Pylon_V61>>Basler相機&電腦安裝Pylon6.1
  - Pylon_V62>>Basler相機&電腦安裝Pylon6.2
  - HikVision>>海康相機
  - Virtual>>無硬體裝置;虛擬相機
  - CameraEquipmentName; 相機軟體(PylonConfigration之類)中給相機設置名稱;軟體連線時透過該名稱找裝置
  - PackageSize; Basler相機使用參數;傳輸封包大小(該值可能影像拍照是否成功傳輸,建議值6000)

- LightControl.ini 光源控制器
 
範例如上;硬體Section名稱固定為LightController

若Config.ini所寫光源控制器名稱為XXX; 當光控器名稱寫為virtual時為虛擬光控器

  - XXX_Type;光控器類型;僅支援OPT/NARO/VIRTUAL

(XXX_Type=VIRTUAL亦表示為此光控器為虛擬光控器)

  - XXX_IP;若OPT光控器使用TCPIP通訊時使用IP
  - XXX_SerailName; NARO光控或OPT使用COM通訊時使用COM

- 名稱
  - XXX_LinkType;僅OPT使用(NARO可無視)通訊方式,支援以下
  - Ethernet
  - SerailPort
  - XXX_TriggerByDo; T/F 是否由DO觸發光源;若填T需填[XXX_TriggerDO_Names]
  - XXX_TriggerDO_Names;觸發DO名稱,軟體會由名稱找到對應DO,於打光時將DO開啟
  - XXX_UsageNames; 一個UsageName對應一個拍照情境應用,多組拍照情境及需設定多組;每組UsageName需再寫參數LightChannels_OOO (OOO為設定UsageName)設定使用光控器哪幾個Channel做打光
  - LightChannels_OOO;填寫拍照情境UsageName為OOO時拍照下使用對應光控器的Channel, Channel由1開始

例如LightChannels_OOO=XXX_A:1,3,4|XXX_B:1,3

表示此情境使用兩個光控器為XXX_A與XXX_B; XXX_A使用Channel 1,3,4而XXX_B使用Channel1與3
範例圖示下方[Default]為不同RECIPE下拍照各UsageName的相機曝光時間與光源強弱設定; 初始不須設定,使用軟體設定完後會寫入於此。
Default為當下使用參數Recipe名稱(程式中model名稱)
LightIntensitys_OOO為拍照情境UsageName為OOO拍照時使用光源強度值,光控器間以"|"間格並以光控器名稱做開頭, 多Channel時以',’分隔
例如LightIntensitys_OOO=XXX_A:100,150,255|XXX_B:10,5
需參考裝置參數中使用情境OOO下打光LightChannels_OOO設定內容,如LightChannels_OOO=XXX_A:1,3,4|XXX_B:1,3
表示XXX_A的Channel 1,3,4與XXX_B2的Channel 1,3亮度值
CCD_ExpTime_OOO為拍照情境UsageName=OOO拍照時的相機曝光時間(us)

- CameraLightControlModule.ini 相機光源模組
 
範例如上;硬體Section名稱固定為Config.ini所寫相機光源模組名稱

  - Camera; 模組使用相機名稱
  - LightController; 模組使用光源控制器名稱,多光控器時以","間格
  - UsageName; 此相機光源模組拍照情境名稱(對應光控器裡設定)
  - ImagePath; 拍照時自動存圖位置
  - WithSnapButton; T/F表示Form上是否有加額外拍照觸發Button;因為Form上NiViewer(見下圖A)對應相機;但有時單一相機有多使用情境(即多組相機光源模組使用相同相機);當有多組相機光源模組使用相同相機時為各拍照情境提供拍照測試按鍵所用。若涉T則Form上需有Name為btnXXXSnap的Button(XXX為此相機光源模組名稱)
 
- NIViewer.ini 畫面顯示視窗元件
 
範例如上;硬體Section名稱為`Config.ini`所寫顯示元件名稱

- Form上需有TabControl名稱為tcCCDDisplaySelect; 程式會將顯示元件NiViewer生成其上

  - OfficalMode; T/F表示是否連接顯示相機拍照內容;F時可為顯示圖檔使用視窗
  - TabPageText;會於tcCCDDisplaySelect生成設定名稱的TagePage,再將NiViewer生成於TabPage下
  - CCD_Name; OfficialMode為T時所顯示該名稱相機拍紹內容

 - ImageProcessSessionBuilder.ini 影像處理元件連結設定
 
範例如上;Section名稱為Config.ini所寫元件名稱

若名稱OOO;Form上需有MtdCV.ProcessSessionBuilderUI元件名稱為processSessionBuilderUI_OOO

  - SessionBuilderIniFilePath;影像處理流程檔案路徑(於程式編輯後會自動生成)
  - ParameterFilePath;影像處理參數檔案;可與SessionBuilderIniFilePath相同,即將參數寫於同一份檔案
  - Camera;圖片來源相機
  - PreProcessSessionName;若該影像處理為接續某影像處理結果後繼續;則此項填入該影像處理名稱;無則填NA
```