# VFX Upgrade Passes (superhero-vfx-architect standard)

Run as 5 category batches after PowerAnimator lands. One writer at a time.
Each batch uses the Golden Prompt + the 7-point framework (see skill).

## Batch 1 - Elemental (17 powers)
Pyrokinesis, Electrokinesis, Cryokinesis, Aerokinesis, Geokinesis, Hydrokinesis,
Umbrakinesis, Photokinesis, RadiationEmission, VibrationManipulation, HeatVision,
SonicScream, HardLightConstructs, SolarEnergyAbsorption, CosmicEnergyControl,
GammaEnergyControl, DarknessGeneration

## Batch 2 - Body (16 powers)
SuperStrength, DensityControl, SizeReduction, GiantGrowth, Elasticity, Shapeshifting,
RetractableClaws, Regeneration, EnergyAbsorption, Invisibility, Intangibility,
MetalBody, SandBody, SmokeBody, Duplication, Adaptation

## Batch 3 - Mobility (14 powers)
SuperSpeed, Flight, WebGeneration, Teleportation, ShadowTravel, PortalCreation, Phasing,
GravityManipulation, SpatialWarping, WallCrawling, Gliding, DimensionalTravel,
AfterimageCreation, WindGeneration

## Batch 4 - Reality (14 powers)
Telekinesis, Technokinesis, ProbabilityManipulation, TimeSlowing, TimeStopping,
IllusionCasting, ForceFieldGeneration, Magnetokinesis, PowerMimicry, Telepathy,
ChaosMagic, Necromancy, LifeForceAbsorption, MatterTransmutation

## Batch 5 - Artifacts (12 passive world-drops)
Mjolnir, Stormbreaker, VenomSymbiote, CarnageSymbiote, GreenLanternRing,
YellowLanternRing, MirrorGun, DocOcTentacles, CasketOfAncientWinters,
BoomTubeTechnology, BlueBeetleScarab, HelmOfFate

## Golden prompt template
"Upgrade the VFX for [category] using /superhero-vfx-architect. Enforce 3-value color
contrast (white-hot core ZOffset=2, saturated mid-tone ZOffset=0, dark smoke rim
ZOffset=-1), fast-snap 0.08s / slow-hang 0.60s spring timing, opposing motion, ground
raycast scorch/frost/crater decals + chunks, 3-layer sound, hitstop + impact frame on
C-slot ultimates. Use references/power_roster.md for exact move names. Verify Blender
meshes via 3/4 screenshots and test Studio playback before finishing."

## Notes
- VFXCore + EffectRenderer already carry the Phase 1 overhaul (per-category handlers).
  These passes UPGRADE those handlers to the 7-point standard (audio, ZOffset, decals,
  snap/hang, hitstop), not a rewrite from scratch.
- Add SoundService-based 3-layer audio to VFXCore.sound (sub-bass/elemental/tail IDs
  must be chosen from Roblox library or published assets).
- Verify no legacy neon presets remain after batches (ParticleFXExtras cleanup).
