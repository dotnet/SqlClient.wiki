# Releases and support

[Home](Home) / Versions and direction

**Choose a supported release line first, then its current servicing patch.** A preview, a merge to `main`, and a supported stable release are different things.

## Release information

See the [SqlClient driver support lifecycle on Microsoft Learn](https://learn.microsoft.com/sql/connect/ado-net/sqlclient-driver-support-lifecycle) for release versions, support dates, and compatibility guidance.

## Runtime and package compatibility

| Driver line | Driver implementation assets | Upgrade decision |
| --- | --- | --- |
| 6.1, 7.0, [7.1](https://github.com/dotnet/SqlClient/releases/tag/v7.1.0) | `net462`, `net8.0`, `net9.0` | If the application must stay on .NET 8 or 9, check both driver and runtime support before selecting a patch. |
| [8.0](https://github.com/dotnet/SqlClient/releases/tag/v8.0.0) | `net462`, `net10.0` | On modern .NET, move the application to .NET 10 or later before adopting 8.0. On Windows, .NET Framework 4.6.2+ remains an option. |

The .NET Standard 2.0 surface restored in 6.1 is for library compatibility, **not a runnable implementation**. A library's successful compile does not prove its consuming application's runtime is supported.

An implementation asset identifies what the package contains, not how long a driver or runtime is supported. Use the lifecycle guidance above and the [published releases](https://github.com/dotnet/SqlClient/releases) to select a servicing patch.

For the aligned 7.0.2+ family, update the driver and companion packages you reference together. Do not apply that alignment rule to independently versioned packages such as native SNI or `Microsoft.SqlServer.Server`.

**Next:** [Migration plan](Migrating-from-System.Data.SqlClient) or [Roadmap](Roadmap).

**Sources:** [6.1 framework notes](https://github.com/dotnet/SqlClient/blob/v6.1.0/release-notes/6.1/6.1.0.md), [7.0.3 package notes](https://github.com/dotnet/SqlClient/blob/v7.0.3/release-notes/7.0/7.0.3.md), official lifecycle.
