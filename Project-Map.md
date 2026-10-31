# Project map and checks

[Home](Home) | [Getting started](Getting-Started) | [Project map](Project-Map) | [Sources and reuse](Sources-and-Reuse)

## Source layout

The following entries were present in the inspected source snapshot. Build caches, generated output and personal/private archive names are not advertised as product components.

| Location | Entry type |
| --- | --- |
| [.gitattributes](https://github.com/haribo841/Evaluation-tasks/blob/025cbdcd308ebb929f53b4b5244f830eec096038/.gitattributes) | Versioned file |
| [.github](https://github.com/haribo841/Evaluation-tasks/tree/025cbdcd308ebb929f53b4b5244f830eec096038/.github) | Directory |
| [.gitignore](https://github.com/haribo841/Evaluation-tasks/blob/025cbdcd308ebb929f53b4b5244f830eec096038/.gitignore) | Versioned file |
| [Evaluation-task1](https://github.com/haribo841/Evaluation-tasks/tree/025cbdcd308ebb929f53b4b5244f830eec096038/Evaluation-task1) | Directory |
| [Evaluation-task2](https://github.com/haribo841/Evaluation-tasks/tree/025cbdcd308ebb929f53b4b5244f830eec096038/Evaluation-task2) | Directory |
| [Evaluation-task3](https://github.com/haribo841/Evaluation-tasks/tree/025cbdcd308ebb929f53b4b5244f830eec096038/Evaluation-task3) | Directory |
| [Evaluation-tasks.sln](https://github.com/haribo841/Evaluation-tasks/blob/025cbdcd308ebb929f53b4b5244f830eec096038/Evaluation-tasks.sln) | Versioned file |
| [README.md](https://github.com/haribo841/Evaluation-tasks/blob/025cbdcd308ebb929f53b4b5244f830eec096038/README.md) | Versioned file |
| [docs](https://github.com/haribo841/Evaluation-tasks/tree/025cbdcd308ebb929f53b4b5244f830eec096038/docs) | Directory |

## Checks and evidence

Task 2 provides a smoke script covering documented CLI scenarios and output-preservation rules. Building the combined solution does not establish that SQL Server, email, XML persistence or the HR reporting workflow is ready for real data.

The repository documents these check commands:

~~~powershell
pwsh -File Evaluation-task2/tests/smoke.ps1
~~~

This wiki publication verifies documentation structure and references. It does not rerun the entire application or claim that old source, installer packages, external datasets, model weights or credentials were validated.

## Boundaries

Use fictional records and authorized test databases. Task 1's MIT license and its third-party notices do not automatically license tasks 2 and 3, which have no separately published application license in the root guide.
