# Contributor guide

[Home](Home) / Contribute

**Find the right area, agree on scope, and make a focused change.**

Read [CONTRIBUTING](https://github.com/dotnet/SqlClient/blob/main/CONTRIBUTING.md) and the [contribution workflow](https://github.com/dotnet/SqlClient/blob/main/contributing-workflow.md). Discuss substantial features before implementation; start with a minimal reproduction for a bug.

## A small map of the repository

| Area | Where to look |
| --- | --- |
| Driver implementation | [Unified source](https://github.com/dotnet/SqlClient/tree/main/src/Microsoft.Data.SqlClient/src) |
| Public API contracts | [Reference project and API files](https://github.com/dotnet/SqlClient/tree/main/src/Microsoft.Data.SqlClient/ref) |
| Authentication extensions | [Extensions projects](https://github.com/dotnet/SqlClient/tree/main/src/Microsoft.Data.SqlClient.Extensions) |
| Driver tests | [Tests](https://github.com/dotnet/SqlClient/tree/main/src/Microsoft.Data.SqlClient/tests) |
| Examples and API documentation | [Documentation](https://github.com/dotnet/SqlClient/tree/main/doc) |
| Build and CI | [build.proj](https://github.com/dotnet/SqlClient/blob/main/build.proj) and [pipelines](https://github.com/dotnet/SqlClient/tree/main/eng/pipelines) |

At a high level, `SqlConnection` manages connection state and pooling; `SqlCommand` executes work; `SqlDataReader` exposes results; the TDS parser handles the wire protocol; SNI provides networking.

Implementation changes belong in the unified source tree. Public API contracts live in the separate `ref` project; do not confuse those with implementation entry points.

## Build and test without stale wiki commands

Follow [BUILDGUIDE](https://github.com/dotnet/SqlClient/blob/main/BUILDGUIDE.md) for the required SDK, local tools, and `build.proj` targets. Follow [TESTGUIDE](https://github.com/dotnet/SqlClient/blob/main/TESTGUIDE.md) for server prerequisites, configuration, and test selection.

Use focused coverage for changed behavior, including both sync and async paths where relevant. Do not assume a test category is server-free based solely on its name. API changes require the corresponding reference contracts and documentation.

## Submit a useful change

Keep the change focused, describe the user-visible behavior, link its issue, and include relevant regression coverage. Use the [coding style](https://github.com/dotnet/SqlClient/blob/main/policy/coding-style.md) and [review process](https://github.com/dotnet/SqlClient/blob/main/policy/review-process.md).

For a documentation improvement, identify the canonical home: customer-facing concepts and walkthroughs in the [ADO.NET driver documentation on Microsoft Learn](https://learn.microsoft.com/en-us/sql/connect/ado-net/microsoft-ado-net-sql-server?view=sql-server-ver17), contributor build/test detail in the repository, or migration/navigation guidance in this wiki. Avoid creating competing instructions.

**Next:** browse [issues](https://github.com/dotnet/SqlClient/issues) and [milestones](https://github.com/dotnet/SqlClient/milestones).
