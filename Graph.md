MSBuild Structured Log Viewer now includes a graph viewer control.

## Project Reference Graph

<img width="881" height="198" alt="image" src="https://github.com/user-attachments/assets/bb9a7e81-2ce3-4b03-a9e7-31f10e7dda31" />

## Target Graph

Right-click a project or evaluation and select Target Graph to view the target dependency graph for that project:
<img width="864" height="333" alt="image" src="https://github.com/user-attachments/assets/d0eaf622-f45f-4b30-bcd2-4ce91dd29134" />

## NuGet Graph

Right-click a project or evaluation and select NuGet Graph to view the NuGet dependency graph for that project.

Right-click the NuGet node at the root level and click NuGet Graph to view the NuGet dependency graph for the entire build.

## Layers by height

The vertices are organized into horizontal layers by the _height_ of each vertex.

As an example, a project's height is defined as follows:
 * projects that don't have any references have the height of 0
 * if the maximum height of the project's reference is N, then the height of the project itself is N + 1

A project can only reference projects from the layers above it. A project can't reference projects from the same layer or from the layers beneath it.

Within a layer, projects are ordered by in-degree (number of projects that reference it) descending. Thus, more "popular" projects that are referenced more appear towards the left. The spine of the graph is along the left vertical edge (most popular projects in each layer).

## Depth

A project will be a deeper shade of blue if it has larger _depth_. Depth is defined similarly to height, but from the opposite end. Unreferenced projects have a depth of 0, and for a referenced project the depth is one bigger than the maximum depth of all referencing projects. Projects with bigger depth will also have a slightly bigger rectangle.

Check the `Layer by depth` checkbox to order the layers by node depth. This way all unreferenced projects (depth = 0) will be in the bottom most layer.

## Top to bottom, left to right

Some people have different mental models about whether more foundational layers are at the top or on the bottom. Use the `Invert` checkbox to flip the graph to the opposite end.

Some people may also prefer flipping the direction from vertical to horizontal, using the `Horizontal` checkbox.

## Finding projects
To find a project in a large graph, type the partial project file name into the textbox and click `Locate on canvas`. Once a project is selected, you can click `Go to search` to list the project's outgoing and incoming references using the `$projectreference` syntax described [here](Search-Syntax#projectreference-search-project-reference-graph).

## Outgoing and incoming references

Clicking on a project shows all outgoing references (above) and all incoming references (below).

<img width="1024" height="260" alt="image" src="https://github.com/user-attachments/assets/c8aeac31-12c6-4bc9-81c2-6229fd8c2c98" />

If there are too many references, check the `Hide transitive references` checkbox to only show the [transitive reduction](https://en.wikipedia.org/wiki/Transitive_reduction) of the graph. It doesn't change the graph connectedness (if two vertices were connected, they will still be connected, albeit indirectly).

## Connectedness and reachability

Ctrl+Click any two projects to see whether one references the other, and if so, what are the possible paths from one to the other.

<img width="450" height="107" alt="image" src="https://github.com/user-attachments/assets/b92bbe06-b9c4-4fb3-97e9-ac53f9b681fc" />

## Dot syntax

Click on `Show graph text` to get the Dot syntax for the current project reference graph:

```
digraph {
  "StructuredLogger.Tests" -> "StructuredLogViewer.Core"
  "StructuredLogger.Tests" -> StructuredLogger
  "StructuredLogger.Utils" -> StructuredLogger
  "StructuredLogViewer.Avalonia" -> "StructuredLogViewer.Core"
  "StructuredLogViewer.Avalonia" -> StructuredLogger
  "StructuredLogViewer.Core" -> StructuredLogger
  BinlogTool -> "StructuredLogger.Utils"
  BinlogTool -> StructuredLogger
  StructuredLogViewer -> "StructuredLogger.Utils"
  StructuredLogViewer -> "StructuredLogViewer.Core"
  StructuredLogViewer -> StructuredLogger
  StructuredLogViewer -> TaskRunner
  TaskRunner -> "StructuredLogViewer.Core"
  TaskRunner -> StructuredLogger
}
```

## Viewing arbitrary graphs in .dot format

You can use `File` -> `Open Graph` to open arbitrary directed graph files in .dot format.

As an example, you can obtain a graph for a directory with .dll files by running the `refdump` .NET tool:
 * `dotnet tool update -g refdump`
 * `refdump -g`
which will output the assembly dependency graph to a file in the current directory. You can then open the graph file using File -> Open Graph. It will display in a separate graph control that's not related to the build. The MSBuild Structured Log Viewer is opening directed graph files as a convenience.

See also the Dependency Analyzer tool by Drew Noakes:
https://github.com/drewnoakes/dependency-analyser
