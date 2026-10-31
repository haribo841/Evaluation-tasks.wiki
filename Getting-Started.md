# Getting started

[Home](Home) | [Getting started](Getting-Started) | [Project map](Project-Map) | [Sources and reuse](Sources-and-Reuse)

## Prerequisites

Tasks 1 and 2 target .NET 7; task 3 targets .NET 9. The root README records a build with SDK 10.0.302, but the target runtimes remain separate requirements.

## First useful path

1. Build the root solution before selecting a task.
2. For task 1, follow its own README and SQL Server/Identity setup; run it from its own directory because it uses relative data paths.
3. For the safest automated sample, run task 2's smoke test on the supplied fictional CSV data.
4. Treat task 3 as an incomplete prototype with local paths, not a complete HR report generator.

Run from the cloned repository root unless a command changes directory:

~~~powershell
dotnet restore Evaluation-tasks.sln
dotnet build Evaluation-tasks.sln -c Release --no-restore
~~~

[Read the complete source README](https://github.com/haribo841/Evaluation-tasks/blob/025cbdcd308ebb929f53b4b5244f830eec096038/README.md) before changing versions, configuration or input data.

## Before running anything

Use fictional records and authorized test databases. Task 1's MIT license and its third-party notices do not automatically license tasks 2 and 3, which have no separately published application license in the root guide.
