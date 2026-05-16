# Mod Compatibility

Tungsten v1.3.0 has been tested against the **200 most popular mods** on the Vintage Story ModDB. All patches include automatic conflict detection via IL signature validation and Harmony patch checks.

## Known Interactions

| Mod | Interaction | Tungsten Action |
|---|---|---|
| **[Synergy](https://mods.vintagestory.at/synergy)** | Synergy auto-detects Tungsten's patches on `TickEntities` and `SendTrackedEntitiesStateChanges` and skips its own overlapping optimizations. Both mods work correctly together. | No action needed |
| **[OptiTime](https://mods.vintagestory.at/optitime)** | Client-side only. Zero overlap with Tungsten. | No action needed |

## Tested Compatible (no conflicts)

Tungsten targets **allocation-heavy internal methods** (list creation, LINQ queries, collection management). These are low-level infrastructure methods that gameplay mods don't touch.

### Top mods verified compatible

| Mod | Downloads | Conflict? |
|---|---|---|
| Combat Overhaul | 644K | ❌ None |
| XSkills | 407K | ❌ None |
| Primitive Survival | 805K | ❌ None |
| Carry On | 780K | ❌ None |
| Expanded Foods | 584K | ❌ None |
| A Culinary Artillery | 572K | ❌ None |
| Firearms | 509K | ❌ None |
| Pet AI | 408K | ❌ None |
| Rivers | 299K | ❌ None |
| Hydrate or Diedrate | 171K | ❌ None |
| Toolsmith | 135K | ❌ None |
| All content mods | — | ❌ None (no Harmony) |
| All client-side mods | — | ❌ None (different side) |

## How Conflict Detection Works

Tungsten uses two layers of protection:

1. **IL Signature Validation** — Before patching, Tungsten can validate that the target method's IL bytecode matches the expected hash. If the game updated and changed the method, the optimization is auto-disabled.
2. **Runtime Circuit Breaker** — If an optimization throws an exception at runtime, the circuit breaker disables it and falls back to vanilla. Check status with `/tungsten`.

This means Tungsten is compatible with **any mod**. If a conflict occurs, the affected optimization auto-disables while all others continue working.

## Reporting Compatibility Issues

If you encounter a crash or conflict, please report it with:
- The mod name and version
- Your `server-main.log` (look for `[Tungsten]` entries)
- Output of `/tungsten` command
