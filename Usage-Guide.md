# Usage Guide

## Installation

1. Download Tungsten from [GitHub Releases](https://github.com/Zaldaryon/Tungsten/releases) or [Mod DB](https://mods.vintagestory.at/tungsten).
2. Put the ZIP file in `VintagestoryData/Mods/`. Do not extract it.
3. Start or restart the server.

Tungsten runs on the server. Players can connect with vanilla clients and do not need to install the mod.

## Check startup status

Look for Tungsten messages in the server log. The log reports the IL signature checks and whether each patch was applied, skipped, or left pending. On Vintage Story 1.22.0 through 1.22.8, the release build validates 46 signature rules.

Use `/tungsten` to see configured settings, patch status, and runtime health. A setting that is on in the configuration may still be skipped if a startup safety check does not match the game method.

## Commands

Run commands from the server console or in-game chat with `controlserver` privilege.

| Command | What it does |
| --- | --- |
| `/tungsten` | Shows optimization, patch, and runtime status. |
| `/tungsten <optimization> on` or `/tungsten <optimization> off` | Changes one optimization setting. Restart the server for the patch change to take effect. |
| `/tungsten all on` or `/tungsten all off` | Changes all optimization settings. Restart the server for the patch changes to take effect. |
| `/tungsten stats`, `/tungsten stats on`, or `/tungsten stats off` | Shows server statistics or enables/disables advanced monitoring. |
| `/tungsten diag all dump` or `/tungsten diag <module> dump` | Shows registered diagnostic counters. Other actions include `on`, `off`, and `reset`. |
| `/tungsten health` | Shows detected Harmony patch conflicts and event handler counts. |
| `/tungsten manifest` | Writes current IL signatures to the server log. |
| `/tungsten capacitytrimming on` or `/tungsten capacitytrimming off` | Changes collection capacity trimming immediately. |
| `/tungsten frameprofiler on [thresholdMs]` or `/tungsten frameprofiler off` | Enables or disables slow-tick logging. |
| `/tungsten benchmarkharness on` or `/tungsten benchmarkharness off` | Starts or stops a timed benchmark session. |
| `/tungsten reload` | Reloads `tungsten.json`; only runtime-safe settings apply immediately. |

The configuration file is `VintagestoryData/ModConfig/tungsten.json`. Most optimization settings require a restart. Tungsten prints a restart notice when a command changes one of those settings.

## Troubleshooting

- If an optimization is skipped or disabled, check the server log for its reason.
- If another mod patches the same method, use `/tungsten health` and review the reported conflict.
- To check whether one optimization is involved, turn that setting off and restart the server. You can turn it back on after the comparison.
- Performance results depend on server activity and installed mods. Use a representative world and workload when checking changes.

## Compatibility

Tungsten is server-side and targets Vintage Story 1.22.0 or later. Version 1.3.9 was checked on every release from 1.22.0 to 1.22.8, and its full automated test suite passed on 1.22.7 and 1.22.8. Compatibility can be affected when another mod patches the same game methods.
