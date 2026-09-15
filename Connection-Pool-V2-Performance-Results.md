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

![Synchronous cold-start benchmark comparing the legacy pool and Pool V2 on Linux and Windows at 10, 25, 50, and 100 concurrent callers.](images/connection-pool-v2/01-cold-start-sync.png)

Synchronous callers use dedicated threads and `Open()`. At 100 callers on Linux, the mean time fell from 630.1 ms to 117.5 ms, a 5.4x speedup.

### Asynchronous callers

![Asynchronous cold-start benchmark comparing the legacy pool and Pool V2 on Linux and Windows at 10, 25, 50, and 100 concurrent callers.](images/connection-pool-v2/02-cold-start-async.png)

Asynchronous callers use tasks and `OpenAsync()`. At 100 callers on Linux, the mean time fell from 604.1 ms to 92.0 ms, a 6.6x speedup.

## Rapid-fire open and close

The rapid-fire tests use a fully pre-warmed pool and repeatedly check out and immediately return connections. They measure a zero-hold-time case for the hot acquire, return, and waiter-handoff paths.

### Synchronous callers

![Synchronous rapid-fire open and close benchmark comparing the legacy pool and Pool V2 on Linux and Windows.](images/connection-pool-v2/03-rapid-fire-sync.png)

### Asynchronous callers

![Asynchronous rapid-fire open and close benchmark comparing the legacy pool and Pool V2 on Linux and Windows.](images/connection-pool-v2/04-rapid-fire-async.png)

## Test methodology

- Each benchmark runs in separate processes with `UseConnectionPoolV2=false` for the legacy pool and `true` for Pool V2, because pool selection is cached for the process.
- Legacy and Pool V2 benchmark units run back to back on the same platform and reserved CPU set.
- BenchmarkDotNet uses the in-process MediumRun job on `net9.0` with Server GC, `MemoryDiagnoser`, and `ThreadingDiagnoser`.
- Slowdowns greater than 10% were rerun for three total passes and reported only when reproduced in a strict majority.
- Linux and Windows virtual machines use SQL Server instances on the same machine to reduce network variability. Results will vary with workload and network latency.

Pool V2 is intended to make concurrent connection establishment and hot pool operations more efficient. Evaluate it with the same package version, workload, connection string, and environment you use for the legacy pool.
