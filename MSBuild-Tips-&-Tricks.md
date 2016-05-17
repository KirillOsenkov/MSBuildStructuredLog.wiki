#MSBuild.exe /pp
MSBuild preprocessor. Pass /pp to the command line to create a single huge XML project file with all project imports inlined in the correct order. This is useful to investigate the ordering of evaluation and execution.
Example:
```
msbuild MyProject.csproj /pp:inlined.proj
```
#MSBuild.exe /m
Parallel build. Many people still don't know that they can significantly speed up their builds by passing /m to MSBuild.exe.

#EnvironmentVariables
 * MSBUILDTARGETOUTPUTLOGGING - set this to enable [printing all target outputs to the log](https://blogs.msdn.microsoft.com/msbuild/2010/03/31/displaying-target-output-items-using-the-console-logger).
 * MSBUILDLOGTASKINPUTS - log task inputs (not needed if there are any diagnostic loggers already).
 * MSBUILDEMITSOLUTION - save the generated .proj file for the .sln that is used to build the solution.
 * MSBUILDENABLEALLPROPERTYFUNCTIONS - enable [additional property functions](https://blogs.msdn.microsoft.com/visualstudio/2010/04/02/msbuild-property-functions).
 * MSBUILDLOGCODETASKFACTORYOUTPUT - dump generated code for task to a <GUID>.txt file in the TEMP directory