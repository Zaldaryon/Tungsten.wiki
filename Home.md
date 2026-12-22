# Tungsten

Tungsten is a server-side performance mod for Vintage Story. It targets repeated work and temporary allocations in selected server code paths. Players do not need to install it.

**Current version: [v1.3.9](https://github.com/Zaldaryon/Tungsten/releases/tag/v1.3.9)**

The minimum game dependency is Vintage Story 1.22.0. This release was checked on every Vintage Story 1.22 release from 1.22.0 to 1.22.8: all 46 patch-target checks pass and the server starts and stops cleanly with Tungsten loaded. The full automated test suite passed on 1.22.7 and 1.22.8.

## What it does

- Reuses temporary collections in selected entity, block, event, and chunk paths.
- Reduces work in `/db prune` by reading only the chunk data it needs and checking claims by column.
- Reduces repeated work in player queries and packet broadcasts while preserving vanilla results and other mods' Harmony hooks.
- Reuses prepared TCP server asset packets for repeated joins.
- Reuses temporary data when serializing verified vanilla block entity packets.
- Reduces selected world generation and registry work.
- Checks patched methods at startup and reports which optimizations are active.

Tungsten has 19 optimization settings. Startup checks can leave a setting pending, skipped, or disabled when its target method or runtime conditions do not match. Check `/tungsten` and the server log for the current status.

Performance depends on server activity and installed mods. The v1.3.8 release benchmarks cover specific Vintage Story 1.22.7 test scenarios and do not predict overall tick time for every server.

## Pages

- [Usage Guide](Usage-Guide): installation, commands, configuration, and troubleshooting
- [How It Works](How-It-Works): optimization paths and safety checks
- [Mod Compatibility](Mod-Compatibility): interactions with other mods

## Related mods

- [Synergy](https://github.com/Zaldaryon/Synergy): server-side performance and fluidity optimizations
- [OptiTime](https://github.com/Zaldaryon/OptiTime): client-side performance optimizations
