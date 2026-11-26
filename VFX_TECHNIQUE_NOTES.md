# VFX & Animation Technique Notes (from reference videos)

Source: analyzed via Sarvam GLM vision on extracted frames (vfx_refs/frames_*).

## ref1 - Advanced Combat System (katana/odachi)
- Animation-first showcase: idle/draw/run/block poses matter more than effects.
- Iai-style draw with blade trail (purple/blue) - motion cue reads clearly.
- Blocking pose (sword horizontal guard) - needs distinct guard-break payoff.
- Dynamic camera (orbit/low/high) sells the moveset.

## ref2 - Combat Tutorial V2 (Moon Animator workflow)
- **Hitstart/Hitend animation event markers** on the timeline - VFX/hitboxes
  fire from markers, not from task.wait() timers. This is the key technique.
- Weapon grip via Tool (RightGrip) for consistency.
- Pose-comparison stage: side-by-side dummies for balance.

## ref3 - R6 Combat V2 (combo showcase)
- Staged arena + labeled dummies (Dummy / Blocking) for clean testing.
- Dash/jump tech before combos; camera close-up then pull-back.
- Fog/dark arena makes effects pop - keep our test map dark-ish.

## Applied to Fractured Earth
1. PowerAnimator: anticipation holds approximate marker timing until real clips
   are published (ANIMATION_PUBLISH.md), then switch to GetMarkerReachedSignal.
2. Hitstop/impact frame (VFXCore.impact) stays client-side, matches Hitend.
3. Test arena: keep dark slate + dummies (already have TestDummies).
