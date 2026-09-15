# Connection Pool V2 performance results

[Home](Home) / [Feature guides](Feature-Recipes)

Connection Pool V2 is a channel-based pool implementation available in Microsoft.Data.SqlClient 7.1.0. Set the switch at application startup, before opening any database connections:

```csharp
AppContext.SetSwitch(
    "Switch.Microsoft.Data.SqlClient.UseConnectionPoolV2",
    true);
```

Pool V2 remains opt-in throughout the 7.x release band. Set the switch to `false` and restart the application to return to the legacy pool.

## Results at a glance

| Benchmark | Linux | Windows |
| --- | ---: | ---: |
| Cold-start ramp, synchronous | Up to 5.4x faster | Up to 9.8x faster |
| Cold-start ramp, asynchronous | Up to 6.6x faster | Up to 9.6x faster |
| Rapid-fire open/close, synchronous | Up to 7.0x faster | Up to 1.18x faster |
| Rapid-fire open/close, asynchronous | Up to 6.2x faster | Up to 1.17x faster |

Speedup is calculated independently on each platform as `legacy mean / Pool V2 mean`. Values above 1.0x mean Pool V2 is faster; absolute milliseconds should not be compared across Linux and Windows.

## Cold-start connection ramp

The cold-start tests clear the pool, then time `N` concurrent callers that open and hold exactly `N` physical connections until every open completes. The measured time includes caller creation, connection creation, synchronization, and returning connections to the pool; pool clearing and setup are excluded. Tests cover 10, 25, 50, and 100 concurrent callers with `Max Pool Size=200`.

### Synchronous callers

[![Synchronous cold-start benchmark comparing the legacy pool and Pool V2 on Linux and Windows at 10, 25, 50, and 100 concurrent callers.](images/connection-pool-v2/01-cold-start-sync.svg)](images/connection-pool-v2/01-cold-start-sync.svg)

Synchronous callers use dedicated threads and `Open()`. At 100 callers on Linux, the mean time fell from 630.1 ms to 117.5 ms, a 5.4x speedup.

### Asynchronous callers

[![Asynchronous cold-start benchmark comparing the legacy pool and Pool V2 on Linux and Windows at 10, 25, 50, and 100 concurrent callers.](images/connection-pool-v2/02-cold-start-async.svg)](images/connection-pool-v2/02-cold-start-async.svg)

Asynchronous callers use tasks and `OpenAsync()`. At 100 callers on Linux, the mean time fell from 604.1 ms to 92.0 ms, a 6.6x speedup.

## Rapid-fire open and close

The rapid-fire tests use a fully pre-warmed pool and repeatedly check out and immediately return connections. They measure a zero-hold-time case for the hot acquire, return, and waiter-handoff paths.

### Synchronous callers

[![Synchronous rapid-fire open and close benchmark comparing the legacy pool and Pool V2 on Linux and Windows.](images/connection-pool-v2/03-rapid-fire-sync.svg)](images/connection-pool-v2/03-rapid-fire-sync.svg)

### Asynchronous callers

[![Asynchronous rapid-fire open and close benchmark comparing the legacy pool and Pool V2 on Linux and Windows.](images/connection-pool-v2/04-rapid-fire-async.svg)](images/connection-pool-v2/04-rapid-fire-async.svg)

## Full benchmark results

The complete result set contains 68 matching benchmark and parameter rows for Linux and Windows. Click the chart to open its full-resolution SVG.

[![Complete ordered connection-pool benchmark results comparing the legacy pool and Pool V2 on Linux and Windows.](images/connection-pool-v2/05-full-benchmark-results.svg)](images/connection-pool-v2/05-full-benchmark-results.svg)

## Methodology and test coverage

### Comparison method

- Each benchmark runs in separate processes with `UseConnectionPoolV2=false` for the legacy pool and `true` for Pool V2, because pool selection is cached for the process.
- Legacy and Pool V2 benchmark units run back to back on the same platform and reserved CPU set.
- BenchmarkDotNet uses the in-process MediumRun job on `net9.0` with Server GC, `MemoryDiagnoser`, and `ThreadingDiagnoser`.
- Slowdowns greater than 10% were rerun for three total passes and reported only when reproduced in a strict majority.

