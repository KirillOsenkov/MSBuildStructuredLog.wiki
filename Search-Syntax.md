# Search syntax

## `$copy` search (file copy map)

`$copy filename`: find all files copied during the build. You can specify a substring of a file name.

`$copy directory\path`: find all files copied in and out of the given directory. The results will be grouped into Incoming and Outgoing.

`$copy full\file\path`: see the copy operations involving the given file.

If the file was copied from a NuGet package it will show which NuGet package and why the project depends on that package (via which chain of dependencies).
![image](https://github.com/KirillOsenkov/MSBuildStructuredLog/assets/679326/6e2c3133-60bd-4c4a-aa69-03ebbf908642)

If the file was copied because it was added to None or Content item with CopyToOutputDirectory Always or PreserveNewest, this will be shown as well.

## `$nuget` search (project.assets.json)

Search for NuGet packages (by name or version), dependencies (direct or transitive) and files coming from NuGet packages.

`$nuget project(MyProject.csproj)`: list MyProject.csproj dependencies

`$nuget project(MyProject.csproj) Package.Name`: search for `Package.Name` in both dependencies and resolved packages

`$nuget project(MyProject.csproj) File.dll`: Search for a file coming from a NuGet package

`$nuget project(.csproj) 13.0.3`: search for a specific version or version range

Use project(.) or project(.csproj) to search all projects (slow).

Right-click on a project and click "Search project.assets.json" to view NuGet dependencies.