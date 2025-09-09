```
PS D:\astra_aoi\AstraAOI> git diff
diff --git a/.gitlab-ci.yml b/.gitlab-ci.yml
index 21cbd6f..71132c3 100644
--- a/.gitlab-ci.yml
+++ b/.gitlab-ci.yml
@@ -62,7 +62,6 @@ deploy:
       - $CI_COMMIT_MESSAGE =~ /skip ci/
   script:
     - echo "Uploading package to GitLab Package Registry"
-    - >
-      curl --header "JOB-TOKEN: $CI_JOB_TOKEN"
-      --upload-file "$PACKAGE_OUTPUT_DIR/$NUGET_PACKAGE_NAME.$NUGET_VERSION.nupkg"
-      "$CI_API_V4_URL/projects/$CI_PROJECT_ID/packages/nuget/index"
\ No newline at end of file
+    - dotnet nuget push "$PACKAGE_OUTPUT_DIR/$NUGET_PACKAGE_NAME.$NUGET_VERSION.nupkg" `
+        --source "http://172.18.220.93:180/api/v4/projects/576/packages/nuget/index.json" `
+        --api-key "$env:PROJECT_DEPLOY_TOKEN"
\ No newline at end of file
PS D:\astra_aoi\AstraAOI> git
```