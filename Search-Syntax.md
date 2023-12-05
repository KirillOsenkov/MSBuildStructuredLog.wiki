# `$copy` search (file copy map)

`$copy filename`: find all files copied during the build. You can specify a substring of a file name.

`$copy directory\path`: find all files copied in and out of the given directory. The results will be grouped into Incoming and Outgoing.

`$copy full\file\path`: see the copy operations involving the given file.

If the file was copied from a NuGet package it will show which NuGet package and why the project depends on that package (via which chain of dependencies).

<img src="https://github.com/KirillOsenkov/MSBuildStructuredLog/assets/679326/6e2c3133-60bd-4c4a-aa69-03ebbf908642" width="481.5" />

If the file was copied because it was added to None or Content item with CopyToOutputDirectory Always or PreserveNewest, this will be shown as well.

# `$nuget` search (project.assets.json)

Search for NuGet packages (by name or version), dependencies (direct or transitive) and files coming from NuGet packages.

`$nuget project(MyProject.csproj)`: list MyProject.csproj dependencies

<img src="https://github.com/KirillOsenkov/MSBuildStructuredLog/assets/679326/a159c51d-a3bb-492f-95e0-49233da45297" width="446.5" />

`$nuget project(MyProject.csproj) Package.Name`: search for `Package.Name` in both dependencies and resolved packages

<img src="https://github.com/KirillOsenkov/MSBuildStructuredLog/assets/679326/c6e57127-2148-47b1-9e18-16a3db76d49c" width="393.5" />

`$nuget project(MyProject.csproj) File.dll`: Search for a file coming from a NuGet package

<img src="https://github.com/KirillOsenkov/MSBuildStructuredLog/assets/679326/9bd9eadf-c9c7-460a-8212-562d438bda7f" width="447.5" />

`$nuget project(.csproj) 13.0.3`: search for a specific version or version range

<img src="https://github.com/KirillOsenkov/MSBuildStructuredLog/assets/679326/8e0e0dcf-170e-47cd-a3ec-b8191c2c8bb3" width="406" />

Use project(.) or project(.csproj) to search all projects (slow).

Right-click on a project and click "Search project.assets.json" to view NuGet dependencies.