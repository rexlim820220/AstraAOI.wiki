```
script:
  - echo "🚀 Uploading package via dotnet nuget push"
  - dotnet nuget push "$PACKAGE_OUTPUT_DIR/$NUGET_PACKAGE_NAME.$NUGET_VERSION.nupkg" `
      --source "https://gitlab.com/api/v4/projects/$CI_PROJECT_ID/packages/nuget/index.json" `
      --api-key "$CI_JOB_TOKEN"

```