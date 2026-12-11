# Getting started

[Home](Home) / Start building

**Goal:** connect securely, run a small query, and release the connection correctly.

The [ADO.NET driver documentation hub](https://learn.microsoft.com/en-us/sql/connect/ado-net/microsoft-ado-net-sql-server?view=sql-server-ver17) is the starting point for learning SqlClient. Use its [driver overview](https://learn.microsoft.com/sql/connect/ado-net/overview-sqlclient-driver) for concepts and [getting-started tutorial](https://learn.microsoft.com/sql/connect/ado-net/get-started-sqlclient-driver) for the complete walkthrough. The checklist below helps you prepare.

## Before you install

Choose a supported .NET runtime and driver release using [Releases and support](Releases-and-Support). Have a reachable SQL Server or Azure SQL database, an identity with the required permissions, and a certificate configuration trusted by your application host.

Installing the driver does not install SQL Server or grant database access.

## Your first connection

1. Follow [Install Microsoft.Data.SqlClient](https://learn.microsoft.com/sql/connect/ado-net/download-microsoft-sqlclient-data-provider) to add the NuGet package at the selected supported patch version.
2. For driver-provided Microsoft Entra authentication on SqlClient 7.x or 8.0, also install `Microsoft.Data.SqlClient.Extensions.Azure` at the same version as the driver. SQL authentication and Windows integrated security do not require this extension.
3. Use the `Microsoft.Data.SqlClient` namespace. Keep general ADO.NET types such as `DbConnection` and `SqlDbType` in their existing namespaces.
4. Supply connection settings through application configuration or a secret store. Require encryption and validate the server certificate; do not solve a trust error by quietly disabling validation.
5. Follow the [official getting-started tutorial](https://learn.microsoft.com/sql/connect/ado-net/get-started-sqlclient-driver). Begin with a small query using the identity and host configuration you will deploy.
6. Dispose connections, commands, and readers when their work is complete. Use parameters for values rather than constructing SQL with user input.

**Success looks like:** a connection opens, the query returns the expected result, and all disposable resources are released. Repeat from the actual deployment environment; a successful developer-machine connection does not prove production authentication, certificates, or native assets are ready.

## If the first connection fails

Identify whether the error is name resolution/networking, certificate validation, authentication, or database authorization. Use [Troubleshooting](Troubleshooting) instead of changing several settings at once.

**Next:** [Feature guides](Feature-Recipes).

**Sources:** [Getting started](https://learn.microsoft.com/sql/connect/ado-net/get-started-sqlclient-driver), [connection strings](https://learn.microsoft.com/sql/connect/ado-net/connection-string-syntax), [Entra authentication](https://learn.microsoft.com/sql/connect/ado-net/sql/azure-active-directory-authentication).
