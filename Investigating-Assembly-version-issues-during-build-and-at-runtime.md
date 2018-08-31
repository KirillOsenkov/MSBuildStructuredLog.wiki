http://msbuildlog.com - run the build with /bl and inspect the resulting .binlog in the viewer. Search for the .dll name in the search (e.g. search for “Copying System.Net.Http.dll”), also “System.Net.Http under(ResolveReferences)” to narrow down results. 

Keep in mind that the .binlog files contain confidential information such as the users’ Environment and the source of all project and targets files. If IP is an issue, tell them to not share the binlogs (http://msbuildlog.com/#security) 

Read this article:
https://github.com/Microsoft/msbuild/blob/master/documentation/wiki/ResolveAssemblyReference.md
Figure out where RAR is resolving the .dlls from, what it is unified to and which version gets copied to output, if any.

Use the lbi.exe tool in the repo root:
C:\yourrepo\> lbi.exe System.Net.Http.dll
https://github.com/KirillOsenkov/CodeCleanupTools/releases/tag/lbi-2018-8-31
It will print the versions of all System.Net.Http.dll files in the repo, recursively. You can then investigate where they’re being copied from.

Use the fuslogvw.exe tool (Fusion logger) to diagnose where assemblies are loaded from at runtime and which versions.
