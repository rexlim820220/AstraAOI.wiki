我在查詢以下函式庫的內容中，希望找到有關一個類別`IOData`的引用。以下是所有相關符合的關鍵字:

```
PS D:\AXM25組裝機\AXM_AssemMachine0923_1> findstr /s /i /n "IOData" *.cs *.csproj
ShareLibraries\mtd-share-lib-iocontrol\IOCard\IOCard.cs:21:        public bool GetBit(IOData ioData) {
ShareLibraries\mtd-share-lib-iocontrol\IOCard\IOCard.cs:22:            byte pos = (byte)Math.Pow(2, ioData.Bit);
ShareLibraries\mtd-share-lib-iocontrol\IOCard\IOCard.cs:23:            byte value = (byte)(pos & DIValue[ioData.Port]);
ShareLibraries\mtd-share-lib-iocontrol\IOCard\IOCard.cs:166:        public virtual void WriteOuput(IOData ioData, bool state) {
ShareLibraries\mtd-share-lib-iocontrol\IOCard\IOCard.cs:167:            ErrorCode errorCode = WriteOutputBit(ioData.Port, ioData.Bit, state);
ShareLibraries\mtd-share-lib-iocontrol\IOCard\IOCard.cs:176:        public abstract void ReadInputBit(IOData ioData, out bool onoff);
ShareLibraries\mtd-share-lib-iocontrol\IOCard\IOCard.cs:177:        public bool ReadInputBitFromAllPorts(IOData ioData) {
ShareLibraries\mtd-share-lib-iocontrol\IOCard\IOCard.cs:179:            state = GetBitOfByte(DIValue[ioData.Port], ioData.Bit);
ShareLibraries\mtd-share-lib-iocontrol\IOCard\IOCard_EtherCAT.cs:77:        public override void ReadInputBit(IOData ioData, out bool onoff)
ShareLibraries\mtd-share-lib-iocontrol\IOCard\IOCard_EtherCAT.cs:80:            Motion.mAcm_DaqDiGetByte(m_DeviceHandle, ioData.Port, ref value);
ShareLibraries\mtd-share-lib-iocontrol\IOCard\IOCard_EtherCAT.cs:81:            onoff = GetBitOfByte(value, ioData.CardIndex);
ShareLibraries\mtd-share-lib-iocontrol\IOCard\RealIOCard.cs:104:        public bool ReadOutputBit(IOData ioData) {
ShareLibraries\mtd-share-lib-iocontrol\IOCard\RealIOCard.cs:105:            return GetBitOfByte(ioData.Port, ioData.Bit);
ShareLibraries\mtd-share-lib-iocontrol\IOCard\RealIOCard.cs:108:        public override void ReadInputBit(IOData ioData, out bool onoff) {
ShareLibraries\mtd-share-lib-iocontrol\IOCard\RealIOCard.cs:109:            onoff = GetBitOfByte(DIValue[ioData.Port], ioData.Bit);
ShareLibraries\mtd-share-lib-iocontrol\IOCard\VirtualIOCard.cs:53:        public override void ReadInputBit(IOData ioData, out bool onoff) {
ShareLibraries\mtd-share-lib-iocontrol\IOControl.cs:24:        protected IOData ioData;
ShareLibraries\mtd-share-lib-iocontrol\IOControl.cs:45:            ioData = ioTable.GetIOInfo ( ioName );
ShareLibraries\mtd-share-lib-iocontrol\IOControl.cs:46:            int cardIndex = Convert.ToInt32 ( ioData.CardIndex );
ShareLibraries\mtd-share-lib-iocontrol\IOControl.cs:64:                ioCard.ReadOutputBit(ioData.Port, ioData.Bit, out curState);
ShareLibraries\mtd-share-lib-iocontrol\IOControl.cs:65:                ioCard.WriteOuput ( ioData, state );
ShareLibraries\mtd-share-lib-iocontrol\IOControl.cs:71:                        ioCard.ReadOutputPort(ioData.Port, out portValue);
ShareLibraries\mtd-share-lib-iocontrol\IOControl.cs:72:                        DigitalTwinDoTcp.GetInstance().SendDoValue(ioData.CardIndex, ioData.Port, portValue);
ShareLibraries\mtd-share-lib-iocontrol\IOControl.cs:78:                            CardIndex = ioData.CardIndex,
ShareLibraries\mtd-share-lib-iocontrol\IOControl.cs:79:                            Port = ioData.Port,
ShareLibraries\mtd-share-lib-iocontrol\IOControl.cs:80:                            Bit = ioData.Bit,
ShareLibraries\mtd-share-lib-iocontrol\IOControl.cs:112:            bool updatedState = e.GetBit(ioData);
ShareLibraries\mtd-share-lib-iocontrol\IOControl.cs:124:                CardIndex = ioData.CardIndex,
ShareLibraries\mtd-share-lib-iocontrol\IOControl.cs:125:                Port = ioData.Port,
ShareLibraries\mtd-share-lib-iocontrol\IOControl.cs:126:                Bit = ioData.Bit,
ShareLibraries\mtd-share-lib-iocontrol\IOTable.cs:4: *              IOData GetIOInfo(string IOName)
ShareLibraries\mtd-share-lib-iocontrol\VirtualIO\VirtualDioForm.cs:46:            if(GetCardIndexInvoke() == e.IOData.CardIndex)
ShareLibraries\mtd-share-lib-iocontrol\VirtualIO\VirtualDioForm.cs:48:                UpdateDIState(GetBitIndexInDecimal(e.IOData), e.Value);
ShareLibraries\mtd-share-lib-iocontrol\VirtualIO\VirtualDioForm.cs:52:        private int GetBitIndexInDecimal(IOData ioData)
ShareLibraries\mtd-share-lib-iocontrol\VirtualIO\VirtualDioForm.cs:54:            return ioData.Port * 8 + ioData.Bit;
ShareLibraries\mtd-share-lib-iocontrol\VirtualIO\VirtualDioForm.cs:70:            foreach (KeyValuePair<string, IOData> ioContent in ioTable) {
ShareLibraries\mtd-share-lib-iocontrol\VirtualIO\VirtualDioForm.cs:71:                IOData ioData = ioContent.Value;
ShareLibraries\mtd-share-lib-iocontrol\VirtualIO\VirtualDioForm.cs:72:                if (ioData.CardIndex == cardNo) {
ShareLibraries\mtd-share-lib-iocontrol\VirtualIO\VirtualDioForm.cs:73:                    int idx = ioData.Bit + ioData.Port * 8;
ShareLibraries\mtd-share-lib-iocontrol\VirtualIO\VirtualDioForm.cs:74:                    if (ioData.IO == "I") {
ShareLibraries\mtd-share-lib-iocontrol\VirtualIO\VirtualDioModel.cs:26:        public IOData IOData;
ShareLibraries\mtd-share-lib-iocontrol\VirtualIO\VirtualDioModel.cs:28:        public DIUpateEventArgs(IOData ioData, bool value)
ShareLibraries\mtd-share-lib-iocontrol\VirtualIO\VirtualDioModel.cs:30:            IOData = ioData;
ShareLibraries\mtd-share-lib-iocontrol\VirtualIO\VirtualDioModel.cs:49:        private void OnDIStateUpdate(IOData ioData, bool state)
ShareLibraries\mtd-share-lib-iocontrol\VirtualIO\VirtualDioModel.cs:51:            DIStateUpdate(this, new DIUpateEventArgs(ioData, state));
ShareLibraries\mtd-share-lib-iocontrol\VirtualIO\VirtualDioModel.cs:66:                IOData data = ioTable.GetIOInfo(name);
ShareLibraries\mtd-share-lib-iocontrol\VirtualIO\VirtualDioModel.cs:228:            OnDIStateUpdate(new IOData(CardNum, "I", (byte)port, bitIdx, ""), GetCardDi(CardNum, index));
ShareLibraries\mtd-share-lib-iocontrol\VirtualIO\VirtualPresenter.cs:17:        private void OnDIStateUpdate(IOData ioData, bool state)
ShareLibraries\mtd-share-lib-iocontrol\VirtualIO\VirtualPresenter.cs:19:            DIStateUpdate(this, new DIUpateEventArgs(ioData, state));
ShareLibraries\mtd-share-lib-iocontrol\VirtualIO\VirtualPresenter.cs:38:            OnDIStateUpdate(e.IOData, e.Value);
ShareLibraries\mtd-share-lib-mtdcomponent\Conveyor.cs:45:            IODataInit();
ShareLibraries\mtd-share-lib-mtdcomponent\Conveyor.cs:54:            IODataInit();
ShareLibraries\mtd-share-lib-mtdcomponent\Conveyor.cs:75:        private bool IODataInit() {
ShareLibraries\mtd-share-lib-mtdcomponent\FailRegion.cs:93:            IODataInit ();
ShareLibraries\mtd-share-lib-mtdcomponent\FailRegion.cs:96:        private bool IODataInit() {
ShareLibraries\mtd-share-lib-mtdcomponent\IO_Component.cs:119:            IOData ioData = ioCardCollection.GetIOTable().GetIOInfo(name);
ShareLibraries\mtd-share-lib-mtdcomponent\IO_Component.cs:121:            if (ioData.LinkType == IOTable.LINK_INPUTLB)
ShareLibraries\mtd-share-lib-mtdcomponent\IO_Component.cs:127:                if (!InputLabels.ContainsKey(ioData.LinkType + name))
ShareLibraries\mtd-share-lib-mtdcomponent\IO_Component.cs:129:                    MessageBox.Show("UI?恍銝剜銝撠??迂: " + ioData.LinkType + name, "Error", MessageBoxButtons.OK, MessageBoxIcon.Error,
```

請問哪邊有關於`IOData`的定義?我沒有看到，你是否可以幫我生成一個?