好奇怪啊!我透過MSVS建置專案成功後，在執行時遇到以下錯誤:
```
System.Exception: 'Can not find section[SupportedReceipes] in config.ini (D:\AXM_AssemMachine_Para\Para\config.ini)'
```
但是我在`SD:\AXM_AssemMachine_Para\Para\'是有`config.ini`這個檔案存在的，而且其內容為:

```
[Station]
AssemType=ACM
RobotNames=EpsonRobotA;EpsonRobotB
MotorNames=CableFeederZMotor
IOCardQty=3
PassWord=54321
LastReceipe=AXM25
CCD_Names=CameraInRobotA;CameraInRobotB;CameraToHand
NiViewer_Names=Niviewer_CameraInRobotA;Niviewer_CameraInRobotB;Niviewer_CameraToHand
LightController_Names=LightCtrler
CcdLightModule_Names=CameraLightInRobotA;CameraLightInRobotB;CameraLightToHand
ElecCylinderNames=ElecCylinder
GripperNames=GripperA;GripperB
SerialPorts=COM2;COM11;COM13
BarcodeReaders=BarcodeReader_Cable;BarcodeReader_PCB;BarcodeReader_Coldplate

[SupportedReceipes]
ModelA=AXM25

[Language]
List=Chinese,EN-US
Language=Chinese

[Paths]
RobotAPointFilePath=Para\EpsonRobotA
RobotBPointFilePath=Para\EpsonRobotB
IOTable=Para\IOTable.csv
ErrorTable=Para\ErrorTable.csv
MotionTable=Para\MotionTable.csv
LogPath=RawData\Log\
NumberLogPath=Para\Number.log
DBProgram=Database\ACS\bin\ACS.exe
DBConfig=Database\ACS\cfg\ACS.ini
DBLogUploadConfig=Database\ACS\cfg\ACS_AMM.ini


[Options]
EnableDoorSensor=0
EnableColorLight=1
EnableESTP=1
EnablePneumaticSupplyCheck=1

[SFIS]
Device=245346
ProgramId=TSP_ICUAT
ProgramPwd=@Q[6Xb
UserAccount=LA1900007
UserPassword=
TSP=ASSY_LINK
CheckRouteType=1
GetVersionType=MOKPD_INFO
InputDataType=1
Url=http://192.168.24.156/SFISWebService/SFISTSPWebService.asmx



[BarcodeReader]
SettingFilePath=D:\AXM_AssemMachine_Para\Para\BarcodeReader
ReaderIP=192.168.0.100



[AgvCommunicate]
Dir=\\10.197.189.137\public
StationName=STOP_4

```

你可以看到SupportedReceipes確實存在。但為甚麼會報錯呢?

