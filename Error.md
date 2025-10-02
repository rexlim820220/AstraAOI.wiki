我最後選了`dev/sharedlibs-integration`，但正當我要從master checkout至其上時，我遇到了以下的錯誤:

```
PS D:\TestCsharpMotion> git checkout -b dev/sharedlibs-integration
fatal: cannot lock ref 'refs/heads/dev/sharedlibs-integration': 'refs/heads/dev' exists; cannot create 'refs/heads/dev/sharedlibs-integration'
PS D:\TestCsharpMotion> git checkout -b dev/sharedlibs-integration
>> ^C
PS D:\TestCsharpMotion> git checkout -b "dev/sharedlibs-integration"
fatal: cannot lock ref 'refs/heads/dev/sharedlibs-integration': 'refs/heads/dev' exists; cannot create 'refs/heads/dev/sharedlibs-integration'
PS D:\TestCsharpMotion>
```