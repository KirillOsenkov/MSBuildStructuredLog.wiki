#MSBuild.exe /pp
MSBuild preprocessor. Pass /pp to the command line to create a single huge XML project file with all project imports inlined in the correct order. This is useful to investigate the ordering of evaluation and execution.
Example:
```
msbuild MyProject.csproj /pp:inlined.proj
```
#MSBuild.exe /m
Parallel build. Many people still don't know that they can significantly speed up their builds by passing /m to MSBuild.exe.

#MSBuild.exe /nr:false
Disable node reuse (/nodeReuse:false). Don't leave MSBuild.exe processes hanging around locking files after the build completes. See more details in MSBuild command line help (/?).

#EnvironmentVariables
 * MSBUILDTARGETOUTPUTLOGGING - set this to enable [printing all target outputs to the log](https://blogs.msdn.microsoft.com/msbuild/2010/03/31/displaying-target-output-items-using-the-console-logger).
 * MSBUILDLOGTASKINPUTS - log task inputs (not needed if there are any diagnostic loggers already).
 * MSBUILDEMITSOLUTION - save the generated .proj file for the .sln that is used to build the solution.
 * MSBUILDENABLEALLPROPERTYFUNCTIONS - enable [additional property functions](https://blogs.msdn.microsoft.com/visualstudio/2010/04/02/msbuild-property-functions).
 * MSBUILDLOGCODETASKFACTORYOUTPUT - dump generated code for task to a <GUID>.txt file in the TEMP directory

#TreatAsLocalProperty
If MSBuild.exe is passed properties on the command line, such as `/p:Platform=AnyCPU` then this value overrides whatever assignments you have to that property inside property groups. For instance, `<Platform>x86</Platform>` will be ignored. To make sure your local assignment to properties overrides whatever they pass on the command line, add the following at the top of your MSBuild project file:

```
<Project TreatAsLocalProperty="Platform" DefaultTargets="Build" xmlns="http://schemas.microsoft.com/developer/msbuild/2003">
```
This will make sure that your local assignments to the `Platform` property are respected. You can specify multiple properties in `TreatAsLocalProperty` separated by semicolon.