# .NET 10.0 Upgrade Plan

## Execution Steps

Execute steps below sequentially one by one in the order they are listed.

1. Validate that a .NET 10.0 SDK required for this upgrade is installed on the machine and if not, help to get it installed.
2. Ensure that the SDK version specified in global.json files is compatible with the .NET 10.0 upgrade.
3. Upgrade DeadlockAnalyzer.csproj

## Settings

This section contains settings and data used by execution steps.

### Aggregate NuGet packages modifications across all projects

NuGet packages used across all selected projects or their dependencies that need version update in projects that reference them.

| Package Name                        | Current Version | New Version | Description                                                  |
|:------------------------------------|:---------------:|:-----------:|:-------------------------------------------------------------|
| Microsoft.Data.SqlClient            |   5.1.2         |  6.1.3      | Security vulnerability (CVE-2024-0056)                       |

### Project upgrade details

This section contains details about each project upgrade and modifications that need to be done in the project.

#### DeadlockAnalyzer.csproj modifications

Project properties changes:
  - Target framework should be changed from `net8.0` to `net10.0`

NuGet packages changes:
  - Microsoft.Data.SqlClient should be updated from `5.1.2` to `6.1.3` (*security vulnerability CVE-2024-0056*)
