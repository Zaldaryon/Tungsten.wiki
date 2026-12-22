# How It Works

Tungsten uses Harmony to patch selected Vintage Story server methods in memory. It does not modify game files. Removing the mod removes its patches.

## Where Tungsten reduces work

The active settings cover several areas:

- **Temporary collections:** reuse selected lists and collections in entity, block, event, chunk-loading, and physics paths.
- **Database pruning:** read the chunk fields needed by `/db prune`, index land claims by column, and skip remaining chunks in columns already marked to keep.
- **Player queries and broadcasts:** avoid iterator and closure work while preserving vanilla player order, result types, client filtering, and Harmony hooks.
- **Repeated TCP joins:** reuse the prepared server asset packet after the first compatible join. First joins, singleplayer, and custom connection types use the vanilla path.
- **Block entity packets:** reuse temporary serialization data for verified vanilla block entities on the main server thread. Modded block entities and off-thread calls use the vanilla path.
- **World generation and registries:** reduce selected array and bit access work, and compact registry dictionaries after mod loading.

The exact settings and their current configuration keys are listed in the [README](https://github.com/Zaldaryon/Tungsten#optimization-catalog-19).

## Startup checks

Tungsten checks patched methods against known signatures before enabling the related paths. On Vintage Story 1.22.0 through 1.22.8, the release build validates 46 rules. If a target method does not match, Tungsten can leave that optimization disabled and report why in the server log.

The `/tungsten` status command shows configured settings, patch status, and runtime circuit-breaker health. A setting can be configured on but skipped or pending at startup, so check its patch status as well as its configuration value.

## Runtime fallback

Some optimized paths use a runtime circuit breaker. If a guarded path throws an exception, Tungsten disables that path in memory and returns future calls to vanilla behavior. Optimizations also check for some overlapping Harmony patches and use vanilla paths when their safety conditions are not met.

Tungsten cannot prevent every interaction with another mod. If a conflict is reported, check the server log and disable the specific overlapping optimization if needed.

## Performance expectations

The v1.3.8 benchmarks used isolated server fixtures on Vintage Story 1.22.7. They measured database pruning, repeated warm-join packet sends, and block entity packet serialization. Results describe those operations, not an expected overall tick-time or frame-rate change. Server activity, world data, and installed mods affect results.
