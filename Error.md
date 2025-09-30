現在，我們針對`SharedLibraries`的重構已經開始有一點小小的突破了。我想稍微把焦點拉回給主程式這邊。你還記得在我們原先專案的架構中，有一個`D:\TestCsharpMotion\TestCsharpMotion\IOManager.cs`，它目前的內容為:

```
using IoControl;
using System.Collections.Generic;

namespace TestCSharpMotion
{
    public class IOManager
    {
        public Dictionary<string, InputControl> DigitialInputCollection { get; }
        public IOManager(string csvPath)
        {

        }
    }
}
```

貧瘠的可憐，你說，不是嗎?
尷尬的是，我有點忘記這個腳本的功能是什麼了。請你回想我們一開始的目標，幫我完整並實例化它。