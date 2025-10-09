是這樣的，我把以下的腳本代碼改掉了:

```
namespace TY_AXM25_DOE
{
    class AXM25Machine : MtdEquipmentBase
    {
        private TY_AXM25Form mainForm = null;
-       private readonly string CONFIG_FILE_PATH = @"D:\TY_AXM25_DOE_Para\Para\config.ini";
+       private readonly string CONFIG_FILE_PATH = Path.Combine(
+           Path.GetDirectoryName(AppDomain.CurrentDomain.BaseDirectory),
+           @"Para\config.ini"
+       );
        // 我想要在這裡透過Console.WriteLine印出新的CONFIG_FILE_PATH的值，但報錯
    }
}
```

原本在改掉之前，程式是可以正常運行的。但是，在改掉之後，出現了以下的錯誤:

```
讀取config檔異常

System.IO.FileNotFoundException: 找不到檔案 'D:\新增資料夾\AXM2

實驗\AXM2實驗

\TY_AXM25_DOE\TY_AXM25_DOE\bin\Debug\ErrorTable.csv'。

檔案名稱: 'D:\新增資料夾\AXM2實驗\AXM2實驗

\TY_AXM25_DOE\TY_AXM25_DOE\bin\Debug\ErrorTable.csv'

在 System.IO.__Error.WinIOError(Int32 errorCode, String perhapsFullPath)

於 System.IO.FileStream.Init(String path, FileMode 模式, FileAccess 存取權, Int32 rights, Boolean useRights, FileShare share, Int32 bufferSize, FileOptions 選項, SECURITY_ATTRIBUTES secAttrs, String mleanPath, BooleanLString mlean, bostned

於 System.IO.FileStream..ctor(String path, FileMode 模式, FileAccess 存取, FileShare 共用, Int32 bufferSize, FileOptions 選項, String msgPath, Boolean bFromProxy, Boolean useLongPath, Boolean checkHost)

於 System.IO.StreamReader..ctor(String path, Encoding encoding, Boolean detectEncodingFromByteOrderMarks, Int32 bufferSize, Boolean checkHost)

於 System.IO.StreamReader..ctor(String path, Encoding encoding)

於MtdFramework.ErrTable..ctor(String TablePath) 於 D:\新增資料夾

\AXM2實驗\AXM2實驗

\TY_AXM25_DOE\共享庫\mtd-共享庫-mtdframework\錯誤

orHandle\ErrorTable.cs: 行39

於MtdFramework.ErrTable.SetErrTable(String TablePath)於D:\新增

資料夾\AXM2實驗\AXM2實驗

\TY_AXM25_DOE\共享庫\mtd-共享庫-mtdframework\錯誤

orHandle\ErrorTable.cs: 行 32

於MtdFramework.MtdEquipmentBase.Initial Equipment (MtdFormBase mtdFormBase) 於D:\新增資料夾\AXM2實驗\AXM2實驗

\TY_AXM25_DOE\共享庫\mtd-共享庫-mtd框架\Mt

dEquipmentBase.cs: 行 117
```

我想要在下一行透過Console.WriteLine印出新的CONFIG_FILE_PATH的值，但報錯:

```
目前內容中沒有名稱 'Console.WriteLine'。
```

要比較兩者的值，我有什麼更好的方法呢?