# Microsoft.Data.SqlClient Roadmap

[Home](Home) / Versions and direction / Roadmap

> Plans are subject to change. Release versions and target dates are maintained in the linked trackers, not copied here. **Needs confirmation** means the scope or delivery commitment is not established by the available public evidence.

The Microsoft.Data.SqlClient roadmap describes priorities for improving SQL Server connectivity, performance, reliability, and developer experience. Priorities and timelines may change based on community feedback, engineering constraints, and business needs.

## Release Milestones

See [all milestones](https://github.com/dotnet/SqlClient/milestones) for the latest scope and dates. Follow each feature's linked issue or pull request for its current milestone assignment. A milestone assignment is a planning target, not a delivery commitment.

## Status Guide

| Status | Meaning |
| ------ | ------- |
| Preview available | Included in published preview release notes; not a claim of stable availability. |
| Implemented on main | Implementation or pipeline configuration has merged; does not establish production rollout or successful pipeline execution. |
| In development | An open implementation or preparatory PR provides evidence of ongoing work. |
| Planned | Tracked in a future milestone; delivery remains subject to change. |
| Needs confirmation | Retained from the previous roadmap, but current scope, activity, or delivery timing is not established by the reviewed evidence. |

## Performance and Reliability

| Feature | Status | Target / progress |
| ------- | ------ | ----------------- |
| Connection pool performance improvements | Preview available; follow-up fixes on main | [Published preview notes](https://github.com/dotnet/SqlClient/blob/main/release-notes/7.1/7.1.0-preview3.md#connection-pool-v2-feature-completeness) document V2 transaction support, warmup, pruning, replacement, reclamation, and diagnostics. The feature tracker [#3356](https://github.com/dotnet/SqlClient/issues/3356) is closed; further performance fixes merged in [#4543](https://github.com/dotnet/SqlClient/pull/4543). |
| Connection pool defaults and timeout budgeting | Planned | Making V2 the default is proposed in [#4589](https://github.com/dotnet/SqlClient/pull/4589), which remains open and marked **DO NOT MERGE**. [#4642](https://github.com/dotnet/SqlClient/issues/4642) tracks an overall connection-timeout budget by default. Neither proposal establishes a released default change. |
| Connection failover defaults | Planned | [#4494](https://github.com/dotnet/SqlClient/issues/4494) tracks deprecating Transparent Network IP Resolution and enabling MultiSubnetFailover by default. Treat these as proposed changes, not settings already applied to released drivers. |
| Performance benchmarking suite | Implemented on main; coverage expanding | Benchmark runners ([#4447](https://github.com/dotnet/SqlClient/pull/4447), [#4459](https://github.com/dotnet/SqlClient/pull/4459)) and Always Encrypted coverage ([#4502](https://github.com/dotnet/SqlClient/pull/4502)) have merged. |
| Phase 1: Unix async performance, including Linux MARS and thread starvation | Needs confirmation | [#422](https://github.com/dotnet/SqlClient/issues/422) remains open without a milestone. Related benchmarks do not establish a fix or delivery commitment for this broader priority. |
| Phase 2: Async usage analysis and optimization | Partial delivery; broader scope needs confirmation | [Published preview notes](https://github.com/dotnet/SqlClient/blob/main/release-notes/7.1/7.1.0-preview3.md#changed) include allocation improvements from [#4536](https://github.com/dotnet/SqlClient/pull/4536). Parallel connection-opening performance is tracked in a future milestone through [#601](https://github.com/dotnet/SqlClient/issues/601); the broader phase is not established as complete. |
| Async-friendly Always Encrypted | In development | [#3672](https://github.com/dotnet/SqlClient/issues/3672) tracks the overall feature. Open implementation work includes async enclave APIs ([#4541](https://github.com/dotnet/SqlClient/pull/4541)) and async key-store API usage ([#4585](https://github.com/dotnet/SqlClient/pull/4585)). Preparatory PRs and the parent feature have separate milestone assignments. |

## New Data Type Support

| Feature | Status | Target / progress |
| ------- | ------ | ----------------- |
| Vector subtype support: `float16` (`Half` on modern .NET) | In development | [#4501](https://github.com/dotnet/SqlClient/pull/4501) is assigned to a preview milestone. Preparatory tests have merged; the implementation remains open. The proposal handles .NET Framework separately because `System.Half` is unavailable there; final behavior remains subject to review. |

## Observability and Diagnostics

| Feature | Status | Target / progress |
| ------- | ------ | ----------------- |
| OpenTelemetry tracing | In development | [#2210](https://github.com/dotnet/SqlClient/issues/2210) is milestone-tracked. Preparatory work in [#3914](https://github.com/dotnet/SqlClient/pull/3914) is open; it is not the complete tracing implementation. |
| OpenTelemetry metrics | Planned | [#2211](https://github.com/dotnet/SqlClient/issues/2211) is milestone-tracked. Existing EventSource counters and pool tracing do not establish completion of OpenTelemetry metrics. |
| Logging improvements | Partial delivery; further work in development | Pool metrics/tracing parity and reduced disabled-trace allocations appear in [published preview notes](https://github.com/dotnet/SqlClient/blob/main/release-notes/7.1/7.1.0-preview3.md) ([#4504](https://github.com/dotnet/SqlClient/pull/4504), [#4528](https://github.com/dotnet/SqlClient/pull/4528)). Open preview-milestone work includes pool failure diagnostics ([#4590](https://github.com/dotnet/SqlClient/pull/4590)) and batch diagnostic payloads ([#4577](https://github.com/dotnet/SqlClient/pull/4577)). |
| Expose MSAL logging to applications | Planned | [#1846](https://github.com/dotnet/SqlClient/issues/1846) now has a milestone assignment. The feature remains open; follow the tracker for implementation and delivery updates. |
| Client and application identity telemetry | In development | [#3201](https://github.com/dotnet/SqlClient/issues/3201) tracks client-information telemetry. The related application-identity USERAGENT proposal ([#4632](https://github.com/dotnet/SqlClient/pull/4632)) remains open and milestone-tracked. |

## API Improvements

| Feature | Status | Target / progress |
| ------- | ------ | ----------------- |
| Expose connection encryption information | Planned | [#2353](https://github.com/dotnet/SqlClient/issues/2353) now has a preview milestone assignment. The proposed API would expose connection encryption information to applications. |
| Use `TaskCanceledException` rather than `SqlException` for async cancellation | Planned | [#26](https://github.com/dotnet/SqlClient/issues/26) now has a milestone assignment. This is a proposed breaking change to cancellation exception behavior, not a change to assume in existing releases. |
| Implement genuinely asynchronous transaction APIs, including `BeginTransactionAsync` | Planned | [#113](https://github.com/dotnet/SqlClient/issues/113) now has a milestone assignment for async begin/commit/rollback. This concerns genuinely asynchronous implementation, not merely inherited API availability. |

## Security and Architecture

| Feature | Status | Target / progress |
| ------- | ------ | ----------------- |
| Security hardening activities | Needs confirmation | Security hardening remains an ongoing priority. Additional scope and delivery commitments are not established by the linked public roadmap evidence. |
| AOT-safe authentication provider discovery | In development | [#4193](https://github.com/dotnet/SqlClient/issues/4193), [#4573](https://github.com/dotnet/SqlClient/pull/4573), and [#4670](https://github.com/dotnet/SqlClient/pull/4670) track discovery and provider-registry changes in a preview milestone. This work does not establish general NativeAOT compatibility for every authentication or deployment scenario. |

## AI and Developer Tooling

| Feature | Status | Target / progress |
| ------- | ------ | ----------------- |
| `System.Data.SqlClient` to `Microsoft.Data.SqlClient` migration through Modernize with Copilot | Needs confirmation | No matching public delivery tracker was identified in the reviewed material. Scope and availability remain unconfirmed. |
| Modernize the SqlClient repository with AI | Implemented examples; ongoing scope needs confirmation | Automated issue triage and subsequent workflow improvements have merged ([#4177](https://github.com/dotnet/SqlClient/pull/4177), [#4659](https://github.com/dotnet/SqlClient/pull/4659)). These establish concrete progress, not completion of the broader modernization effort. |

## Engineering and Infrastructure

These statuses describe changes in the repository, not operational acceptance or rollout of internal infrastructure.

| Feature | Status | Target / progress |
| ------- | ------ | ----------------- |
| CI/CD pipeline redesign | Substantial implementation on main; remaining scope needs confirmation | PR pipeline restructuring and OneBranch improvements have merged ([#4326](https://github.com/dotnet/SqlClient/pull/4326), [#4462](https://github.com/dotnet/SqlClient/pull/4462), [#4655](https://github.com/dotnet/SqlClient/pull/4655)). Confirm remaining migration and operational rollout separately. |
| Expand SQL Server test coverage | Implemented on main | CI/PR agent image changes merged in [#4513](https://github.com/dotnet/SqlClient/pull/4513). Consult the maintained CI configuration for the exact server matrix. |
| Runtime coverage and driver target frameworks | Runtime coverage implemented; new target planned | Windows/Linux runtime CI coverage expanded in [#4514](https://github.com/dotnet/SqlClient/pull/4514). A dedicated driver target is separately milestone-tracked in [#4238](https://github.com/dotnet/SqlClient/issues/4238); testing on a runtime does not establish a shipped implementation asset for it. |
| Convert traditional pipelines to YAML | Partial implementation; completion needs confirmation | The Kerberos YAML pipeline merged ([#4252](https://github.com/dotnet/SqlClient/pull/4252)). Legacy package-reference triggers were reduced ([#4647](https://github.com/dotnet/SqlClient/pull/4647)), but scheduled/release-branch usage remains. Confirm the remaining conversion inventory. |
| Performance benchmarking pipeline | Implemented on main | Baseline comparison, PR comparison, and switch A/B experiment pipelines have merged ([#4473](https://github.com/dotnet/SqlClient/pull/4473), [#4519](https://github.com/dotnet/SqlClient/pull/4519), [#4543](https://github.com/dotnet/SqlClient/pull/4543)). Confirm operational readiness separately. |

## Releases and Feedback

See [Releases and support](Releases-and-Support) for the official support-lifecycle guidance when selecting a driver release.

See [release notes](https://github.com/dotnet/SqlClient/blob/main/release-notes/README.md) for shipped changes and [GitHub Releases](https://github.com/dotnet/SqlClient/releases) for release assets. Contribution guidance is in [CONTRIBUTING.md](https://github.com/dotnet/SqlClient/blob/main/CONTRIBUTING.md) and the [contribution workflow](https://github.com/dotnet/SqlClient/blob/main/contributing-workflow.md). Share feedback through [GitHub issues](https://github.com/dotnet/SqlClient/issues).

---

**Source basis:** Milestone assignments checked against public GitHub metadata on September 11, 2026; historical implementation summaries use repository snapshot [f2310e93f](https://github.com/dotnet/SqlClient/commit/f2310e93f) and linked release notes. Repository changes do not establish operational rollout.
