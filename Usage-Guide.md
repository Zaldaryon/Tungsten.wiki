# Usage Guide

## Installation

1. Download the latest zip from [GitHub Releases](https://github.com/Zaldaryon/Tungsten/releases) or [Mod DB](https://mods.vintagestory.at/tungsten).
2. Drop it into your `VintagestoryData/Mods/` folder. Don't unzip it.
3. Start (or restart) the server.

That's it. All 24 optimizations are enabled by default and there's nothing to configure unless you want to.

Tungsten is server-side only. Clients connecting to your server don't need it installed.

## Verifying it loaded

After starting the server, check the log for this line:

```
[Tungsten] Initialized (24/24 optimizations enabled)
```

If you see `24/24`, everything is working. If a number is lower, it means some optimizations couldn't be applied — the log will tell you which ones and why. The server runs fine either way.

You might also see this warning:

```
[Tungsten] [ILSignatureManifest] No built-in manifest for game version X.Y.Z. Validation will be disabled...
```

This is normal after a game update. It means Tungsten skipped its optional IL hash validation because the hashes haven't been updated for the new game version yet. All optimizations still work — the validation is just an extra safety layer.

## Commands

All commands require `controlserver` privilege. You can run them from the server console or in-game chat.

### `/tungsten`

Shows the full status dashboard. Example output:

```
Tungsten v1.3.2 - Optimizations:
entitylistreuse: ON | blocklistreuse: ON
getdropslistreuse: ON
eventmanagerlistreuse: ON | chunkloadingoptimization: ON
chunkunloadingoptimization: ON | entitysimulationoptimization: ON
cookingcontaineroptimization: ON | containeroptimization: ON
gridrecipeoptimization: ON | propickreadingoptimization: ON
sendplayerentitydeathsoptimization: ON
physicsmanagerlistoptimization: ON | physicsmanagermethodlistoptimization: ON | servermainlinqoptimization: ON
placeholderoptimization: ON | wildcardfastmatchoptimization: ON
getentitiesaroundoptimization: ON | entitydespawnpacketoptimization: ON
recipebaselinqoptimization: ON
broadcastlinqoptimization: ON | bulkentityattributespacketoptimization: ON
classregistryfrozenoptimization: ON | getplayersaroundoptimization: ON

Memory: AdvancedMonitoring=OFF, Trimming=ON, LifecycleReset=ON, PoolConcurrent=ON, PoolCtorCache=ON, RuntimeCB=ON, ILManifest=ON, Capacity=200, ThreadLocals=24
Runtime: All keys healthy
BenchmarkHarness: OFF
FrameProfiler: OFF
```

The `Runtime: All keys healthy` line is the important one — it means no circuit breaker has tripped. If an optimization hit a runtime error, you'd see something like `Runtime: 1 disabled (gridrecipeoptimization: self-check mismatch)`.

### `/tungsten <optimization> on|off`

Toggle a specific optimization. The name matches what you see in the status output.

```
/tungsten gridrecipeoptimization off
→ Optimization 'gridrecipeoptimization' set to OFF.
  ⚠️ SERVER RESTART REQUIRED for changes to take effect.
```

```
/tungsten gridrecipeoptimization on
→ Optimization 'gridrecipeoptimization' set to ON.
  ⚠️ SERVER RESTART REQUIRED for changes to take effect.
```

The change is saved to config immediately, but the actual patching only happens at startup.

### `/tungsten all on|off`

Toggle every optimization at once.

```
/tungsten all off
→ All optimizations set to OFF.
  ⚠️ SERVER RESTART REQUIRED for changes to take effect.
```

Useful for A/B testing — run with all off, restart, measure, then turn all on again.

### `/tungsten reload`

Reloads `tungsten.json` from disk. Useful if you edited the file by hand.

```
/tungsten reload
→ Config reloaded. Check server log for details.
```

Only runtime-safe settings take effect immediately (monitoring, circuit breaker, benchmark harness). Optimization toggles still need a restart.

### `/tungsten stats`

Shows server statistics at a glance:

```
/tungsten stats
→ Tungsten Statistics:
    Threads: 42
    Memory: 847 MB
    ThreadLocal Instances: 24
    GC Gen0: 1523, Gen1: 412, Gen2: 18
    Advanced Statistics: OFF
  See server log for detailed statistics.
```

The GC counts are cumulative since server start. Lower Gen0 growth over time = less garbage being created = Tungsten doing its job.

### `/tungsten stats on|off`

Enables detailed allocation tracking. When on, Tungsten logs a statistics report to the server log every 30 seconds with per-optimization metrics.

```
/tungsten stats on
→ Advanced statistics enabled. Statistics will be logged every 30 seconds.
```

Check the server log for the detailed output. Turn off with `/tungsten stats off` when you're done — it adds a small amount of overhead.

### `/tungsten frameprofiler on|off [threshold]`

Hooks into the vanilla frame profiler to log slow server ticks.

```
/tungsten frameprofiler on
→ FrameProfiler slow-tick logging enabled (threshold 40 ms).

/tungsten frameprofiler on 60
→ FrameProfiler slow-tick logging enabled (threshold 60 ms).

/tungsten frameprofiler off
→ FrameProfiler disabled.
```

When a tick exceeds the threshold, the profiler breakdown gets written to the server log. Helps identify what's actually causing lag — whether it's entity ticks, chunk generation, network, etc.

### `/tungsten benchmarkharness on|off`

Starts a timed performance sampling session.

```
/tungsten benchmarkharness on
→ BenchmarkHarness enabled (applied immediately).
```

The harness collects server performance samples at regular intervals (default: every 5 seconds for 10 minutes). Results go to the server log. See the [Benchmarking](#benchmarking) section below for how to use this properly.

## Configuration

Config file: `VintagestoryData/ModConfig/tungsten.json`

Created automatically on first startup. Here's what a default config looks like:

```json
{
  "EnableEntityListReuse": true,
  "EnableBlockListReuse": true,
  "EnableGetDropsListReuse": true,
  "EnableEventManagerListReuse": true,
  "EnableChunkLoadingOptimization": true,
  "EnableChunkUnloadingOptimization": true,
  "EnableEntitySimulationOptimization": true,
  "EnableCookingContainerOptimization": true,
  "EnableContainerOptimization": true,
  "EnableGridRecipeOptimization": true,
  "EnablePropickReadingOptimization": true,
  "EnableSendPlayerEntityDeathsOptimization": true,
  "EnablePlaceholderOptimization": true,
  "EnableWildcardFastMatchOptimization": true,
  "EnablePhysicsManagerListOptimization": true,
  "EnablePhysicsManagerMethodListOptimization": true,
  "EnableServerMainLinqOptimization": true,
  "EnableGetEntitiesAroundOptimization": true,
  "EnableEntityDespawnPacketOptimization": true,
  "EnableRecipeBaseLinqOptimization": true,
  "EnableBroadcastLinqOptimization": true,
  "EnableBulkEntityAttributesPacketOptimization": true,
  "EnableClassRegistryFrozenOptimization": true,
  "EnableGetPlayersAroundOptimization": true,
  "EnableAdvancedMonitoring": false,
  "EnableCapacityTrimming": true,
  "EnableThreadLocalLifecycleReset": true,
  "EnableReusableCollectionPoolConcurrentOptimization": true,
  "EnableReusableCollectionPoolConstructorCacheOptimization": true,
  "EnableUnifiedRuntimeCircuitBreaker": true,
  "EnableIlSignatureManifestValidation": true,
  "EnableBenchmarkHarness": false,
  "EnableFrameProfiler": false,
  "FrameProfilerSlowTickThreshold": 40,
  "ObjectPoolMaxSize": 32,
  "ObjectPoolShrinkIntervalSeconds": 60,
  "TargetCollectionCapacity": 200,
  "TrimCheckInterval": 5000,
  "BenchmarkProfile": "default",
  "BenchmarkVariant": "A",
  "BenchmarkSessionDurationSeconds": 600,
  "BenchmarkSampleIntervalMs": 5000
}
```

### What applies immediately vs. needs restart

**Immediate** (no restart needed):
- `EnableAdvancedMonitoring`
- `EnableUnifiedRuntimeCircuitBreaker`
- `EnableBenchmarkHarness`
- `EnableFrameProfiler`

**Restart required:**
- All 24 optimization toggles
- Pool/memory tuning settings

### Tuning knobs

You generally don't need to touch these, but if you're running a large server:

| Setting | Default | What it controls |
|---------|---------|-----------------|
| `ObjectPoolMaxSize` | 32 | Max objects kept in each reuse pool |
| `ObjectPoolShrinkIntervalSeconds` | 60 | How often pools release excess objects |
| `TargetCollectionCapacity` | 200 | Pre-allocated capacity for reused lists |
| `TrimCheckInterval` | 5000 | How often (ms) to check if lists grew too large |
| `FrameProfilerSlowTickThreshold` | 40 | Tick duration (ms) that triggers a slow-tick log entry |

If you're seeing high memory usage from Tungsten (unlikely), try lowering `ObjectPoolMaxSize` and `TargetCollectionCapacity`. If you're seeing frequent list resizing in the advanced stats, try raising `TargetCollectionCapacity`.

## Testing and measuring impact

### Quick test: GC comparison

The simplest way to see Tungsten's effect:

1. Start the server, let it run for a few minutes with players online
2. Run `/tungsten stats` and note the GC Gen0 count
3. Wait 5 minutes, run `/tungsten stats` again
4. Calculate Gen0 collections per minute

Then:

5. Run `/tungsten all off`, restart the server
6. Repeat steps 1-4

With Tungsten active, you should see noticeably fewer Gen0 collections per minute, especially during active gameplay (building, crafting, exploring).

### Detailed test: advanced monitoring

1. Run `/tungsten stats on`
2. Play normally for 10-15 minutes
3. Check the server log — you'll see periodic reports showing how many allocations each optimization is saving

### A/B benchmarking

For a more rigorous comparison:

1. Edit `tungsten.json`, set `BenchmarkVariant` to `"A"`
2. Start server with all optimizations on
3. Run `/tungsten benchmarkharness on`
4. Play normally for 10 minutes (the session auto-stops)
5. Run `/tungsten all off`, set `BenchmarkVariant` to `"B"`, restart
6. Run `/tungsten benchmarkharness on` again, play for 10 minutes
7. Compare the A and B results in the server log

The harness samples tick duration, GC pressure, and memory usage at regular intervals, giving you a statistical comparison.

### What to look for in logs

**Healthy server with Tungsten:**
```
[Tungsten] Initialized (24/24 optimizations enabled)
```
No warnings after startup, `Runtime: All keys healthy` in `/tungsten`.

**Optimization auto-disabled at runtime:**
```
[Tungsten] [WildcardFastMatchOptimization] Disabled and falling back to vanilla: runtime exception
```
This means the circuit breaker caught a problem and disabled that one optimization. The server keeps running normally using the vanilla code path. Report this as a bug if you see it.

**Optimization skipped at startup:**
```
[Tungsten] [GridRecipeOptimizer] Could not find RecipeBase type
```
This means the game's internals changed and the optimization can't find its target. Usually happens after a game update before Tungsten is updated to match.

## Diagnostics (v1.3.2)

Per-optimization measurement system. Proves each optimization is working and quantifies its impact.

### Quick start

```
/tungsten diag all on
```

Counters start collecting. Auto-dumps to server log every 5 minutes. To see results immediately:

```
/tungsten diag all dump
```

### Commands

| Command | What it does |
|---|---|
| `/tungsten diag` | List all modules and their state |
| `/tungsten diag all on` | Enable all counters |
| `/tungsten diag all off` | Disable all (zero overhead) |
| `/tungsten diag all dump` | Print all enabled counters |
| `/tungsten diag all reset` | Zero all counters |
| `/tungsten diag <opt> dump` | Dump a specific module |

### Reading the output

```
=== [Tungsten] Diagnostic: getentitiesaround ===
[Tungsten/diag] total=100828 reused=100828 recursionFallbacks=0 reuseRate=100.0%
[Tungsten/diag] rate=336.1/s over 300s | GC saved ~2.308 MB
=== end diag ===
```

- **total**: how many times the optimization was invoked
- **reuseRate**: percentage of calls that successfully reused (vs fallback to new alloc)
- **rate**: calls per second since diagnostics were enabled
- **GC saved**: estimated bytes not sent to garbage collector

### Expected values (singleplayer, ~20 entities)

| Optimization | Expected rate | Notes |
|---|---|---|
| getentitiesaround | 300-600/s | Always active with loaded entities |
| physicsmanagerlist | 145-150/s | Always active |
| chunkloading | 100-145/s | Active during exploration |
| servermainlinq | 60/s | Always active |
| cookingcontainer | 30-65/s | Requires active firepits |
| entitylistreuse | 30-33/s | Always active |
| All others | 0-5/s | Event-driven or multiplayer-only |

## Troubleshooting

**Server won't start after installing Tungsten**
- Make sure you're running Vintage Story 1.22.0 or newer
- Check that the zip is in the Mods folder, not unzipped

**Some optimizations show OFF but I didn't disable them**
- Another mod might be patching the same methods. Check the server log for Harmony conflict warnings.
- The circuit breaker might have disabled them at runtime. Run `/tungsten` and check the Runtime line.

**I want to isolate a problem to a specific optimization**
- Run `/tungsten all off`, restart
- Enable one optimization at a time, restarting each time, until you find the one causing issues
- Report it with the server log

**Config file has old settings from a previous version**
- Normal. Tungsten rewrites the config on startup, removing obsolete settings automatically.

## Compatibility

Tungsten works with most mods. The only potential issue is if another mod uses Harmony to patch the exact same vanilla methods. In that case, one of the patches might not apply — Tungsten logs a warning and keeps running with the remaining optimizations.

| Mod | What happens |
|-----|-------------|
| **[Synergy](https://mods.vintagestory.at/synergy)** | Fully compatible. Synergy auto-detects Tungsten's patches on `TickEntities` and `SendTrackedEntitiesStateChanges` and skips its own overlapping optimizations. Both mods work correctly together — Tungsten handles allocation reuse, Synergy handles entity activation range, collision fast-path, pathfinding, and network optimizations. |
| **[OptiTime](https://mods.vintagestory.at/optitime)** | Fully compatible. OptiTime is client-side only, Tungsten is server-side only. No overlap. |

If you run into a conflict with another mod, you can disable the specific Tungsten optimization that overlaps and keep everything else active.
