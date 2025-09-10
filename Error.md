Currently, the content of my `.gitignore` file is as follows:

```
﻿# Build artifacts
bin/
obj/
out/

# User-specific files
*.user
*.suo
*.userosscache
*.sln.docstates

# VS Code settings
.vscode/

# Rider settings
.idea/

# NuGet packages
*.nupkg
packages/
.nuget/

# Logs
*.log

# Temporary files
*.tmp
*.bak
*.swp
*.DS_Store
Thumbs.db

# Shared Libraries
SharedLibraries/

# Test results
TestResults/
*.trx

# Auto-generated files
Generated_Code/

# OS-specific
ehthumbs.db
desktop.ini

# Dotnet CLI artifacts
project.lock.json
project.fragment.lock.json

# ASP.NET publish artifacts (if applicable)
wwwroot/
node_modules/
dist/

# DAGM dataset (optional: if you want to exclude raw data)
Resources/SampleImages/Screw/


```

However, it doesn't seemed to be working properly, and I can still see unwanted file via `git status`:

```
Untracked files:
  (use "git add <file>..." to include in what will be committed)
        .gitignore
        .gitlab-ci.yml
        .vs/
        AstraAOI.sln
        AstraAOI/
        README.md
        ShareLibraries/
        global.json

PS D:\astra_aoi> ls


    目錄: D:\astra_aoi


Mode                 LastWriteTime         Length Name
----                 -------------         ------ ----
d-----       2025/9/10  上午 10:30                AstraAOI
d-----       2025/9/10  上午 10:30                ShareLibraries
-a----       2025/9/10  上午 10:35           1424 .gitignore
```