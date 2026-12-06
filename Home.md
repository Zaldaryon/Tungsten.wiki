# Tungsten

Tungsten is a server-side performance mod for Vintage Story. It targets repeated work and temporary allocations in selected server code paths. Players do not need to install it.

**Current version: [v1.3.8](https://github.com/Zaldaryon/Tungsten/releases/tag/v1.3.8)**

The minimum game dependency is Vintage Story 1.22.0. This release was tested on 1.22.7.

## What it does

- Reuses temporary collections in selected entity, block, event, and chunk paths.
- Reduces work in `/db prune` by reading only the chunk data it needs and checking claims by column.
- Reduces repeated work in player queries and packet broadcasts while preserving vanilla results and other mods' Harmony hooks.
- Reuses prepared TCP server asset packets for repeated joins.
- Reuses temporary data when serializing verified vanilla block entity packets.
- Reduces selected world generation and registry work.
- Checks patched methods at startup and reports which optimizations are active.

Tungsten has 19 optimization settings. Startup checks can leave a setting pending, skipped, or disabled when its target method or runtime conditions do not match. Check `/tungsten` and the server log for the current status.

Performance depends on server activity and installed mods. The release benchmarks cover specific Vintage Story 1.22.7 test scenarios and do not predict overall tick time for every server.

## Pages

- [Usage Guide](Usage-Guide): installation, commands, configuration, and troubleshooting
- [How It Works](How-It-Works): optimization paths and safety checks
- [Mod Compatibility](Mod-Compatibility): interactions with other mods

## Related mods

- [Synergy](https://github.com/Zaldaryon/Synergy): server-side performance and fluidity optimizations
- [OptiTime](https://github.com/Zaldaryon/OptiTime): client-side performance optimizations
