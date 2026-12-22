# Mod Compatibility

Tungsten is a server-side mod. Clients do not need to install it. Tungsten uses Harmony to patch selected game methods, so another mod that changes the same method can affect compatibility.

There is no complete mod-by-mod compatibility matrix for v1.3.9. A mod that adds blocks or recipes may not overlap with Tungsten, but compatibility depends on the methods it patches.

## Built-in checks

- On Vintage Story 1.22.0 through 1.22.8, Tungsten validates 46 known method signatures before applying patches.
- Startup logs report whether each optimization was applied, skipped, or left pending.
- Some optimizations check for overlapping Harmony patches and use the vanilla path when their safety conditions are not met.
- The runtime circuit breaker can disable guarded optimizations after an exception.

These checks reduce risk, but they do not identify every interaction between mods.

## Troubleshooting a conflict

1. Check the server log for `[Tungsten]` warnings and patch status.
2. Run `/tungsten health` to see detected Harmony conflicts and event handler counts.
3. If one optimization overlaps with another mod, run `/tungsten <optimization> off` and restart the server.
4. If the issue remains, report the Vintage Story version, mod list, relevant server log lines, and `/tungsten` status.
