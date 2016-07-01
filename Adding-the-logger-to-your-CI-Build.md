### 1. StructuredLogger.dll

Make sure the NuGet package https://www.nuget.org/packages/Microsoft.Build.Logging.StructuredLogger gets restored before your build (or just check in, it's a single .dll `StructuredLogger.dll` with no dependencies except for .NET and MSBuild itself).

### 2. MSBuild argument /logger
Pass the logger .dll as argument to MSBuild.exe:

```
msbuild solution.sln /t:Build /v:diag /noconlog **/logger:StructuredLogger,StructuredLogger.dll;output.buildlog
```