```
[0KRunning with gitlab-runner 18.3.0 (9ba718cd)[0;m
[0K  on aoi 5K9shNZML, system ID: s_633e72b84e1f[0;m
section_start:1757402624:prepare_executor
[0K[0K[36;1mPreparing the "shell" executor[0;m[0;m
[0KUsing Shell (powershell) executor...[0;m
section_end:1757402624:prepare_executor
[0Ksection_start:1757402624:prepare_script
[0K[0K[36;1mPreparing environment[0;m[0;m
Running on P224000279-NB...
section_end:1757402624:prepare_script
[0Ksection_start:1757402624:get_sources
[0K[0K[36;1mGetting source from Git repository[0;m[0;m
[32;1mGitaly correlation ID: 01K4PNXEA9VQY680M4DA63Y7KE[0;m
[32;1mFetching changes with git depth set to 20...[0;m
Reinitialized existing Git repository in C:/GitLab-Runner/builds/5K9shNZML/0/Pisces_Zhang/astra_aoi/.git/
[32;1mChecking out 1eabc3bc as detached HEAD (ref is main)...[0;m
Removing AstraAOI/bin/
Removing AstraAOI/obj/
git-lfs/3.7.0 (GitHub; windows amd64; go 1.24.4; git 92dddf56)

[32;1mSkipping Git submodules setup[0;m
section_end:1757402629:get_sources
[0Ksection_start:1757402629:download_artifacts
[0K[0K[36;1mDownloading artifacts[0;m[0;m
Version:      18.3.0
Git revision: 9ba718cd
Git branch:   18-3-stable
GO version:   go1.24.4 X:cacheprog
Built:        2025-08-21T12:21:12Z
OS/Arch:      windows/amd64
[32;1mDownloading artifacts for build (120)...[0;m
Runtime platform                                  [0;m  arch[0;m=amd64 os[0;m=windows pid[0;m=9504 revision[0;m=9ba718cd version[0;m=18.3.0
Downloading artifacts from coordinator... ok      [0;m  correlation_id[0;m=01K4PNXMPSVNVAQ4G66ECC0B6D host[0;m=172.18.220.93:180 id[0;m=120 responseStatus[0;m=200 OK token[0;m=64_REANrf
section_end:1757402631:download_artifacts
[0Ksection_start:1757402631:step_script
[0K[0K[36;1mExecuting "step_script" stage of the job script[0;m[0;m
[32;1m$ echo "Uploading package to GitLab Package Registry"[0;m
Uploading package to GitLab Package Registry
[32;1m$ curl --header "JOB-TOKEN: $CI_JOB_TOKEN" --upload-file "$PACKAGE_OUTPUT_DIR/$NUGET_PACKAGE_NAME.$NUGET_VERSION.nupkg" "$CI_API_V4_URL/projects/$CI_PROJECT_ID/packages/nuget/index"[0;m
Invoke-WebRequest : �䤣�챵���޼� 'JOB-TOKEN: [MASKED]' �����m�ѼơC
���� �u��:299 �r��:1
+ curl --header "JOB-TOKEN: $CI_JOB_TOKEN" --upload-file "$PACKAGE_OUTP ...
+ ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
    + CategoryInfo          : InvalidArgument: (:) [Invoke-WebRequest]�AParameterBindingException
    + FullyQualifiedErrorId : PositionalParameterNotFound,Microsoft.PowerShell.Commands.InvokeWebRequestCommand
 
section_end:1757402632:step_script
[0Ksection_start:1757402632:cleanup_file_variables
[0K[0K[36;1mCleaning up project directory and file based variables[0;m[0;m
section_end:1757402633:cleanup_file_variables
[0K[31;1mERROR: Job failed: exit status 1
[0;m
```