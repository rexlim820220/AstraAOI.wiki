```
PS D:\astra_aoi\AstraAOI> dotnet run
D:\astra_aoi\AstraAOI\UI\MainForm.cs(22,26): warning CS8622: 'void MainForm.MainForm_Load(object sender, EventArgs e)'
的 'sender' 參數類型中，參考型別是否可為 Null 的情況，與目標委派 'EventHandler' 不相符 (可能的原因是屬性可為 Null)。 [D:\astra_aoi\AstraAOI\AstraAOI.csproj]
D:\astra_aoi\AstraAOI\UI\MainForm.cs(23,32): warning CS8622: 'void MainForm.MainForm_FormClosed(object sender, FormClosedEventArgs e)' 的 'sender' 參數類型中，參考型別是否可為 Null 的情況，與目標委派 'FormClosedEventHandler' 不相符 (可能的 原因是屬性可為 Null)。 [D:\astra_aoi\AstraAOI\AstraAOI.csproj]
D:\astra_aoi\AstraAOI\UI\MainForm.cs(24,30): warning CS8622: 'void MainForm.BtnGrab_Click(object sender, EventArgs e)'  的 'sender' 參數類型中，參考型別是否可為 Null 的情況，與目標委派 'EventHandler' 不相符 (可能的原因是屬性可為 Null)。 [D:\astra_aoi\AstraAOI\AstraAOI.csproj]
```