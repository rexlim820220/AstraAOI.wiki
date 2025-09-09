```
ci(deploy): replace curl with dotnet nuget push for package upload

- Switched from curl to dotnet nuget push for compatibility with PowerShell shell executor
- Used PROJECT_DEPLOY_TOKEN for authentication to GitLab Package Registry
- Fixed missing newline at end of .gitlab-ci.yml
- Flattened multi-line push command to avoid YAML parsing issues

```