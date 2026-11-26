# Fractured Earth - Project Status (updated)

## Builds
- Latest rojo build: exit 0, ~3.16 MB (includes animator + all VFX).
- Luau compile: 93/93 files clean (all new modules compile).

## Recent completions
- External-texture + flipbook pipeline live: tools/flipbook_packer.py (packs frame sequences into Roblox Grid4x4/8x8 sheets, --white-mask tint contract), VFXMeshTemplates textureMeta() + VFXCore FlipbookLayout/FlipbookMode auto-apply, external_frames drop folder + README.
- Demo smoke flipbook verified end-to-end: uploaded 78054560336958, registered demoSmoke (4x4, loop), wired into Pyrokinesis Fireball smoke wake.
- Fire flipbook (C): Blender Mantaflow 16-frame fire plume baked Eevee 1024², white-RGB straight-alpha, packed fire_plume_4x4.png, uploaded 81795771512424, registered firePlume, wired into Fireball muzzle plume. Bake script fixed to bake only FRAMES (was 250-frame default).
- FULL 61-power VFX audit (7-point standard) via 4 parallel category audits: Elemental 68/68 clean, Reality 56/56 clean, Body 64/64 handlers pass but server broadcast legacy kinds, Mobility 13/14 powers had unreachable upgraded handlers (legacy kind mismatch).
- Rewired server→renderer kind mappings across 24 modules (Mobility 11 + Body 13): ~63 kind strings updated to the dedicated fx.<Power><Move> names, +8 aliases added in EffectRenderer (TeleportationArrive, SpatialWarpingWarpPull, WallCrawlingWallLaunch, WebGeneration×4, WindGenerationWindBlade) so no handler is orphaned. All spot-verified against exact handler definitions; build green.
- Second-pass routing closures: Teleportation PhaseBlink/BlinkDodge distinct kinds, ShadowTravel Step/Phase, WallCrawling Crawl/Launch/Latch, GravityManipulation LiftZone, Elasticity rebound→ElasticRebound, SandBody Z/V distinct kinds, WebGeneration all 4 moves, SpatialWarping WarpPull, WindGeneration blade. All verified to exact fx handlers; build green.
- SuperSpeed RunTrail/RunEnd audio added (air texture tick) — closes last silent-handler gap in Mobility.
- Sharp particle kit pipeline complete: 5 textures generated, uploaded via OpenCloud (async operation polling), IDs wired into VFXMeshTemplates; VFXCore.particleTexture() resolver + lightEmission support. Pyrokinesis + SuperSpeed emitters switched to sharp textures.
- VFXCore.particle now honors lightEmission (clamped 0-2) — white-hot cores finally render emissive instead of being ignored.
- Sharp particle kit: 5 new crisp textures generated (particle_sharp_spark / anime_smoke / debris_flake / impact_star, decal_ground_crack) — kills blurry default Roblox particles. Registered in VFXMeshTemplates TEXTURES + VFXCore.particleTexture() resolver with graceful fallback until uploaded.
- Pyrokinesis showcase audit: already ~95% gold standard; added missing Fireball end-of-flight impact (shell burst + ground scar + cracks + dust) and lightEmission white-hot cores on Fireball/Meteor/FlameWhip.
- Universal 5-slot ability support: Move5 keybind (Q) in ClientState, controller routes move 5 through the cast path, HUD builds 5 cells with adaptive visibility (only shows as many as a power has), PowerAnimMap.MoveCount=5 with safe default fallback, server engine already dispatches any Moves index. Done.
- Pilot 5th attack: SuperSpeed "Velocity Cutter" (Q) — forward dash-slash, 16-stu line cut, 22 dmg + knockback, full VFX handler (gold blade + scar + lightning + FOV kick) + SlashWide animation row. Done.
- Flashpoint SuperSpeed pass: E-key Flashpoint Run toggle (HandleBoost path, like Flight's boost; interval trail FX, WalkSpeed 2.55x, death/unequip/remove cleanup), faster burst (3.1x, 2.2s, FOV kick), server now fires dedicated SuperSpeed VFX kinds (Burst/MomentumStrike/Phase/PhaseEnd/AfterimageDash + RunStart/RunTrail/RunEnd) so the Batch 3 handlers finally run. Done.
- Flashpoint VFX: amber/gold friction lightning slivers (flashLightning), speed-streak trail, ghost afterimages, ground-burn discs, FOV sense-of-speed kicks in VFXCore.kickFov; ParticleFXExtras presets for run kinds. Done.
- Blender kit: lightning_arc + speed_streak builders added to tools/vfx_kit_gen.py (KIT 16 items), registered in VFXMeshTemplates (lightningArc/speedStreak kinds + aliases). Pending: run kit when Blender MCP is connected.
- PowerAnimator system (PowerAnimMap 61x4 + PowerAnimator.client.luau): clip resolution with fallbacks, anticipation hold, waist recoil. Done.
- OpenCloud upload tool (tools/opencloud_upload.py): stdlib multipart upload to apis.roblox.com/assets/v1/assets. Done.
- Skill references: .agents/skills/roblox-vfx/references/power_roster.md (auto-generated from registry) + vfx_template.luau (gold standard). Done.
- superhero-vfx-architect skill installed (7-point framework + import hard rules). Done.
- LocomotionController (displacement speed + tilt + R6/R15 + pause integration). Done.
- Clothes fix: classic clothing renders (texture vs asset id bug fixed), accessories attach correctly, Animator guaranteed, no per-frame work. Done.
- Avatar custom R15 spawner + appearance applier (server). Done.
- F-slot utility (Mobility-only, F signature, 4 opens kit) + flight steering routing fix. Done.
- HUD rebuild per mockup (status plate, minimap player-only, hotbar 3+utility+artifact-if-owned, move bar) + revisions (category bind view, slots tab, shop no powers). Done.
- VFX: VFXCore foundation, 14 mesh templates in Studio, 10 white-alpha PNGs, all 61 powers handler sections in EffectRenderer (mobility/elemental/body/reality) + artifact rigs. Done.

## In flight
- Blender: upload the 2 new FBX (lightning_arc.fbx, speed_streak.fbx) to Roblox, paste IDs into VFXMeshTemplates MESH_IDS (OpenCloud tool ready). Meshes generated + verified: 248/336 tris, dims 4.0×1.0×0.93 / 4.9×1.36×0.01 studs, UVs ✅, renders at assets/vfx_meshes/verify/.
- Pass 3 Starter UI refine (DeepSeek).
- Blender 18-clip animation generation (queued; Blender 5.3 connected; clips to publish manually in Studio -> paste IDs into AnimRegistry.IDs.Custom*).
- VFX upgrade batches 1-5 to 7-point standard (specs ready in VFX_UPGRADE_PASSES.md).

## Pending / known
- In-memory persistence (no DataStore yet).
- Platform mesh asset IDs to fill into VFXMeshTemplates.TEXTURES/MESH_IDS (OpenCloud tool ready).
- Legacy neon presets in ParticleFXExtras for some shared kinds (cleanup planned).
- rbxassetid://203785492 junk warnings (Studio place leftover, harmless).
- Studio MCP occasional instability warning (restart Studio if it appears).
