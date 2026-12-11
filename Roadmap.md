# Microsoft.Data.SqlClient Roadmap

[Home](Home) / Versions and direction / Roadmap

**8.0 is a stable release.** Use [Releases and support](Releases-and-Support) to choose a driver line. The roadmap distinguishes what you can deploy today from what the team is considering next.

## What shipped

| Area | What applications can rely on |
| --- | --- |
| Runtime and packages | [8.0](https://github.com/dotnet/SqlClient/releases/tag/v8.0.0) ships driver implementations for .NET 10 and .NET Framework 4.6.2. The .NET Standard 2.0 reference surface is not a runtime implementation. |
| Connection pooling | [7.1](https://github.com/dotnet/SqlClient/releases/tag/v7.1.0) includes the **opt-in** V2 pool. In **8.0**, waiting for a pooled connection and logging in share one `Connect Timeout` budget by default, with **either** pool. This did not make V2 the default. See [pool V2 performance results](Connection-Pool-V2-Performance-Results). |
| Failover | In 8.0, omitted `MultiSubnetFailover` defaults to `true` for eligible TCP connections. Transparent Network IP Resolution defaults to `false` on .NET Framework. Explicit settings take precedence; see [networking defaults and compatibility options](https://github.com/dotnet/SqlClient/blob/v8.0.0/doc/networking-defaults.md). |
| Vector data | 8.0 negotiates V2 vector support by default. With a capable server, .NET 10 can read `float16` as `SqlVector<Half>`; .NET Framework can read it as text or widened `SqlVector<float>`. The SQL Server `float16` feature requires server-side preview configuration while in preview. |
| Authentication | 8.0 supports explicit provider registration for trimmed/Native AOT deployments when both reflective bootstrap paths are disabled at publish time. This is **not** full-driver Native AOT support. The [8.0 Azure extension](https://github.com/dotnet/SqlClient/blob/main/release-notes/Extensions/Azure/8.0/8.0.0.md) also forwards MSAL authentication events. |
| Diagnostics and Always Encrypted | 7.1 introduced `SqlConnection.RegisteredApplication` for application identity telemetry. In 8.0, asynchronous command execution awaits enclave attestation; the broader async Always Encrypted effort continues. |

See the [8.0 stable release notes](https://github.com/dotnet/SqlClient/releases/tag/v8.0.0) for full details and upgrade guidance.

## What is being tracked

The [8.1 preview 1](https://github.com/dotnet/SqlClient/milestone/108), [preview 2](https://github.com/dotnet/SqlClient/milestone/109), and [8.1 stable](https://github.com/dotnet/SqlClient/milestone/111) milestones show current scope and target dates. Assignment, merge, or issue closure does not establish that a feature is available in a published package.

| Area | Direction and tracker |
| --- | --- |
| Pooling and async performance | [Make pool V2 the default](https://github.com/dotnet/SqlClient/pull/4589) is a proposal. [Parallel connection opening](https://github.com/dotnet/SqlClient/issues/601) and [Linux MARS performance](https://github.com/dotnet/SqlClient/issues/422) have separate trackers. |
| Always Encrypted | Follow the [async Always Encrypted tracker](https://github.com/dotnet/SqlClient/issues/3672) for work beyond the shipped attestation path. |
| Observability | [OpenTelemetry traces](https://github.com/dotnet/SqlClient/issues/2210) and [metrics](https://github.com/dotnet/SqlClient/issues/2211) are tracked separately from existing EventSource diagnostics. Also tracked: [pool failure diagnostics](https://github.com/dotnet/SqlClient/pull/4590) and [batch command diagnostic payloads](https://github.com/dotnet/SqlClient/pull/4577). |
| APIs | Follow [connection encryption information](https://github.com/dotnet/SqlClient/issues/2353) for implementation scope and the release notes for availability. [Async cancellation exceptions](https://github.com/dotnet/SqlClient/issues/26) and [async transaction begin/commit/rollback](https://github.com/dotnet/SqlClient/issues/113) are proposals, not current behavior guarantees. |

**Servicing is separate from 8.1 feature planning.** Follow the [6.1.9](https://github.com/dotnet/SqlClient/milestone/112), [7.0.5](https://github.com/dotnet/SqlClient/milestone/114), [7.1.3](https://github.com/dotnet/SqlClient/milestone/113), and [8.0.1](https://github.com/dotnet/SqlClient/milestone/115) milestones for fixes targeting each line. Check [GitHub Releases](https://github.com/dotnet/SqlClient/releases) before treating a patch as available.

## Engineering and contributor work

The [contributor guide](Contributor-Guide) and [migration guide](Migrating-from-System.Data.SqlClient) cover contributing to the driver and moving applications from System.Data.SqlClient. Repository work includes [CI/CD redesign](https://github.com/dotnet/SqlClient/pull/4655), [test coverage](https://github.com/dotnet/SqlClient/pull/4513), [YAML pipeline conversion](https://github.com/dotnet/SqlClient/pull/4252), [performance benchmarking](https://github.com/dotnet/SqlClient/pull/4519), and [automated triage](https://github.com/dotnet/SqlClient/pull/4659). A merged pipeline change is not evidence of an internal rollout.

Milestones reviewed December 11, 2026. See [all milestones](https://github.com/dotnet/SqlClient/milestones) for subsequent changes.
