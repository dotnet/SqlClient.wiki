# Frequently asked questions

[Home](Home) / Solve a problem

## Which SqlClient should new development use?

Use `Microsoft.Data.SqlClient` for the actively developed SQL Server .NET provider. New SQL Server and Azure SQL features are implemented there. See [Getting started](Getting-Started). This does not mean the .NET Framework in-box provider disappears when MDS is installed.

<a name="1-will-this-library-be-open-sourced"></a>
<a name="9-is-this-a-re-write-of-sqlclient"></a>

## Is MDS open source, and is it a rewrite?

It is open source in this repository. It evolved from the existing providers rather than starting as a rewrite. The current repository uses a unified implementation project with platform-specific code; older descriptions of two separate source trees are historical. See the [Contributor guide](Contributor-Guide).

<a name="2-what-will-happen-to-systemdatasqlclient-in-the-existing-net-core-repository"></a>
<a name="4-what-changes-will-i-see-in-microsoftdatasqlclient-versus-systemdatasqlclient"></a>

## How are updates delivered?

MDS is an application package. Ship its updates with the application, including on .NET Framework; do not expect Windows Update to replace that package. Distinguish the SDS NuGet package from the .NET Framework in-box provider when evaluating legacy support.

<a name="3-how-do-i-switch-from-systemdatasqlclient-to-microsoftdatasqlclient"></a>

## Is migrating just changing the using statement?

Not always. Audit provider-specific type boundaries, encryption defaults, authentication packages, deployment, and data behavior. Follow the five-page [migration guide](Migrating-from-System.Data.SqlClient).

<a name="7-can-i-use-microsoftdatasqlclient-and-systemdatasqlclient-at-the-same-time--in-the-same-application"></a>

## Can SDS and MDS coexist?

They can be present in one process, but their concrete provider types and connection pools are distinct. A staged migration must account for library boundaries, exception handlers, configuration, and possible type-name collisions. See [Code and APIs](Migration-Code-and-APIs).

<a name="12-i-have-upgraded-microsoftdatasqlclient-to-version-400-but-am-not-able-to-open-a-connection-which-was-working-in-a-previous-version"></a>

## Why does a previously working connection fail certificate validation?

The encryption default became stronger. A trust or hostname problem that was previously hidden may now prevent connection. Fix certificate configuration; see [Security and authentication](Migration-Security-and-Authentication).

## Does every Azure SQL application need the Azure extension?

No. In 7.x, it supplies driver-provided Entra authentication modes. It is not required merely because the endpoint is Azure SQL, or merely to use application-supplied access tokens. See [Authentication](Migration-Security-and-Authentication).

<a name="6-what-are-the-minimum-target-frameworks-supported-by-microsoftdatasqlclient"></a>

## Does .NET Standard support mean my old runtime can run this package?

No. The compatibility surface restored in 6.1 is not a runnable implementation. Check the consuming application's runtime and the selected package's assets in [Releases and support](Releases-and-Support).

<a name="11-why-do-i-get-a-platformnotsupported-exception-when-my-application-hits-a-sqlclient-method"></a>

## Why do I get PlatformNotSupportedException?

Check the exact operation and supported runtime/OS, then confirm the application loaded the correct runtime implementation and dependencies. Loading a DLL manually can bypass NuGet's asset selection. This is a possible cause, not a diagnosis of every platform exception. See [Deployment](Migration-Deployment-and-Rollout).

<a name="10-why-is-there-still-feature-disparity-between-net-framework-targets-and-net-corestandard-targets"></a>

## Are all features available on every platform?

No. A unified source project does not remove OS services, runtime constraints, or native dependencies. Review your actual feature/runtime/OS combination rather than assuming complete parity. See [Deployment](Migration-Deployment-and-Rollout).

## Should I turn on new pooling or async switches during migration?

Keep the initial migration controlled. First validate default behavior; evaluate optional performance changes separately with a representative workload and release-specific guidance. See [Runtime and compatibility](Migration-Runtime-and-Compatibility).

## Where are fixes, plans, and support dates?

[Release notes](https://github.com/dotnet/SqlClient/blob/main/release-notes/README.md) describe shipped changes, [Roadmap](Roadmap) describes direction, and the [official lifecycle](https://learn.microsoft.com/sql/connect/ado-net/sqlclient-driver-support-lifecycle) describes support. A milestone date is not a delivery commitment.

<a name="5-where-do-i-submit-feature-requests-or-bug-reports-for-microsoftdatasqlclient"></a>
<a name="8-where-is-the-documentation-for-microsoftdatasqlclient"></a>

## Where do I find documentation or request a change?

Start with the [ADO.NET driver documentation hub](https://learn.microsoft.com/en-us/sql/connect/ado-net/microsoft-ado-net-sql-server?view=sql-server-ver17), use [Feature guides](Feature-Recipes) for task-specific articles, and consult the [API reference](https://learn.microsoft.com/dotnet/api/microsoft.data.sqlclient) for member details. Submit bugs and feature requests through [issue templates](https://github.com/dotnet/SqlClient/issues/new/choose); report vulnerabilities privately through [MSRC](https://msrc.microsoft.com/create-report).

**Sources:** [repository overview](https://github.com/dotnet/SqlClient/blob/main/README.md), [official porting guide](https://github.com/dotnet/SqlClient/blob/main/porting-cheat-sheet.md), and the detailed pages linked above.
