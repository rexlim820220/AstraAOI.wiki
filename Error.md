```
deploy:
  stage: deploy
  tags:
    - aoi
  only:
    refs:
      - main
  except:
    refs:
      - tags
    variables:
      - $CI_COMMIT_MESSAGE =~ /skip ci/
  script:
    - echo "🚀 Uploading package via dotnet nuget push"
    - dotnet nuget push "$PACKAGE_OUTPUT_DIR/$NUGET_PACKAGE_NAME.$NUGET_VERSION.nupkg" `
        --source "http://172.18.220.93:180/api/v4/projects/576/packages/nuget/index.json" `
        --api-key "$env:PROJECT_DEPLOY_TOKEN"
```