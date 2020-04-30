```
Roslyn build (no binlog): 10:07.453
Roslyn build (-binaryLog): 10:01.515
Roslyn build (-binaryLog, with https://github.com/microsoft/msbuild/pull/5268): 09:44.085
```

Investigate Log Task Inputs performance
https://github.com/microsoft/msbuild/issues/2200

Need to be able to control LogTaskInputs independently of Verbosity or /bl
https://github.com/microsoft/msbuild/issues/5233

Binary logger should respect verbosity
https://github.com/microsoft/msbuild/issues/4543

Very high memory consumption during build (4GB) with binary log enabled
https://github.com/microsoft/msbuild/issues/2168

Binlog causes detailed summary messages output to console
https://github.com/microsoft/msbuild/issues/4409

Text log format doesn't distinguish between item metadata and new items
https://github.com/microsoft/msbuild/issues/3966