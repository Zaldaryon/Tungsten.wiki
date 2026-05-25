# How It Works

Tungsten uses [Harmony](https://github.com/pardeike/Harmony) to patch vanilla server methods at startup. It doesn't change any game files — patches are applied in memory and disappear when the mod is removed.

## The core idea

The Vintage Story server allocates thousands of temporary lists, hash sets, and arrays every minute during normal operation. Most of these are created, used once, and immediately become garbage for the GC to clean up. Tungsten replaces these allocations with reusable instances stored in `ThreadLocal<T>` fields, so the same list gets cleared and reused instead of creating a new one each time.

This matters because:
- Every allocation adds pressure to the .NET garbage collector
- GC pauses cause tick spikes (the "lag" players feel)
- Reducing allocations means fewer and shorter GC pauses

## What each optimization does

### List reuse optimizations (1-4)

These target methods that allocate `new List<T>()` on every call in hot paths:

- **EntityListReuse** — `ServerSystemEntitySimulation.TickEntities` and `SendEntityDespawns` allocate 4 lists per tick for tracking entity despawns. Tungsten reuses them via ThreadLocal storage.
- **BlockListReuse** — `ServerSystemBlockSimulation.HandleDirtyAndUpdatedBlocks` allocates 3 `List<BlockPos>` every 100ms for tracking modified blocks. During heavy building this adds up fast.
- **GetDropsListReuse** — `Block.GetDrops` allocates 2 lists every time a block is broken.
- **EventManagerListReuse** — `EventManager.TriggerGameTick` copies the delayed-callback key set into a new list every tick.

### Chunk optimizations (5-6)

- **ChunkLoadingOptimization** — `ServerSystemSupplyChunks` allocates lists and hash sets when queuing chunk generation requests and deleting chunks.
- **ChunkUnloadingOptimization** — `ServerSystemUnloadChunks` allocates 12 collections across 5 methods during chunk save/unload cycles. This is the most allocation-heavy area in the chunk system.

### Gameplay optimizations (7-11)

- **EntitySimulationOptimization** — Fallback for EntityListReuse. If the primary patch fails, this simpler version takes over.
- **CookingContainerOptimization** — `BlockCookingContainer.GetCookingStacks` allocates a list every time cooking slots are scanned.
- **ContainerOptimization** — `BlockEntityContainer.GetNonEmptyContentStacks` allocates a list on every inventory scan.
- **GridRecipeOptimization** — `RecipeBase.MatchesShapeLess` allocates 2 lists per shapeless recipe match attempt. On servers with many recipes, this gets called thousands of times during crafting.
- **PropickReadingOptimization** — `DiscDepositGenerator.oreBearingBlockQuantityRelative` allocates a hash set and recalculates bearing blocks on every propick use. Tungsten reuses the hash set and caches the bearing block lookup.

### Networking optimizations (12-15)

- **SendPlayerEntityDeathsOptimization** — Replaces a LINQ `.Where().ToList()` chain with a reusable pooled list.
- **PhysicsManagerListOptimization** — `PhysicsManager.BuildClientList` allocates a new client list every tick.
- **PhysicsManagerMethodListOptimization** — `PhysicsManager.SendPositionsAndAnimations` and `SendTrackedEntitiesStateChanges` allocate 4 lists per tick for position/animation packets.
- **ServerMainLinqOptimization** — `ServerMain.AllOnlinePlayers` and `AllPlayers` use LINQ queries that allocate multiple iterator objects on every access. Tungsten replaces them with direct dictionary iteration using compiled expression trees.

### Pattern matching optimizations (16-17)

- **PlaceholderOptimization** — `RegistryObject.FillPlaceHolder` does N regex passes for N placeholders. Tungsten replaces this with a single-pass scanner using `ReadOnlySpan<char>` and a lazy `StringBuilder`. Includes a startup self-check that compares results against vanilla for the first 128 calls.
- **WildcardFastMatchOptimization** — `WildcardUtil.fastMatch` for `@` (regex) patterns. Vanilla creates a new `Regex` object on every call. Tungsten maintains a compiled regex cache with LRU eviction (max 2048 entries). Vanilla 1.22 already handles `*` wildcard patterns efficiently, so Tungsten only intercepts `@` patterns.

### Entity queries and recipe LINQ (18-20)

- **GetEntitiesAroundOptimization** — `GameMain.GetEntitiesAround` allocates a `new List<Entity>()` on every call (~300-450 calls/sec on active servers). Tungsten reuses the intermediate list via ThreadLocal with a recursion guard for safe composition. The `.ToArray()` return remains unchanged — callers always get a fresh array.
- **EntityDespawnPacketOptimization** — `ServerPackets.GetEntityDespawnPacket` uses 3 separate `.Select().ToArray()` LINQ chains, iterating the despawn list 3 times. Tungsten replaces this with a single-pass loop that fills 3 pre-allocated arrays in one iteration.
- **RecipeBaseLinqOptimization** — `RecipeBase.MergeStacks` and `RecipeBase.MatchWildcardIngredients` use LINQ iterators (`Select`, `OfType`, `Where`) that allocate 2-3 iterator objects per call. Tungsten replaces both with direct for-loops. Complements GridRecipeOptimization which handles the list allocations in the parent `MatchesShapeLess` method.

### Broadcast, packets, and registry compaction (21-24)

- **BroadcastLinqOptimization** — `ServerMain.BroadcastArbitraryPacket` (byte[] overload) and `BroadcastArbitraryUdpPacket` use `skipPlayers.Any(plr => plr?.ClientId == client.Id)` on every iteration of the client loop, allocating a closure and enumerator each time. Tungsten replaces this with a simple for-loop over the params array. Zero allocations per broadcast call.
- **BulkEntityAttributesPacketOptimization** — `ServerPackets.GetBulkEntityAttributesPacket` allocates a new `Packet_BulkEntityAttributes` and `Packet_Server` wrapper on every call (~200-400 calls/sec on busy servers). Tungsten reuses these wrapper objects via ThreadStatic fields. The actual data arrays (ToArray) are still allocated since the network serializer consumes them.
- **ClassRegistryFrozenOptimization** — After all mods finish loading, the game's ClassRegistry contains 19+ dictionaries that were bulk-filled during startup. These dictionaries have excess internal capacity from growth during loading. Tungsten calls `TrimExcess()` on all of them to compact their hash tables, reducing memory waste and improving cache locality for the thousands of registry lookups that happen during gameplay.
- **GetPlayersAroundOptimization** — `ServerMain.GetPlayersAround` allocates a `new List<IPlayer>()` and calls `.ToArray()` on every invocation. Called by `AiTaskBellAlarm` during temporal storms and potentially by mods. Tungsten reuses the intermediate list via ThreadLocal with a recursion guard (same pattern as GetEntitiesAround).

## Safety model

Tungsten is designed to never break your server, even if something goes wrong.

### At startup

Each optimization tries to apply its Harmony patch. If the target method doesn't exist, has a different signature, or the IL structure doesn't match expectations, the patch simply isn't applied. The optimization stays disabled and the vanilla code runs as normal.

### At runtime

Optimizations that use prefix replacements (PlaceholderOptimization, WildcardFastMatch, ServerMainLinq) are wrapped in a circuit breaker. If the optimized code throws an exception, the circuit breaker disables that specific optimization and all future calls go through the vanilla path. No crash, no data loss.

### IL signature validation

Tungsten can optionally validate that the methods it patches haven't changed since the last known-good version. If a game update changes a method's IL bytecode, the affected optimization is auto-disabled before patching. This prevents applying patches to code that might have changed in incompatible ways.

### ThreadLocal lifecycle

All reusable collections are stored in `ThreadLocal<T>` instances tracked by a central registry. When the mod unloads (server shutdown or reload), all ThreadLocal instances are properly disposed to prevent resource leaks.

## Technical details

### Patching technique

Most optimizations use Harmony **IL transpilers** to find `Newobj` instructions (where `new List<T>()` is called) and replace them with `Call` instructions to static methods that return a cleared reusable instance. This is a compile-time transformation — the replacement happens once at mod load, not on every call.

A few optimizations use Harmony **prefixes** to completely replace method bodies (ServerMainLinq, Placeholder, WildcardFastMatch). These check a disabled flag on every call, so the circuit breaker can fall back to vanilla instantly.

### Thread safety

All reusable collections use `ThreadLocal<T>` storage, so each thread gets its own instance. No locking, no contention. The `ReusableCollectionPool` provides a type-erased pooling layer for cases where the generic type isn't known at compile time.

### Memory management

Reused collections can grow over time if a particular call site processes unusually large data sets. Tungsten periodically checks collection capacities and trims them back to the configured target (`TargetCollectionCapacity`, default 200) to prevent unbounded memory growth.

## Built-in Diagnostics (v1.3.2)

Tungsten includes a per-optimization diagnostic system that proves each optimization is actively intercepting calls and avoiding work. Each of the 24 optimizations has a dedicated counter module with:

- **Zero cost when disabled** — single `volatile bool` check (<1ns)
- **Thread-safe counters** — `Interlocked.Increment` (~3ns per operation)
- **Auto-dump** — writes all counters to server log every 5 minutes when enabled
- **Per-module control** — enable/disable/dump/reset individually

### Usage

```
/tungsten diag all on        — enable all counters (auto-dumps every 5 min)
/tungsten diag all dump      — immediate dump to chat + server log
/tungsten diag <opt> dump    — dump a specific module
/tungsten diag all off       — disable (zero overhead)
/tungsten diag all reset     — zero all counters
```

### What the counters measure

Each module tracks the metric most relevant to its optimization type:
- **List reuse**: reuse count, fallback count, reuse rate %
- **LINQ elimination**: calls intercepted (iterator allocations avoided)
- **Packet optimization**: packets built, wrapper reuse rate %
- **Cache optimization**: lookups, cache hits, hit rate %
- **All modules**: rate per second, elapsed time, estimated GC savings in MB

### Real measurements (singleplayer, 3 minutes)

| Optimization | Rate | Impact |
|---|---|---|
| GetEntitiesAround | 566/s | 100% reuse, 2.7 MB GC saved |
| PhysicsManagerList | 149/s | 0.8 MB GC saved |
| ChunkLoading | 142/s | 27K allocs avoided |
| ServerMainLinq | 61/s | 11K LINQ iterators eliminated |
| CookingContainer | 38/s | 7K allocs avoided |
| EntityListReuse | 32/s | 100% reuse, zero fallbacks |
| BulkEntityAttributesPacket | 5/s | 100% wrapper reuse |
| RecipeBaseLinq | 4/s | 778 iterators eliminated |
| GridRecipe | 2/s | 389 matches optimized |
| Container | 1.2/s | 230 allocs avoided |

**Extrapolated**: ~4M allocations avoided per hour on a multiplayer server with 10 players.
