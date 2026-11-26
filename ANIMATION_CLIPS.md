# Animation Clip Spec (18 master + flight + locomotion)

Goal: one shared clip set for all 61 powers (244 moves). Each move maps to an
archetype clip + per-move playback speed / anticipation pause / procedural recoil.
Clips authored in Blender on an R15-compatible rig, exported as FBX, published in
Studio Animation Editor (manual, ~3 min for 18 clips), IDs pasted into AnimRegistry.

## Master cast clips (18)
1. Cast_SingleThrust - bolts, blasts, shoves, shots
2. Cast_DoubleBeam - beams, waves, torrents, surges
3. Cast_GroundSlam - quakes, ground pound, pillars, traps
4. Cast_SkySummon - meteor, eclipse, lightning call, raise
5. Cast_ExplodeOut - novas, overloads, EMP, shockwaves
6. Cast_PullIn - absorb, gravity pull, drain, warp pull
7. Cast_DashLunge - dashes, blinks, zips, feral lunge
8. Cast_Uppercut - micro uppercut, ambush, launches
9. Cast_SlashWide - wind blades, claws, rift slashes
10. Cast_SlashFlurry - claw combo, phantom rush
11. Cast_HeavyPunch - power punch, iron fist, stretch punch
12. Cast_Clap - thunderclap, sonic/pressure snap
13. Cast_BuffRoar - metal form, grow, rage conduit, transform
14. Cast_ShieldBrace - aegis, barrier, kinetic shield, parry
15. Cast_Snap - time stop, probability, telepathy, swap
16. Cast_Throw - boulder toss, telekinesis throw, web trap
17. Flight_Idle - hover loop
18. Flight_Dive - dive loop

## Per-power feel (examples)
- Super Strength: Cast_HeavyPunch at 0.75x + heavy wind-up pause + camera punch
- Retractable Claws: Cast_SlashWide at 1.45x + torso lean
- Time Stopping: Cast_Snap with 0.2s freeze hold

## Fallback
- Until clips are published, AnimRegistry falls back to stock Roblox run/walk/jump
  IDs so every power still animates on join (LocomotionController already wires this).

## Blender authoring rules
- Use the R15 rig with standard limb names (matches avatar 14571535750).
- Key poses checked via Blender MCP 3/4 screenshots before export.
- Export FBX: use_selection, global_scale=0.01, axis_forward=-Z, axis_up=Y,
  mesh_smooth_type=FACE, apply transforms.
- Verify playback in Studio playtest after publishing IDs.
