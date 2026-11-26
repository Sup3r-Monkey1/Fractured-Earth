# Animation Publish Checklist (one-time, ~10 min)

Prep: open Studio (Edit), Insert the RBXM from `assets/animation_packs/Anime Energy Combat Animation Pack R15 - BuiltByBit/Anime Energy Combat Animation Pack R15.rbxm` into the place (drag into Explorer).

1. In the Explorer find the inserted Folder (contains KeyframeSequences).
2. Open the Animation Editor (Plugins > Animation Editor) on your R15 rig.
3. Load ONE clip by name (list below), press Publish to Roblox (account/group owning the place).
4. Copy the numeric animation id it returns into `src/shared/AnimRegistry.luau` -> `IDs.Custom<Archetype>` (e.g. CustomSingleThrust).
5. Repeat for each of the 18 archetype clips below (skip doubles; publish once per clip).

## The 18 clips to publish (Anime R15 names)
| Archetype | Clip name to publish |
|---|---|
| SingleThrust | Driving Power Punch |
| DoubleBeam | Two-Handed Beam |
| GroundSlam | Ground Impact |
| SkySummon | Overhead Orb Cast |
| ExplodeOut | Groundflare Burst |
| PullIn | Energy Gather Start |
| DashLunge | Burst Dash |
| Uppercut | Ascending Hook |
| SlashWide | Heavy Strike 2 |
| SlashFlurry | Light Strike 1 |
| HeavyPunch | Heavy Strike 3 |
| Clap | Pressure Burst |
| BuffRoar | Powerhouse Pose |
| ShieldBrace | Guard Hold |
| Snap | Blink Strike |
| Throw | Spiral Throw - Attacker |
| FlightIdle | Hover Idle |
| FlightDive | Air Boost Launch |

## How it gets used
- `src/shared/AnimPackMap.luau` maps these names for lookup.
- PowerAnimator resolves: CustomId (pasted) -> stock fallback.
- FightingStyles apply speed/anticipation/recoil multipliers on top.

## Notes
- MMA pack is R6-only: skip on our R15 avatar (keep for future R6 NPCs).
- Training pack has R15 punch/run/walk variants usable as bonus swapping.
- You do NOT need to publish all 104; the 18 above cover every move.
