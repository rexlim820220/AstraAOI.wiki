```
[0KRunning with gitlab-runner 18.3.0 (9ba718cd)[0;m
[0K  on aoi 5K9shNZML, system ID: s_633e72b84e1f[0;m
section_start:1757402124:prepare_executor
[0K[0K[36;1mPreparing the "shell" executor[0;m[0;m
[0KUsing Shell (powershell) executor...[0;m
section_end:1757402124:prepare_executor
[0Ksection_start:1757402124:prepare_script
[0K[0K[36;1mPreparing environment[0;m[0;m
Running on P224000279-NB...
section_end:1757402124:prepare_script
[0Ksection_start:1757402124:get_sources
[0K[0K[36;1mGetting source from Git repository[0;m[0;m
[32;1mGitaly correlation ID: 01K4PNE5Z3H6PA8ZF6F8VRFHQQ[0;m
[32;1mFetching changes with git depth set to 20...[0;m
Reinitialized existing Git repository in C:/GitLab-Runner/builds/5K9shNZML/0/Pisces_Zhang/astra_aoi/.git/
[32;1mChecking out 82406b5a as detached HEAD (ref is main)...[0;m
Removing AstraAOI/obj/
git-lfs/3.7.0 (GitHub; windows amd64; go 1.24.4; git 92dddf56)

[32;1mSkipping Git submodules setup[0;m
section_end:1757402128:get_sources
[0Ksection_start:1757402128:step_script
[0K[0K[36;1mExecuting "step_script" stage of the job script[0;m[0;m
[32;1m$ echo "Building and packaging AstraAOI"[0;m
Building and packaging AstraAOI
[32;1m$ dotnet restore AstraAOI/AstraAOI.csproj[0;m
  正在判斷要還原的專案...
  已還原 C:\GitLab-Runner\builds\5K9shNZML\0\Pisces_Zhang\astra_aoi\AstraAOI\AstraAOI.csproj (311 毫秒 內)。
[32;1m$ dotnet build AstraAOI/AstraAOI.csproj --configuration Release[0;m
  正在判斷要還原的專案...
  所有專案都在最新狀態，可進行還原。
C:\GitLab-Runner\builds\5K9shNZML\0\Pisces_Zhang\astra_aoi\CameraControl\BaslerAdapter.cs(20,69): error CS0103: 名稱 'PixelFormat' 不存在於目前的內容中 [C:\GitLab-Runner\builds\5K9shNZML\0\Pisces_Zhang\astra_aoi\AstraAOI\AstraAOI.csproj]
C:\GitLab-Runner\builds\5K9shNZML\0\Pisces_Zhang\astra_aoi\CameraControl\BaslerAdapter.cs(17,22): warning CS8602: 可能 null 參考的取值 (dereference)。 [C:\GitLab-Runner\builds\5K9shNZML\0\Pisces_Zhang\astra_aoi\AstraAOI\AstraAOI.csproj]
C:\GitLab-Runner\builds\5K9shNZML\0\Pisces_Zhang\astra_aoi\CameraControl\BaslerAdapter.cs(27,9): warning CS8602: 可能 null 參考的取值 (dereference)。 [C:\GitLab-Runner\builds\5K9shNZML\0\Pisces_Zhang\astra_aoi\AstraAOI\AstraAOI.csproj]

建置失敗。

C:\GitLab-Runner\builds\5K9shNZML\0\Pisces_Zhang\astra_aoi\CameraControl\BaslerAdapter.cs(17,22): warning CS8602: 可能 null 參考的取值 (dereference)。 [C:\GitLab-Runner\builds\5K9shNZML\0\Pisces_Zhang\astra_aoi\AstraAOI\AstraAOI.csproj]
C:\GitLab-Runner\builds\5K9shNZML\0\Pisces_Zhang\astra_aoi\CameraControl\BaslerAdapter.cs(27,9): warning CS8602: 可能 null 參考的取值 (dereference)。 [C:\GitLab-Runner\builds\5K9shNZML\0\Pisces_Zhang\astra_aoi\AstraAOI\AstraAOI.csproj]
C:\GitLab-Runner\builds\5K9shNZML\0\Pisces_Zhang\astra_aoi\CameraControl\BaslerAdapter.cs(20,69): error CS0103: 名稱 'PixelFormat' 不存在於目前的內容中 [C:\GitLab-Runner\builds\5K9shNZML\0\Pisces_Zhang\astra_aoi\AstraAOI\AstraAOI.csproj]
    2 個警告
    1 個錯誤

經過時間 00:00:04.55
section_end:1757402134:step_script
[0Ksection_start:1757402134:cleanup_file_variables
[0K[0K[36;1mCleaning up project directory and file based variables[0;m[0;m
section_end:1757402135:cleanup_file_variables
[0K[31;1mERROR: Job failed: exit status 1
[0;m
```