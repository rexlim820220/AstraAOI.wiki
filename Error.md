謝謝你幫我生成類別`IOData`的引用，但是，`IOCard`的建構子參數，需要傳入一個用類別`CardType`宣告的變數。該類別相關的引用如下:
```

PS D:\AXM25組裝機> findstr /s /i /n "CardType" *.cs
AXM_AssemMachine0923_1\ShareLibraries\mtd-share-lib-iocontrol\IOCard\IOCard.cs:42:        protected CardType cardType;
AXM_AssemMachine0923_1\ShareLibraries\mtd-share-lib-iocontrol\IOCard\IOCard.cs:123:        public IOCard(CardType cardType, int cardIndex) {
AXM_AssemMachine0923_1\ShareLibraries\mtd-share-lib-iocontrol\IOCard\IOCard.cs:125:            this.cardType = cardType;
AXM_AssemMachine0923_1\ShareLibraries\mtd-share-lib-iocontrol\IOCard\IOCard.cs:136:            bool result = InitialIO(cardType);
AXM_AssemMachine0923_1\ShareLibraries\mtd-share-lib-iocontrol\IOCard\IOCard.cs:164:        protected abstract bool InitialIO(CardType cardType);
AXM_AssemMachine0923_1\ShareLibraries\mtd-share-lib-iocontrol\IOCard\IOCard_EtherCAT.cs:28:        public IOCard_EtherCAT(CardType cardType, int cardIndex)
AXM_AssemMachine0923_1\ShareLibraries\mtd-share-lib-iocontrol\IOCard\IOCard_EtherCAT.cs:29:            : base(cardType, cardIndex)
AXM_AssemMachine0923_1\ShareLibraries\mtd-share-lib-iocontrol\IOCard\IOCard_EtherCAT.cs:143:        protected override bool InitialIO(CardType cardType)
AXM_AssemMachine0923_1\ShareLibraries\mtd-share-lib-iocontrol\IOCard\IOCard_EtherCAT.cs:148:                switch (cardType)
AXM_AssemMachine0923_1\ShareLibraries\mtd-share-lib-iocontrol\IOCard\IOCard_EtherCAT.cs:150:                    case CardType.AMAX_4856:
AXM_AssemMachine0923_1\ShareLibraries\mtd-share-lib-iocontrol\IOCard\RealIOCard.cs:17:        public RealIOCard(CardType cardType, int cardIndex) : base(cardType, cardIndex) { }
AXM_AssemMachine0923_1\ShareLibraries\mtd-share-lib-iocontrol\IOCard\RealIOCard.cs:51:        protected override bool InitialIO(CardType cardType) {
AXM_AssemMachine0923_1\ShareLibraries\mtd-share-lib-iocontrol\IOCard\RealIOCard.cs:54:                bool isEightPortsCardType = ((cardType == CardType.PCI1754_64DI) || (cardType== CardType.PCI1758U_128DIO));
AXM_AssemMachine0923_1\ShareLibraries\mtd-share-lib-iocontrol\IOCard\RealIOCard.cs:55:                portNumDI = isEightPortsCardType ? 8 : 4;
AXM_AssemMachine0923_1\ShareLibraries\mtd-share-lib-iocontrol\IOCard\RealIOCard.cs:56:                switch (cardType) {
AXM_AssemMachine0923_1\ShareLibraries\mtd-share-lib-iocontrol\IOCard\RealIOCard.cs:57:                    case CardType.PCI1733_32DI:
AXM_AssemMachine0923_1\ShareLibraries\mtd-share-lib-iocontrol\IOCard\RealIOCard.cs:60:                    case CardType.PCI1754_64DI:
AXM_AssemMachine0923_1\ShareLibraries\mtd-share-lib-iocontrol\IOCard\RealIOCard.cs:63:                    case CardType.PCI1756_64DIO:
AXM_AssemMachine0923_1\ShareLibraries\mtd-share-lib-iocontrol\IOCard\RealIOCard.cs:66:                    case CardType.PCI1758U_128DIO:
AXM_AssemMachine0923_1\ShareLibraries\mtd-share-lib-iocontrol\IOCard\VirtualIOCard.cs:12:        public VirtualIOCard(CardType cardType, int cardIndex, VirtualDioForm virtualDio)
AXM_AssemMachine0923_1\ShareLibraries\mtd-share-lib-iocontrol\IOCard\VirtualIOCard.cs:13:            : base(cardType,cardIndex) {
AXM_AssemMachine0923_1\ShareLibraries\mtd-share-lib-iocontrol\IOCard\VirtualIOCard.cs:17:        protected override bool InitialIO(CardType cardType) {
AXM_AssemMachine0923_1\ShareLibraries\mtd-share-lib-iocontrol\IOCard\VirtualIOCard.cs:18:            switch (cardType) {
AXM_AssemMachine0923_1\ShareLibraries\mtd-share-lib-iocontrol\IOCard\VirtualIOCard.cs:19:                case CardType.PCI1733_32DI:
AXM_AssemMachine0923_1\ShareLibraries\mtd-share-lib-iocontrol\IOCard\VirtualIOCard.cs:20:                case CardType.PCI1756_64DIO:
AXM_AssemMachine0923_1\ShareLibraries\mtd-share-lib-iocontrol\IOCard\VirtualIOCard.cs:23:                case CardType.PCI1754_64DI:
AXM_AssemMachine0923_1\ShareLibraries\mtd-share-lib-iocontrol\IOCard\VirtualIOCard.cs:24:                case CardType.PCI1758U_128DIO:
AXM_AssemMachine0923_1\ShareLibraries\mtd-share-lib-iocontrol\IOCard\VirtualIOCard.cs:27:                case CardType.AMAX_4856:
AXM_AssemMachine0923_1\ShareLibraries\mtd-share-lib-iocontrol\IOCardCollection.cs:32:        public bool AddNewCard(CardType cardType, int cardIndex) {
AXM_AssemMachine0923_1\ShareLibraries\mtd-share-lib-iocontrol\IOCardCollection.cs:35:            if (cardType == CardType.AMAX_4856)
AXM_AssemMachine0923_1\ShareLibraries\mtd-share-lib-iocontrol\IOCardCollection.cs:36:                ioCard = new IOCard_EtherCAT(cardType, cardIndex);
AXM_AssemMachine0923_1\ShareLibraries\mtd-share-lib-iocontrol\IOCardCollection.cs:38:                ioCard = new RealIOCard(cardType, cardIndex);
AXM_AssemMachine0923_1\ShareLibraries\mtd-share-lib-iocontrol\IOCardCollection.cs:44:            IOCard ioCard = new VirtualIOCard(cardType, cardIndex, virtualForm);
AXM_AssemMachine0923_1\ShareLibraries\MtdLibrary.Data\Hradware\HardwareEnum.cs:20:    public enum CardType
AXM_AssemMachine0923_1\ShareLibraries\MtdLibrary.Data\Hradware\IOData.cs:15:        public CardType CardType;
AXM_AssemMachine0923_1\ShareLibraries\MtdLibrary.Data\Hradware\IOData.cs:19:                      CardType type = CardType.PCI1756_64DIO)
AXM_AssemMachine0923_1\ShareLibraries\MtdLibrary.Data\Hradware\IOData.cs:28:            CardType = type;
AXM_AssemMachine0923_1\ShareLibraries\MtdLibrary.Data\Hradware\IOData.cs:45:        public Dictionary<int, CardType> CardIdxToType;
AXM_AssemMachine0923_1\ShareLibraries\MtdLibrary.Data\Hradware\IOData.cs:67:                        //CardType
AXM_AssemMachine0923_1\ShareLibraries\MtdLibrary.Data\Hradware\IOData.cs:69:                            CardIdxToType = new Dictionary<int, CardType>();
AXM_AssemMachine0923_1\ShareLibraries\MtdLibrary.Data\Hradware\IOData.cs:71:                            CardIdxToType.Add(ioData.CardIndex, ioData.CardType);
AXM_AssemMachine0923_1\ShareLibraries\MtdLibrary.Data\Hradware\IOData.cs:73:                        if (ioData.CardType == CardType.AMAX_4856)
AXM_AssemMachine0923_1\ShareLibraries\MtdLibrary.Data\Hradware\IOData.cs:127:                CardType type = CardType.PCI1756_64DIO;
AXM_AssemMachine0923_1\ShareLibraries\MtdLibrary.Data\Hradware\Motor\MotionCardSetting.cs:6:        public MotionCardType CardType { get; set; }
AXM_AssemMachine0923_1\ShareLibraries\MtdLibrary.Data\Hradware\Motor\MotionCardSetting.cs:17:            CardType = MotionCardType.AdvantTech;
AXM_AssemMachine0923_1\ShareLibraries\MtdLibrary.Data\Hradware\Motor\MotorEnum.cs:3:    public enum MotionCardType
AXM_AssemMachine0923_1\ShareLibraries\MtdMotorControl\MotorFactory.cs:32:        private readonly MotionCardType advanTech = MotionCardType.AdvantTech;
AXM_AssemMachine0923_1\ShareLibraries\MtdMotorControl\MotorFactory.cs:86:                            CardType = advanTech,
AXM_AssemMachine0923_1\ShareLibraries\MtdMotorControl\MotorFactory.cs:155:                //if (enumObj.First().Value.Setting.CardType != motionCardSetting.CardType)
AXM_AssemMachine0923_1\ShareLibraries\MtdMotorControl\MotorFactory.cs:168:                        switch (motionCardSetting.CardType)
AXM_AssemMachine0923_1\ShareLibraries\MtdMotorControl\MotorFactory.cs:170:                            case MotionCardType.AdvantTech:
```

請問哪邊有關於`CardType`的定義?我沒有看到，你是否可以幫我生成一個?我一樣可以把這個定義放在`IOCard.cs`內嗎?