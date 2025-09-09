```
stages:
  - test
  - build
  - deploy

variables:
  DOTNET_CLI_TELEMETRY_OPTOUT: "1"
  DOTNET_SKIP_FIRST_TIME_EXPERIENCE: "1"
  NUGET_PACKAGE_NAME: "AstraAOI"
  NUGET_VERSION: "1.0.${CI_PIPELINE_IID}"
  PACKAGE_OUTPUT_DIR: "AstraAOI/bin/Release"

test:
  stage: test
  tags:
    - axm25
  only:
    refs:
      - main
  except:
    refs:
      - tags
    variables:
      - $CI_COMMIT_MESSAGE =~ /skip ci/
  script:
    - echo "🔍 Running tests..."
    - dotnet test AstraAOI/AstraAOI.csproj --verbosity normal

build:
  stage: build
  tags:
    - axm25
  only:
    refs:
      - main
  except:
    refs:
      - tags
    variables:
      - $CI_COMMIT_MESSAGE =~ /skip ci/
  script:
    - echo "📦 Building and packaging AstraAOI"
    - dotnet restore AstraAOI/AstraAOI.csproj
    - dotnet build AstraAOI/AstraAOI.csproj --configuration Release
    - dotnet pack AstraAOI/AstraAOI.csproj --configuration Release --output $PACKAGE_OUTPUT_DIR /p:PackageVersion=$NUGET_VERSION
  artifacts:
    paths:
      - $PACKAGE_OUTPUT_DIR
    expire_in: 1 week

deploy:
  stage: deploy
  tags:
    - axm25
  only:
    refs:
      - main
  except:
    refs:
      - tags
    variables:
      - $CI_COMMIT_MESSAGE =~ /skip ci/
  script:
    - echo "🚀 Uploading package to GitLab Package Registry"
    - curl --header "JOB-TOKEN: $CI_JOB_TOKEN" ^
        --upload-file "$PACKAGE_OUTPUT_DIR/$NUGET_PACKAGE_NAME.$NUGET_VERSION.nupkg" ^
        "$CI_API_V4_URL/projects/$CI_PROJECT_ID/packages/nuget/index"


```