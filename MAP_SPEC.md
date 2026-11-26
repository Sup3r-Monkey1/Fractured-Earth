# City Map Spec (Milestone 2 groundwork)

Purpose: docs for the coming map work. Do not build yet - powers/VFX first.

## Districts
- Downtown: skyscrapers (Web-Swing, Wall-Crawl, Flight), street props (lamps, hydrants, crates, cars), destructible + respawn cleanly.
- Industrial/Docks: cranes, containers, warehouses; good for Geokinesis/gravity plays.
- Subways: tunnels, rails, platforms; stealth/time-stop playground.
- Training Gym & Parks: low-obstacle arena for testing all powers cleanly.
- Secret Underground Lab: endgame/artifact lore area (later).

## World-drop artifact shrines
- 12 shrine locations (one per artifact), random city events, respawn timer.
- Each shrine has a visual identity matching the artifact (frost chest, bronze box, scarab scarab, etc).

## Test arena requirement
- Must remain accessible for quick power testing: flat ground, walls, dummies, clean lighting, no distractors.

## Performance
- Streaming enabled (ModelStreamingMode), prop budget per district, no per-frame garbage.
- Use existing TestMap as seed; expand from it.
