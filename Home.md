# Tungsten

Server-side allocation reduction and GC optimization mod for Vintage Story. Reuses temporary lists, arrays, and collections in hot paths to reduce garbage collection pauses.

**Current version: v1.3.2** — For Vintage Story 1.22.0+

## What it does
- Entity, block, event manager, and get-drops list reuse
- Chunk loading and unloading allocation reduction
- Cooking container, food container, and grid recipe optimization
- Physics manager list and method list reuse
- ServerMain LINQ elimination
- Placeholder single-pass parsing and wildcard regex caching
- GetEntitiesAround and GetPlayersAround list pooling
- Entity despawn packet single-pass builder
- RecipeBase LINQ elimination
- Broadcast LINQ closure elimination
- Bulk entity attributes packet wrapper reuse
- ClassRegistry dictionary compaction after mod loading
- Propick reading HashSet reuse and bearing block caching
- Per-optimization diagnostic system with auto-dump

24 optimizations, all individually toggleable. Runtime circuit breaker with auto-fallback. Built-in diagnostics prove each optimization is working. Admin command: `/tungsten`

## Pages
- [Usage Guide](Usage-Guide) — Installation, commands, configuration, testing, and troubleshooting
- [How It Works](How-It-Works) — What Tungsten actually does under the hood
- [Mod Compatibility](Mod-Compatibility) — Tested mods, known interactions, detection system

## Related mods
- [Synergy](https://github.com/Zaldaryon/Synergy) — Server-side performance and fluidity optimizations
- [OptiTime](https://github.com/Zaldaryon/OptiTime) — Client-side performance optimizations
