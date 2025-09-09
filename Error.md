- >
      curl --header "JOB-TOKEN: $CI_JOB_TOKEN"
      --upload-file "$PACKAGE_OUTPUT_DIR/$NUGET_PACKAGE_NAME.$NUGET_VERSION.nupkg"
      "$CI_API_V4_URL/projects/$CI_PROJECT_ID/packages/nuget/index"