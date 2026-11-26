# AGENTS.md — Fractured Earth (Roblox / Rojo / Luau)

## Engine & Luau Rules (Strict)
- Write modern Luau (`--!nonstrict` acceptable for registry/config; prefer strict for logic where practical).
- NEVER use deprecated Roblox APIs:
  - Use `task.wait`, `task.spawn`, `task.delay` (NEVER `wait()`, `spawn()`, `delay()`).
  - Prefer `LinearVelocity`, `AlignPosition`, `AlignOrientation`, `VectorForce` with `Attachment`s over `BodyVelocity`, `BodyPosition`, `BodyGyro`, `BodyForce`.
  - Use `workspace:Raycast()`, `workspace:GetPartBoundsInRadius()`, `GetPartBoundsInBox()` with `RaycastParams`/`OverlapParams` (NEVER `Ray.new` or `Region3`).
  - Use `TweenService` for UI/part motion, `RunService.Heartbeat`/`Stepped` for loops, and always clean up connections.
  - Use `Debris:AddItem` or guarded `task.delay` for temporary instances.
- Always disconnect `RBXScriptConnection`s and clean up when characters die (`Humanoid.Died`) or players leave (`Players.PlayerRemoving`). Guard every timer with `hrp.Parent` checks.

## Security & Architecture
- Server-authoritative combat: the client only sends input/aim. The server validates cooldowns, energy/stamina, slots, and applies effects.
- Every power lives in `src/shared/Abilities/<PowerId>.luau` and exports:
  - `ServerExecute(ctx, aim)` — required. Return `false` to mark "not used" (no energy/cooldown). Returning `true`/nil marks used.
  - `SubAbility(ctx)` — optional, V-key (aim available as `ctx.aim`).
  - `OnUnequip(player)` — optional, stops persistent effects when unequipped.
  - `HandleIntent(player, wish)` — optional, receives client movement intents (flight/crawl).
  - `ClientCast(ctx, aim)` — optional client VFX/preview.
- `ctx = { player, char, hrp, profile, power, boost, aim }`. `profile` carries stats/credits/traits/gene/loadout. `ctx.boost` = gene multiplier (1.15 for buffed powers).

## Rojo Mapping
- `src/server` -> `ServerScriptService.Server` (entry scripts `.server.luau`, modules `.luau`)
- `src/client` -> `StarterPlayer.StarterPlayerScripts`
- `src/shared` -> `ReplicatedStorage.Shared` (including `Abilities/`)

## Conventions
- . `shared/Abilities/<Id>.luau` module named exactly like the registry `id`.
- Registry: `src/shared/PowerRegistry.luau` (powers + artifacts). Config: `src/shared/GeneTraitConfig.luau`.
- Shared helpers (knockback, target queries, VFX, scaling): `src/shared/AbilityHelpers.luau`.
- Test dummies live in `Workspace.TestDummies`; target both players and dummies via `src/shared/Targets.luau`.

## Continuous Work Rule (permanent)
- NEVER stop mid-workload. After a task completes, immediately start the next queued task. Chain tasks back-to-back.
- Post one-line milestone pings to the user as stages complete.
- Work autonomously; only stop for a hard blocker (missing key/file/decision). State it once, keep doing everything else.
- Keep the user-visible status doc (PROJECT_STATUS.md) updated at the end of each major stage.
- Use cascade: if the primary coder model fails (balance/limit), retry once with a different available model (Groq GPT-OSS -> Hy4 Flash Free -> Cerebras GPT-OSS), then implement directly if still blocked.
