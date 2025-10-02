我在用新的第三方C#開發套件-SharedLibraries取代舊的SharedLibraries時，遇到了以下「命名空間不一致」的問題:
```
嚴重性	程式碼	說明	專案	檔案	行	隱藏項目狀態
錯誤	CS0246	找不到類型或命名空間名稱 'VirtualIOCard' (是否遺漏了 using 指示詞或組件參考?)	TestCsharpMotion	D:\TestCsharpMotion\TestCsharpMotion\Program.cs	15	作用中
錯誤	CS0246	找不到類型或命名空間名稱 'SharedLibraries' (是否遺漏了 using 指示詞或組件參考?)	TestCsharpMotion	D:\TestCsharpMotion\TestCsharpMotion\Program.cs	3	作用中
錯誤	CS0246	找不到類型或命名空間名稱 'IIOCard' (是否遺漏了 using 指示詞或組件參考?)	TestCsharpMotion	D:\TestCsharpMotion\TestCsharpMotion\IOManager.cs	11	作用中
錯誤	CS0246	找不到類型或命名空間名稱 'IIOCard' (是否遺漏了 using 指示詞或組件參考?)	TestCsharpMotion	D:\TestCsharpMotion\TestCsharpMotion\IOManager.cs	18	作用中
錯誤	CS0246	找不到類型或命名空間名稱 'IIOCard' (是否遺漏了 using 指示詞或組件參考?)	TestCsharpMotion	D:\TestCsharpMotion\TestCsharpMotion\IOManager.cs	37	作用中
錯誤	CS0246	找不到類型或命名空間名稱 'IIOCard' (是否遺漏了 using 指示詞或組件參考?)	TestCsharpMotion	D:\TestCsharpMotion\TestCsharpMotion\IOManager.cs	44	作用中
錯誤	CS0246	找不到類型或命名空間名稱 'IIOCard' (是否遺漏了 using 指示詞或組件參考?)	TestCsharpMotion	D:\TestCsharpMotion\TestCsharpMotion\IOManager.cs	68	作用中
錯誤	CS0246	找不到類型或命名空間名稱 'IIOCard' (是否遺漏了 using 指示詞或組件參考?)	TestCsharpMotion	D:\TestCsharpMotion\TestCsharpMotion\IOManager.cs	72	作用中
錯誤	CS0246	找不到類型或命名空間名稱 'IIOCard' (是否遺漏了 using 指示詞或組件參考?)	TestCsharpMotion	D:\TestCsharpMotion\TestCsharpMotion\IOManager.cs	124	作用中
錯誤	CS0246	找不到類型或命名空間名稱 'ErrorCode' (是否遺漏了 using 指示詞或組件參考?)	TestCsharpMotion	D:\TestCsharpMotion\TestCsharpMotion\IOManager.cs	54	作用中
錯誤	CS0246	找不到類型或命名空間名稱 'ErrorCode' (是否遺漏了 using 指示詞或組件參考?)	TestCsharpMotion	D:\TestCsharpMotion\TestCsharpMotion\IOManager.cs	117	作用中
```
我透過關鍵字搜尋的結果，顯示新的命名空間可能存在定義的檔名如下:
```
PS D:\TestCsharpMotion\SharedLibraries> findstr /s /i /n "IOCard" *.cs *.csproj
mtd-share-lib-iocontrol\IOCard\DigitalTwinDiServer.cs:90:        internal void AddIoCard(int cardIndex)
mtd-share-lib-iocontrol\IOCard\IOCard.cs:15:    public class IOCardUpdatedEventArgument : EventArgs {
mtd-share-lib-iocontrol\IOCard\IOCard.cs:17:        public IOCardUpdatedEventArgument(byte[] diValue) {
mtd-share-lib-iocontrol\IOCard\IOCard.cs:28:    public class IOCardErrorEventArgument : EventArgs {
mtd-share-lib-iocontrol\IOCard\IOCard.cs:31:        public IOCardErrorEventArgument(int cardIndex, ErrorCode errorCode) {
mtd-share-lib-iocontrol\IOCard\IOCard.cs:36:    public abstract class IOCard {
mtd-share-lib-iocontrol\IOCard\IOCard.cs:47:        public EventHandler<IOCardUpdatedEventArgument> IOCardUpdated;
mtd-share-lib-iocontrol\IOCard\IOCard.cs:48:        public EventHandler<IOCardErrorEventArgument> IOCardGotError;
mtd-share-lib-iocontrol\IOCard\IOCard.cs:66:            OnIOCardUpdate(DIValue);
mtd-share-lib-iocontrol\IOCard\IOCard.cs:69:        protected void OnIOCardUpdate(byte[] diValue) {
mtd-share-lib-iocontrol\IOCard\IOCard.cs:70:            IOCardUpdated?.Invoke(this, new IOCardUpdatedEventArgument(diValue));
mtd-share-lib-iocontrol\IOCard\IOCard.cs:74:            IOCardGotError?.Invoke(this, new IOCardErrorEventArgument(cardIndex, errorCode));
mtd-share-lib-iocontrol\IOCard\IOCard.cs:123:        public IOCard(CardType cardType, int cardIndex) {
mtd-share-lib-iocontrol\IOCard\IOCard.cs:135:            DigitalTwinDiServer.GetInstance().AddIoCard(cardIndex);
mtd-share-lib-iocontrol\IOCard\IOCard_EtherCAT.cs:16:    public class IOCard_EtherCAT : IOCard
mtd-share-lib-iocontrol\IOCard\IOCard_EtherCAT.cs:28:        public IOCard_EtherCAT(CardType cardType, int cardIndex)
mtd-share-lib-iocontrol\IOCard\RealIOCard.cs:11:    public class RealIOCard:IOCard {
mtd-share-lib-iocontrol\IOCard\RealIOCard.cs:17:        public RealIOCard(CardType cardType, int cardIndex) : base(cardType, cardIndex) { }
mtd-share-lib-iocontrol\IOCard\VirtualIOCard.cs:9:    public class VirtualIOCard:IOCard {
mtd-share-lib-iocontrol\IOCard\VirtualIOCard.cs:12:        public VirtualIOCard(CardType cardType, int cardIndex, VirtualDioForm virtualDio)
mtd-share-lib-iocontrol\IOCardCollection.cs:11:    public class IOCardCollection : List<IOCard> {
mtd-share-lib-iocontrol\IOCardCollection.cs:15:        public EventHandler<IOCardErrorEventArgument> IOCardGotError;
mtd-share-lib-iocontrol\IOCardCollection.cs:17:        private void OnIOCardGotError(int cardIndex, ErrorCode errorCode) {
mtd-share-lib-iocontrol\IOCardCollection.cs:18:            if (IOCardGotError != null) {
mtd-share-lib-iocontrol\IOCardCollection.cs:19:                IOCardGotError(this, new IOCardErrorEventArgument(cardIndex, errorCode));
mtd-share-lib-iocontrol\IOCardCollection.cs:24:        /// The collection of IOCard, Read I/O Information from IOTable for determine the positions of pin.
mtd-share-lib-iocontrol\IOCardCollection.cs:27:        /// <param name="msgLog">The log for IOCard Error Recording</param>
mtd-share-lib-iocontrol\IOCardCollection.cs:28:        public IOCardCollection(string ioTablePath, int AMAX_StartPort = 0) {
mtd-share-lib-iocontrol\IOCardCollection.cs:34:            IOCard ioCard = null;
mtd-share-lib-iocontrol\IOCardCollection.cs:36:                ioCard = new IOCard_EtherCAT(cardType, cardIndex);
mtd-share-lib-iocontrol\IOCardCollection.cs:38:                ioCard = new RealIOCard(cardType, cardIndex);
mtd-share-lib-iocontrol\IOCardCollection.cs:44:            IOCard ioCard = new VirtualIOCard(cardType, cardIndex, virtualForm);
mtd-share-lib-iocontrol\IOCardCollection.cs:46:            if (ioCard.InitialSuccess) {
mtd-share-lib-iocontrol\IOCardCollection.cs:47:                Add(ioCard);
mtd-share-lib-iocontrol\IOCardCollection.cs:48:                ioCard.IOCardGotError += OneIOCardGotError;
mtd-share-lib-iocontrol\IOCardCollection.cs:50:            return ioCard.InitialSuccess;
mtd-share-lib-iocontrol\IOCardCollection.cs:53:        private void OneIOCardGotError(object sender, IOCardErrorEventArgument e) {
mtd-share-lib-iocontrol\IOCardCollection.cs:54:            OnIOCardGotError(e.CardIndex, e.ErrorCode);
mtd-share-lib-iocontrol\IOCardCollection.cs:57:        public IOCard GetIOCard(int index) {
mtd-share-lib-iocontrol\IOControl.cs:25:        protected IOCard ioCard;
mtd-share-lib-iocontrol\IOControl.cs:38:        /// Use the Ouput pin from IOCard in IOCardCollection, declare the name of IO for determine which pin will be used
mtd-share-lib-iocontrol\IOControl.cs:40:        /// <param name="ioCardCollection">The collection of IOCard</param>
mtd-share-lib-iocontrol\IOControl.cs:42:        public IOControl( IOCardCollection ioCardCollection, string ioName ) {
mtd-share-lib-iocontrol\IOControl.cs:44:            ioTable = ioCardCollection.GetIOTable ();
mtd-share-lib-iocontrol\IOControl.cs:47:            ioCard = ioCardCollection.GetIOCard ( cardIndex );
mtd-share-lib-iocontrol\IOControl.cs:53:        public OutputControl( IOCardCollection ioCardCollection, string ioName )
mtd-share-lib-iocontrol\IOControl.cs:54:            : base ( ioCardCollection, ioName ) {
mtd-share-lib-iocontrol\IOControl.cs:64:                ioCard.ReadOutputBit(ioData.Port, ioData.Bit, out curState);
mtd-share-lib-iocontrol\IOControl.cs:65:                ioCard.WriteOuput ( ioData, state );
mtd-share-lib-iocontrol\IOControl.cs:71:                        ioCard.ReadOutputPort(ioData.Port, out portValue);
mtd-share-lib-iocontrol\IOControl.cs:99:        public InputControl( IOCardCollection ioCardCollection, string ioName )
mtd-share-lib-iocontrol\IOControl.cs:100:            : base ( ioCardCollection, ioName ) {
mtd-share-lib-iocontrol\IOControl.cs:101:            ioCard.IOCardUpdated += IOCardUpdated;
mtd-share-lib-iocontrol\IOControl.cs:111:        private void IOCardUpdated(object sender, IOCardUpdatedEventArgument e) {
mtd-share-lib-iocontrol\IoControl.csproj:132:    <Compile Include="IOCard\DigitalTwinDiServer.cs" />
mtd-share-lib-iocontrol\IoControl.csproj:133:    <Compile Include="IOCard\IOCard.cs" />
mtd-share-lib-iocontrol\IoControl.csproj:134:    <Compile Include="IOCard\IOCard_EtherCAT.cs" />
mtd-share-lib-iocontrol\IoControl.csproj:135:    <Compile Include="IOCard\RealIOCard.cs" />
mtd-share-lib-iocontrol\IoControl.csproj:136:    <Compile Include="IOCardCollection.cs" />
mtd-share-lib-iocontrol\IoControl.csproj:159:    <Compile Include="IOCard\VirtualIOCard.cs" />
mtd-share-lib-iocontrol\IOTable.cs:3: * Function:    string GetIOCardName(),
mtd-share-lib-mtdcomponent\Conveyor.cs:24:        private IOCardCollection ioCardCollection;
mtd-share-lib-mtdcomponent\Conveyor.cs:40:        public Conveyor(IOCardCollection ioCardCollection, MessageLog msgLog) {
mtd-share-lib-mtdcomponent\Conveyor.cs:41:            this.ioCardCollection = ioCardCollection;
mtd-share-lib-mtdcomponent\Conveyor.cs:48:        public Conveyor(IOCardCollection ioCardCollection, MessageLog msgLog, bool hasFailRegion) {
mtd-share-lib-mtdcomponent\Conveyor.cs:49:            this.ioCardCollection = ioCardCollection;
mtd-share-lib-mtdcomponent\Conveyor.cs:77:                connectIn = new InputControl(ioCardCollection, "ConveyorConnectIn");
mtd-share-lib-mtdcomponent\Conveyor.cs:78:                workHandshakeIn = new InputControl(ioCardCollection, "ConveyorWorkHandshakeIn");
mtd-share-lib-mtdcomponent\Conveyor.cs:79:                errorIn = new InputControl(ioCardCollection, "ConveyorErrorIn");
mtd-share-lib-mtdcomponent\Conveyor.cs:80:                workDetectDutSensor = new InputControl(ioCardCollection, "ConveyorWorkDetectDutSensor");
mtd-share-lib-mtdcomponent\Conveyor.cs:82:                connectOut = new OutputControl(ioCardCollection, "ConveyorConnectOut");
mtd-share-lib-mtdcomponent\Conveyor.cs:83:                workHandshakeOut = new OutputControl(ioCardCollection, "ConveyorWorkHandshakeOut");
mtd-share-lib-mtdcomponent\Conveyor.cs:84:                errorOut = new OutputControl(ioCardCollection, "ConveyorErrorOut");
mtd-share-lib-mtdcomponent\Conveyor.cs:87:                    failHandshakeIn = new InputControl(ioCardCollection, "ConveyorFailHandshakeIn");
mtd-share-lib-mtdcomponent\Conveyor.cs:88:                    failDetectDutSensor = new InputControl(ioCardCollection, "ConveyorFailDetectDutSensor");
mtd-share-lib-mtdcomponent\Conveyor.cs:89:                    failHandshakeOut = new OutputControl(ioCardCollection, "ConveyorFailHandshakeOut");
mtd-share-lib-mtdcomponent\Cylinder\CylinderFactory.cs:10:        public static Cylinder CreateCylinder(IOCardCollection ioCardCollection, string CylinderName)
mtd-share-lib-mtdcomponent\Cylinder\CylinderFactory.cs:13:                return Create2In1OutCylinder(ioCardCollection, CylinderName);
mtd-share-lib-mtdcomponent\Cylinder\CylinderFactory.cs:15:                return Create2In2OutCylinder(ioCardCollection, CylinderName);
mtd-share-lib-mtdcomponent\Cylinder\CylinderFactory.cs:17:                return Create4In2OutCylinder(ioCardCollection, CylinderName);
mtd-share-lib-mtdcomponent\Cylinder\CylinderFactory.cs:22:        public static Cylinder Create2In1OutCylinder(IOCardCollection ioCardCollection, string CylinderName)
mtd-share-lib-mtdcomponent\Cylinder\CylinderFactory.cs:24:            InputControl inSensor = new InputControl(ioCardCollection, CylinderName+"_In");
mtd-share-lib-mtdcomponent\Cylinder\CylinderFactory.cs:25:            InputControl outSensor = new InputControl(ioCardCollection, CylinderName + "_Out");
mtd-share-lib-mtdcomponent\Cylinder\CylinderFactory.cs:26:            OutputControl outActuator = new OutputControl(ioCardCollection, CylinderName + "_SetOut");
mtd-share-lib-mtdcomponent\Cylinder\CylinderFactory.cs:29:        public static Cylinder Create2In2OutCylinder(IOCardCollection ioCardCollection, string CylinderName)
mtd-share-lib-mtdcomponent\Cylinder\CylinderFactory.cs:31:            InputControl inSensor = new InputControl(ioCardCollection, CylinderName + "_In");
mtd-share-lib-mtdcomponent\Cylinder\CylinderFactory.cs:32:            InputControl outSensor = new InputControl(ioCardCollection, CylinderName + "_Out");
mtd-share-lib-mtdcomponent\Cylinder\CylinderFactory.cs:33:            OutputControl inActuator = new OutputControl(ioCardCollection, CylinderName + "_SetIn");
mtd-share-lib-mtdcomponent\Cylinder\CylinderFactory.cs:34:            OutputControl outActuator = new OutputControl(ioCardCollection, CylinderName + "_SetOut");
mtd-share-lib-mtdcomponent\Cylinder\CylinderFactory.cs:37:        public static Cylinder Create4In2OutCylinder(IOCardCollection ioCardCollection, string CylinderName) {
mtd-share-lib-mtdcomponent\Cylinder\CylinderFactory.cs:38:            InputControl inSensor1 = new InputControl(ioCardCollection, CylinderName + "_In1");
mtd-share-lib-mtdcomponent\Cylinder\CylinderFactory.cs:39:            InputControl outSensor1 = new InputControl(ioCardCollection, CylinderName + "_Out1");
mtd-share-lib-mtdcomponent\Cylinder\CylinderFactory.cs:40:            InputControl inSensor2 = new InputControl(ioCardCollection, CylinderName + "_In2");
mtd-share-lib-mtdcomponent\Cylinder\CylinderFactory.cs:41:            InputControl outSensor2 = new InputControl(ioCardCollection, CylinderName + "_Out2");
mtd-share-lib-mtdcomponent\Cylinder\CylinderFactory.cs:42:            OutputControl inActuator = new OutputControl(ioCardCollection, CylinderName + "_SetIn");
mtd-share-lib-mtdcomponent\Cylinder\CylinderFactory.cs:43:            OutputControl outActuator = new OutputControl(ioCardCollection, CylinderName + "_SetOut");
mtd-share-lib-mtdcomponent\FailRegion.cs:44:        private IOCardCollection ioCardCollection = null;
mtd-share-lib-mtdcomponent\FailRegion.cs:79:        public FailRegion( IOCardCollection ioCardCollection, MotionCard motionCard, MessageLog msgLog, ref ColorLightCounter colorLightCounter ) {
mtd-share-lib-mtdcomponent\FailRegion.cs:80:            this.ioCardCollection = ioCardCollection;
mtd-share-lib-mtdcomponent\FailRegion.cs:98:                horizontalInSensor = new InputControl ( ioCardCollection, "FailHorizontalCylinderInSensor" );
mtd-share-lib-mtdcomponent\FailRegion.cs:99:                horizontalOutSensor = new InputControl ( ioCardCollection, "FailHorizontalCylinderOutSensor" );
mtd-share-lib-mtdcomponent\FailRegion.cs:100:                verticalUpSensor = new InputControl ( ioCardCollection, "FailVerticalCylinderInSensor" );
mtd-share-lib-mtdcomponent\FailRegion.cs:101:                verticalDownSensor = new InputControl ( ioCardCollection, "FailVerticalCylinderOutSensor" );
mtd-share-lib-mtdcomponent\FailRegion.cs:102:                pickerInSensor = new InputControl ( ioCardCollection, "FailPickerCylinderInSensor" );
mtd-share-lib-mtdcomponent\FailRegion.cs:103:                pickerOutSensor = new InputControl ( ioCardCollection, "FailPickerCylinderOutSensor" );
mtd-share-lib-mtdcomponent\FailRegion.cs:104:                detectDutInSensor = new InputControl ( ioCardCollection, "FailConveyorDetectDutInSensor" );
mtd-share-lib-mtdcomponent\FailRegion.cs:105:                detectDutOutSensor = new InputControl ( ioCardCollection, "FailConveyorDetectDutOutSensor" );
mtd-share-lib-mtdcomponent\FailRegion.cs:107:                //horizontalCylinderIn = new OutputControl(ioCardCollection, "FailHorizontalCylinderIn");
mtd-share-lib-mtdcomponent\FailRegion.cs:108:                horizontalCylinderOut = new OutputControl ( ioCardCollection, "FailHorizontalCylinderOut" );
mtd-share-lib-mtdcomponent\FailRegion.cs:109:                //verticalCylinderIn = new OutputControl(ioCardCollection, "FailVerticalCylinderIn");
mtd-share-lib-mtdcomponent\FailRegion.cs:110:                verticalCylinderOut = new OutputControl ( ioCardCollection, "FailVerticalCylinderOut" );
mtd-share-lib-mtdcomponent\FailRegion.cs:111:                //pickerCylinderIn = new OutputControl(ioCardCollection, "FailPickerCylinderIn");
mtd-share-lib-mtdcomponent\FailRegion.cs:112:                pickerCylinderOut = new OutputControl ( ioCardCollection, "FailPickerCylinderOut" );
mtd-share-lib-mtdcomponent\IO_Component.cs:30:        private IOCardCollection ioCardCollection = null;
mtd-share-lib-mtdcomponent\IO_Component.cs:76:            ioCardCollection = new IOCardCollection(ioTablePath);
mtd-share-lib-mtdcomponent\IO_Component.cs:119:            IOData ioData = ioCardCollection.GetIOTable().GetIOInfo(name);
mtd-share-lib-mtdcomponent\IO_Component.cs:126:                DigitalInputCollection.Add(name, new InputControl(ioCardCollection, name));
mtd-share-lib-mtdcomponent\IO_Component.cs:141:                DigitalInputCollection.Add(name, new InputControl(ioCardCollection, name));
mtd-share-lib-mtdcomponent\IO_Component.cs:152:            IOData ioData = ioCardCollection.GetIOTable().GetIOInfo(ioName);
mtd-share-lib-mtdcomponent\IO_Component.cs:158:                DigitalOutputCollection.Add(ioName, new OutputControl(ioCardCollection, ioName));
mtd-share-lib-mtdcomponent\IO_Component.cs:173:                DigitalOutputCollection.Add(ioName, new OutputControl(ioCardCollection, ioName));
mtd-share-lib-mtdcomponent\IO_Component.cs:188:                DigitalOutputCollection.Add(ioName, new OutputControl(ioCardCollection, ioName));
mtd-share-lib-mtdcomponent\IO_Component.cs:199:            IOData ioData = ioCardCollection.GetIOTable().GetIOInfo(ioName);
mtd-share-lib-mtdcomponent\IO_Component.cs:205:                PressureSensorCollection.Add(pressureSensorName, PressureSensorFactory.CreatePressureSensor(ioCardCollection, pressureSensorName));
mtd-share-lib-mtdcomponent\IO_Component.cs:220:                PressureSensorCollection.Add(pressureSensorName, PressureSensorFactory.CreatePressureSensor(ioCardCollection, pressureSensorName));
mtd-share-lib-mtdcomponent\IO_Component.cs:231:            IOData ioData = ioCardCollection.GetIOTable().GetIOInfo(ioName);
mtd-share-lib-mtdcomponent\IO_Component.cs:237:                CylinderCollection.Add(cylinderName, CylinderFactory.CreateCylinder(ioCardCollection, cylinderName));
mtd-share-lib-mtdcomponent\IO_Component.cs:252:                CylinderCollection.Add(cylinderName, CylinderFactory.CreateCylinder(ioCardCollection, cylinderName));
mtd-share-lib-mtdcomponent\IO_Component.cs:264:            IOData ioData = ioCardCollection.GetIOTable().GetIOInfo(ioName);
mtd-share-lib-mtdcomponent\IO_Component.cs:270:                NozzleCollection.Add(nozzleName, NozzleFactory.CreateNozzle(ioCardCollection, nozzleName));
mtd-share-lib-mtdcomponent\IO_Component.cs:285:                NozzleCollection.Add(nozzleName, NozzleFactory.CreateNozzle(ioCardCollection, nozzleName));
mtd-share-lib-mtdcomponent\IO_Component.cs:306:                foreach (string name in ioCardCollection.GetIOTable().Keys)
mtd-share-lib-mtdcomponent\IO_Component.cs:322:                        IOData ioData = ioCardCollection.GetIOTable().GetIOInfo(name);
mtd-share-lib-mtdcomponent\IO_Component.cs:366:                IOTable table = ioCardCollection.GetIOTable();
mtd-share-lib-mtdcomponent\IO_Component.cs:422:            for (int i = 0; i < ioCardCollection.GetIOTable().CardNum; i++)
mtd-share-lib-mtdcomponent\IO_Component.cs:424:                initialSuccess &= ioCardCollection.AddNewCard(ioCardCollection.GetIOTable().CardIdxToType[i], i);
mtd-share-lib-mtdcomponent\Nozzle\NozzleFactory.cs:12:        public static Nozzle CreateNozzle(IOCardCollection ioCardCollection, string NozzleName)
mtd-share-lib-mtdcomponent\Nozzle\NozzleFactory.cs:15:                return CreateNozzle2In2Out(ioCardCollection, NozzleName);
mtd-share-lib-mtdcomponent\Nozzle\NozzleFactory.cs:17:                return CreateNozzle2In4Out(ioCardCollection, NozzleName);
mtd-share-lib-mtdcomponent\Nozzle\NozzleFactory.cs:22:        private static Nozzle CreateNozzle2In2Out(IOCardCollection ioCardCollection, string nozzleName)
mtd-share-lib-mtdcomponent\Nozzle\NozzleFactory.cs:24:            PressureSensor pressureSensor = PressureSensorFactory.CreatePressureSensor(ioCardCollection, nozzleName);
mtd-share-lib-mtdcomponent\Nozzle\NozzleFactory.cs:25:            OutputControl doVacuumOn = new OutputControl(ioCardCollection, nozzleName + "_Vacuum");
mtd-share-lib-mtdcomponent\Nozzle\NozzleFactory.cs:26:            OutputControl doVacuumBreak = new OutputControl(ioCardCollection, nozzleName + "_BreakVacuum");
mtd-share-lib-mtdcomponent\Nozzle\NozzleFactory.cs:30:        private static Nozzle CreateNozzle1In2Out(IOCardCollection ioCardCollection, string nozzleName)
mtd-share-lib-mtdcomponent\Nozzle\NozzleFactory.cs:32:            PressureSensor pressureSensor = PressureSensorFactory.CreatePressureSensor(ioCardCollection, nozzleName);
mtd-share-lib-mtdcomponent\Nozzle\NozzleFactory.cs:33:            OutputControl doVacuumOn = new OutputControl(ioCardCollection, nozzleName + "_Vacuum");
mtd-share-lib-mtdcomponent\Nozzle\NozzleFactory.cs:34:            OutputControl doVacuumBreak = new OutputControl(ioCardCollection, nozzleName + "_BreakVacuum");
mtd-share-lib-mtdcomponent\Nozzle\NozzleFactory.cs:38:        private static Nozzle CreateNozzle2In4Out(IOCardCollection ioCardCollection, string nozzleName)
mtd-share-lib-mtdcomponent\Nozzle\NozzleFactory.cs:40:            PressureSensor pressureSensor = PressureSensorFactory.CreatePressureSensor(ioCardCollection, nozzleName);
mtd-share-lib-mtdcomponent\Nozzle\NozzleFactory.cs:41:            OutputControl doVacuumOn_In = new OutputControl(ioCardCollection, nozzleName + "_VacuumIn");
mtd-share-lib-mtdcomponent\Nozzle\NozzleFactory.cs:42:            OutputControl doVacuumOn_Out = new OutputControl(ioCardCollection, nozzleName + "_VacuumOut");
mtd-share-lib-mtdcomponent\Nozzle\NozzleFactory.cs:43:            OutputControl doVacuumBreak_In = new OutputControl(ioCardCollection, nozzleName + "_BreakVacuumIn");
mtd-share-lib-mtdcomponent\Nozzle\NozzleFactory.cs:44:            OutputControl doVacuumBreak_Out = new OutputControl(ioCardCollection, nozzleName + "_BreakVacuumOut");
mtd-share-lib-mtdcomponent\PressureSensor\PressureSensorFactory.cs:10:        public static PressureSensor CreatePressureSensor(IOCardCollection ioCardCollection, string pressureSensorName)
mtd-share-lib-mtdcomponent\PressureSensor\PressureSensorFactory.cs:13:                return Create1InPressureSensor(ioCardCollection, pressureSensorName);
mtd-share-lib-mtdcomponent\PressureSensor\PressureSensorFactory.cs:15:                return Create2InPressureSensor(ioCardCollection, pressureSensorName);
mtd-share-lib-mtdcomponent\PressureSensor\PressureSensorFactory.cs:17:                return Create4InPressureSensor(ioCardCollection, pressureSensorName);
mtd-share-lib-mtdcomponent\PressureSensor\PressureSensorFactory.cs:22:        private static PressureSensor Create1InPressureSensor(IOCardCollection ioCardCollection, string pressureSensorName)
mtd-share-lib-mtdcomponent\PressureSensor\PressureSensorFactory.cs:24:            InputControl dI_PressureArrive = new InputControl(ioCardCollection, pressureSensorName + "_Arrive");
mtd-share-lib-mtdcomponent\PressureSensor\PressureSensorFactory.cs:28:        private static PressureSensor Create2InPressureSensor(IOCardCollection ioCardCollection, string pressureSensorName)
mtd-share-lib-mtdcomponent\PressureSensor\PressureSensorFactory.cs:30:            InputControl dI_PressureArrive = new InputControl(ioCardCollection, pressureSensorName +"_Arrive");
mtd-share-lib-mtdcomponent\PressureSensor\PressureSensorFactory.cs:31:            InputControl dI_PressureWarn = new InputControl(ioCardCollection, pressureSensorName + "_Warn");
mtd-share-lib-mtdcomponent\PressureSensor\PressureSensorFactory.cs:34:        private static PressureSensor Create4InPressureSensor (IOCardCollection ioCardCollection, string pressureSensorName)
mtd-share-lib-mtdcomponent\PressureSensor\PressureSensorFactory.cs:36:            InputControl dI_PressureArrive_1 = new InputControl(ioCardCollection, pressureSensorName + "_Arrive1");
mtd-share-lib-mtdcomponent\PressureSensor\PressureSensorFactory.cs:37:            InputControl dI_PressureWarn_1 = new InputControl(ioCardCollection, pressureSensorName + "_Warn1");
mtd-share-lib-mtdcomponent\PressureSensor\PressureSensorFactory.cs:38:            InputControl dI_PressureArrive_2 = new InputControl(ioCardCollection, pressureSensorName + "_Arrive2");
mtd-share-lib-mtdcomponent\PressureSensor\PressureSensorFactory.cs:39:            InputControl dI_PressureWarn_2 = new InputControl(ioCardCollection, pressureSensorName + "_Warn2");
mtd-share-lib-mtdcomponent\RobotIO.cs:29:        public RobotIO(IOCardCollection ioCardCollection, MessageLog msgLog)
mtd-share-lib-mtdcomponent\RobotIO.cs:31:            DI_Ready = new InputControl(ioCardCollection, "Robot_Ready");
mtd-share-lib-mtdcomponent\RobotIO.cs:32:            DI_Running = new InputControl(ioCardCollection, "Robot_Running");
mtd-share-lib-mtdcomponent\RobotIO.cs:33:            DI_Paused = new InputControl(ioCardCollection, "Robot_Paused");
mtd-share-lib-mtdcomponent\RobotIO.cs:34:            DI_Error = new InputControl(ioCardCollection, "Robot_Error");
mtd-share-lib-mtdcomponent\RobotIO.cs:35:            DI_ESTP = new InputControl(ioCardCollection, "Robot_EmergencyStop");
mtd-share-lib-mtdcomponent\RobotIO.cs:37:            DO_Start = new OutputControl(ioCardCollection, "Robot_Start");
mtd-share-lib-mtdcomponent\RobotIO.cs:38:            DO_SelProg1 = new OutputControl(ioCardCollection, "Robot_SelProg1");
mtd-share-lib-mtdcomponent\RobotIO.cs:39:            DO_SelProg2 = new OutputControl(ioCardCollection, "Robot_SelProg2");
mtd-share-lib-mtdcomponent\RobotIO.cs:40:            DO_SelProg4 = new OutputControl(ioCardCollection, "Robot_SelProg4");
mtd-share-lib-mtdcomponent\RobotIO.cs:41:            DO_Stop = new OutputControl(ioCardCollection, "Robot_Stop");
mtd-share-lib-mtdcomponent\RobotIO.cs:42:            DO_Pause = new OutputControl(ioCardCollection, "Robot_Pause");
mtd-share-lib-mtdcomponent\RobotIO.cs:43:            DO_Continue = new OutputControl(ioCardCollection, "Robot_Continue");
mtd-share-lib-mtdcomponent\RobotIO.cs:44:            DO_Reset = new OutputControl(ioCardCollection, "Robot_Reset");
mtd-share-lib-mtdcomponent\SafetySensor.cs:11:        private IOCardCollection ioCardCollection;
mtd-share-lib-mtdcomponent\SafetySensor.cs:17:        public SafetySensor(IOCardCollection ioCardCollection, MessageLog msgLog) {
mtd-share-lib-mtdcomponent\SafetySensor.cs:18:            this.ioCardCollection = ioCardCollection;
mtd-share-lib-mtdcomponent\SafetySensor.cs:26:                emergencyStop = new InputControl(ioCardCollection, "EmergencyStop");
mtd-share-lib-mtdcomponent\SafetySensor.cs:27:                doorSensor = new InputControl(ioCardCollection, "DoorSensor");
```
但我一個一個找太費力了，請你幫我找出`IOCard`和`VirtualIOCard`這兩個命名空間要using什麼才能生效。