### Perf lab environment

| Setting | Value |
| --- | --- |
| Platforms | Separate Linux and Windows client runs in the internal SqlClient performance lab on Azure Dedicated Hosts. |
| Windows run | [Azure DevOps build 170431](https://sqlclientdrivers.visualstudio.com/ADO.Net/_build/results?buildId=170431&view=ms.vss-build-web.run-extensions-tab). |
| Linux run | Previously supplied Linux comparison using the matching parameter matrix. |
| CPU isolation | The harness pins the benchmark client and SQL Server to disjoint CPU sets supplied by the perf-lab template. |
| Runtime | `net9.0`, Release configuration, Server GC. |
| SQL Server | The perf-lab SQL instance and `sqlclient-perf-db` database. Each build records exact CPU topology, SQL version, MAXDOP, memory, affinity, and tempdb layout in its diagnostics artifact. |

### What each pool benchmark measures

| Benchmark | Parameters in this run | Measured workload |
| --- | --- | --- |
| `ColdStartRamp` / `ColdStartRampAsync` | Connections 10/25/50/100; max pool 200 | Clears the pool, opens the requested number of physical connections, and holds each until all callers connect. Measures cold startup and scale-out; sync uses dedicated threads and async uses tasks. |
| `RapidFireOpenCloseSync` / `Async` | Parallelism 10/50; max pool 50/100 | Uses a fully pre-warmed pool and repeatedly checks connections out and returns them immediately. This is a zero-hold-time worst case for hot acquire/return and waiter-handoff paths. |
| `RapidOpenCloseSingleThread` / `Async` | 1,000 operations; pool depths 1/10/100 | Runs repeated checkout/return on one caller with no contention. Isolates per-operation pool overhead and reuse-locality differences between LIFO and FIFO idle-connection ordering. |
| `SteadyStateOpenQueryClose` variants | Parallelism 50; max pool 10/25/50/100/200; 20 operations per worker | Uses a pre-warmed pool for open, `SELECT 1`, and close loops. Pool sizes above, equal to, and below demand separate hot-path throughput from waiter back-pressure; variants use sync, async, or dedicated threads. |
| `SaturatedSyncOpenOnThreadPool` | Parallelism 50; pool 10; worker floors 4/16/32/128 | Runs blocking `Open` calls on thread-pool threads against a saturated pool. Sweeping the minimum worker count exposes continuation starvation and thread-injection sensitivity. |
| `RandomizedHoldAndQuery` | Parallelism 10/50; max pool 50/100 | Holds each checkout for a random 0-50 ms and executes a small query about half the time. Represents mixed application hold times. |
| `MixedSyncAsyncContention` | Parallelism 10/50; max pool 50/100 | Splits workers between sync and async open/query/close loops to exercise both checkout paths against the same pool. |
| `MultiCommandReuse` | Parallelism 10/50; max pool 50/100 | Checks out once per worker and executes 5-15 sequential commands before returning the connection. Models multi-step ORM or unit-of-work usage. |
| `PoolExhaustionRecovery` | Parallelism 10/50; max pool 50/100 | Starts at least twice as many tasks as the pool can serve, runs a query, and holds connections for 10-100 ms. Measures queued-waiter back-pressure and recovery. |
| `BurstyTrafficPattern` | Parallelism 10/50; max pool 50/100 | Runs five waves of concurrent checkouts, each executing 1-5 queries, with a short pause between waves. Models clustered request traffic. |
| `OpenConnectionsConcurrently` | Concurrent opens 10/50/100; pooling enabled | Starts many `OpenAsync` calls together and disposes each connection after it opens. Measures concurrent connection acquisition with pooling enabled. |
| `OpenConnection` / `OpenAsyncConnection` | Pooling enabled; MARS on/off | Measures the basic sync and async pooled-open API path for a single connection, with and without Multiple Active Result Sets. |
