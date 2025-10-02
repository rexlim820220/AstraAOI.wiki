我在加入這些修改後，出現了以下的錯誤:「包含 'Compile' 個重複的項目。根據預設，.NET SDK 會包含來自您專案目錄的 'Compile' 個項目。您可以從專案檔移除這些項目，或若想要在專案檔中明確地納入這些項目，也可以將 'EnableDefaultCompileItems' 屬性設定為 'false'。如需詳細資訊，請參閱 https://aka.ms/sdkimplicititems。重複的項目為: 'TestCsharpMotion\ArmController.cs'; 'TestCsharpMotion\Assem_Form.cs'; 'TestCsharpMotion\IOManager.cs'; 'TestCsharpMotion\Program.cs'; 'TestCsharpMotion\SensorManager.cs'; 'TestCsharpMotion\StateMachine.cs'」

然後MSVS顯示在`C:\Program Files\dotnet\sdk\5.0.408\Sdks\Microsoft.NET.Sdk\targets\Microsoft.NET.Sdk.DefaultItems.Shared.target`裡面。為什麼會這樣?
