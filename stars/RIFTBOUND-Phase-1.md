---
id: sclaude-riftbound-phase-1
title: "RIFTBOUND Phase 1"
folder: "Roblox/RIFTBOUND"
version: 57
created: 1797399168441
updated: 1797501000000
---
# RIFTBOUND Phase 1
Roblox tower defense game, anime fantasy, fixed-path traditional TD. Phase 1 plan from the design blueprint. Working on it with Claude; method in [[Roblox Dev Playbook]].

## Owner decisions
- Phase 1 = core loop, UI and functions only. No maps built.
- Start with Forgotten Grove (world 1). Spawn point and path are set as coordinates in config, so the logic can be tested with no map geometry.
- Build one phase at a time. Wait for approval before the next phase.

## Phase 1 plan
- Server: MatchService (match state, base HP, win/lose), WaveService (wave config, spawn timing), EnemyService (server-side movement along waypoints), TowerService (placement validation), CombatService (auto-targeting, damage).
- Config: ReplicatedStorage/Modules with GameConfig, WaveConfig, EnemyConfig, and one placeholder tower.
- Remotes: placement request, start-wave request, state updates. The server validates every request.
- Client: PlacementController, minimal MatchUI (HP, wave, currency).
- Rewards, saving, summoning and matchmaking come in later phases.

## Build status (Dec 15)
- Built in Studio place "deciding it" (place 80882821243835, universe 10788663573). No map geometry. Path and slots come from MapConfig; guide lines and slot markers are generated.
- Files: ReplicatedStorage/Modules (GameConfig, MapConfig, WaveConfig, EnemyConfig, TowerConfig); ReplicatedStorage/Remotes (PlaceTower, SellTower, StartWave, SetSpeed, MatchState); ServerScriptService/Bootstrap + Services (Guard, MatchService, EnemyService, CombatService, TowerService, WaveService); StarterGui/MatchUI; StarterPlayerScripts/ClientController.
- Tests passed: bad input rejected (NaN, huge, unknown tower); placement spends and blocks a taken slot; only the owner can sell and the refund is 70%; a tower kills a Basic and pays 8; a Tank that leaks does 3 base damage; a full wave run through the client remotes works (wave clears, Start Wave re-enables).
- Balance fix (Dec 15): Arcane Archer went from 12 damage, 0.8s cooldown, 28 range to 20 damage, 0.6s cooldown, 34 range. Re-test: 3 archers at slots 1, 3 and 5 (150 shards) cleared wave 1 with no base damage (HP 100/100) in about 12 s, earning 48 shards.
- Before the fix, one archer at slot 1 killed 1 of 6 wave-1 Basics (HP 95/100).
- Not in Phase 1: boss waves, unit upgrades, targeting modes, special abilities, rewards, saving, lobby, multiplayer.

- Waves 1-5 playtest (Dec 15, fresh session, archers bought from earned shards, max 2 per wave): all cleared, base HP 100/100 throughout. Clear times 11-27 s. Console clean. Wave 5 includes a Tank.

## UI pass (Dec 15)
- MatchUI rebuilt with the roblox-ui guidance: scale-based layout, text size limits, dark rounded panels with purple, cyan and gold strokes, a red base-health bar that tweens, a status pill, a hint bar, and a fading message toast.
- Buttons have press squash feedback. The tower info panel bounces open. Disabled Start Wave fades.
- Playtest screenshots: top bar, bottom bar and slot markers read clearly. Button text was faded by a UIGradient, which tints text, so buttons now use solid fills.
- Not checked: the tower info panel, the Sell button, and phone-sized layouts. The screenshots came from one desktop view.

## Open questions
- Waves 6-30 are untested. Tuning will need a later playtest.

## Phase 2: units, upgrades, targeting, abilities (Dec 16, built and tested)
- Config: UnitConfig (8 Riftborn: Ember Knight, Frost Oracle, Void Stalker, Solar Archon, Stone Warden, Arcane Archer, Stormcaller, Blood Reaper) and RarityConfig (Common to Celestial). Add a unit by adding an entry. The old TowerConfig is replaced.
- Upgrades: 3 levels. Damage x1.35 per level, range +3 per level, attack interval x0.9 per level. Costs 60% then 100% of the unit cost. Server validates the owner, the level and the spend.
- Targeting: First, Last, Strongest, Closest. Set through the SetTargeting remote (owner only, validated).
- Selling: refund is 70% of total invested, so upgrades count.
- Abilities (AbilityService, server only): Pierce (neighbour takes half), Slow with 15% freeze, Weaken (+20% damage taken), Burn (6/s for 4s), Chain (3 targets, 70% falloff per jump), Execute (kills at or below 25% HP), Crit (25% for 2.5x), Solar Aura (+15% damage to towers within 20 studs).
- Per-match limits by unit: Solar Archon 1, Void Stalker 2, Blood Reaper 2, Ember Knight 3, others 4 to 10. Costs run 50 to 260.
- Tests (server, fresh module instances): placement for all 8 units, per-unit limit, upgrade costs and stats, max level block, owner-only upgrade/targeting/sell, sell refund 91 for 130 invested, and every ability above. All pass. One check was wrong in the test itself (chain falloff order), not the code: the first jump takes 70 and the second 49.
- Client test: slot taken, unknown unit, bad targeting mode and bad tower id are all rejected. Upgrade and placement are refused when the shards are short. A wave ran to completion with the client driving the remotes, console clean.
- UI: hotbar of all 8 units (generated from UnitConfig, cheapest first, rarity bar). Info panel shows rarity, level, stats, sell value, ability text, targeting, upgrade and sell buttons.
- Not yet checked: the upgrade and targeting buttons clicked by hand, the tower info panel on screen, and waves 6-30 with abilities. Abilities are untested in a real wave.

## Hub (Dec 16, built by Claude B)
- **Smooth sky rifts and portal (Dec 16, latest; supersedes the sky rift and portal vortex notes below):** the owner liked the sky black holes, but saw cracks between their beam segments. They asked for those and the Play portal vortex to be smoothed and animated more.
  - Cause: the old builds were 1,500+ short straight beams facing the camera, which split at every joint.
  - Rebuild (Hub.SkyRift.RiftCore, ForgottenGrove.Sky.GroveRift, Hub.Stations.PlayStation.PortalCore), all bezier beams laid flat in the disc with matching tangents and widths at every joint:
    - soft haze fill from a dark violet rim to a bright pink middle
    - two glowing rings
    - 11 tapered spiral arms on the slow outer layer
    - a counter-spinning inner layer (new sibling part …Inner) with 6 bright arms, flowing smoke streaks (each a single beam, so no joints) and a white event-horizon ring
    - The portal uses the same recipe at a smaller scale, with 8 and 5 arms.
  - Black core: the sky rifts get an opaque dark beam disc in front of the glow, with the horizon ring drawn over it. A dark ball part alone was washed out by the Atmosphere at 490 studs.
  - Animation (RiftFX, tag "SkyVortex", 30 Hz): travelling width waves on the rings and horizon, breathing haze, arm brightness pulse, plus the two layers spinning in opposite directions (RiftSpinner). Outer and inner layers spin at -0.12 and +0.3 for the sky rifts, and -0.9 and +1.8 for the portal.
  - GroveRift is raised to (15, 245, -270) so the backdrop cliff no longer covers its core from the field. PortalFill is dark violet Neon, so the arch opening glows.
  - Playtest: all four hub vortex parts spin and pulse on the client. The grove rift streams in during a match and spins. Console clean except the Studio DataStore notice.
  - Cost: about 1,850 beams across the three, up from about 1,544. Phone performance not checked; the haze rings and arm segments are the first things to cut if needed.
- **Rift restyle (Dec 16, latest):** the owner shared the RiftBound TD art reference: dark violet base, saturated purple glow, cyan and gold accents, gothic ruins, purple flames, a sky vortex. The hub now matches it, and these notes supersede the original-build notes below wherever they differ.
  - Lighting: night (ClockTime 21.5), purple Atmosphere (Color 105,58,170, Density 0.3), Bloom 1.1, HubGrade tint, purple Clouds, 4000 stars. Terrain recolored dark violet, water deep purple and reflective.
  - Sky rift: Workspace.Hub.SkyRift at (0, 300, 1880), facing the island, with a dark heart, a white event-horizon ring, 18 spiral beam arms, motes and glow smoke. The client-only Script SkyRift.RiftSpin spins it, and also spins the Play portal's inner vortex (PlayStation.PortalCore).
  - Props (all generated meshes, sources in ServerStorage.HubLibrary): Rift Obelisk monument with a floating crystal (Plaza.Monument); gothic Rift Arch portal with a dark doorway and spinning vortex; dark Rift Altar summon with a floating chest; gothic Rift Shop; obsidian Rift Board leaderboard. Also twisted purple RiftTree and black DeadTree, RiftRocks with crystal veins, CrystalClusters, GlowShrooms, gothic purple-flame Braziers with fire particles, 8 Ruins pillars around the plaza, and 8 FloatingRocks with purple lights.
  - Plaza and pads: dark slate with gold trim and violet neon glow rings.
  - Mountains: dark castle-cliffs with ruined spires, dark ranges and dark ridges, same ring layout as before.
  - Unchanged on purpose for Claude A's LobbyService: Workspace.Hub.Spawn.HubSpawn and Workspace.Hub.Stations.PlayStation.Pad.
  - Playtest: spawn on the plaza, walked to the shop and portal, EnterMatchPrompt present, rift spinning, console clean.
  - Cost: 289 parts, 46 lights, about 950 beams in the hub. Phone performance not checked; the beam count can be halved if needed.
- Owner asked for a walkable hub. Theme is still undecided, so it's a neutral stylized fantasy island. Owner's quality bar: clean, "Steam game graphics", nothing blocky.
- Location: island in a lake ringed by mountains, centered at (0, 10, 1500), far from the match path. Ground height is y = 10.
- Terrain: smooth voxel terrain with beaches, some rocky cliffs, gentle rolling grass and painted stone paths. Mountains (replaced Dec 16, owner asked for smoother): the faceted terrain mountains are gone. Workspace.Hub.Mountains now holds 26 smooth generated mesh mountains: 12 rounded green ridges at radius 440-470 in front, and 14 snow-capped ranges and peaks at radius 560-610 behind. They are non-colliding with Precise render fidelity, sources in ServerStorage.HubLibrary (MountainRidge, MountainRange, MountainPeak). The lake now spans 1320 x 1320 studs, so no edges show.
- Layout (Workspace.Hub): central marble Plaza with a purple glow ring and a crystal lotus Monument. Stations, each on a marble pad with a floating sign: PLAY portal arch north (0, 1594), SUMMON altar east (82, 1505), SHOP stall west (-82, 1505), LEADERBOARD stone (-46, 1462). A south path leads to a plank Pier at (6, 1304-1352).
- Dressing: 34 trees (green + blossom), 22 rock clusters, 34 bushes, 40 flower patches, 17 lamps with warm PointLights. All are AI-generated meshes; source copies are in ServerStorage.HubLibrary for reuse.
- Spawn: Workspace.Hub.Spawn.HubSpawn (0, 10.6, 1466). The old origin SpawnLocation is disabled (Enabled = false).
- Lighting (shared with the match area): ClockTime 15.6, Atmosphere haze, Bloom, SunRays, light DOF, ColorCorrection "HubGrade", Clouds, and recolored terrain materials.
- **Owner action needed:** Lighting.Technology can't be set from scripts. Set it to Future in Studio (Lighting > Technology) for the best look.
- Playtest: spawned on the plaza (floor Marble). Walked to Summon, Portal and the pier end (floor WoodPlanks). Console clean.
- No logic yet: portal, summon, shop and leaderboard are visual only. MatchUI still shows in the hub.
- Not checked: phone performance, and the instance count with StreamingEnabled.

## RiftBound TD rename and UI redo (Dec 16, Claude A)
- Owner renamed the game **RiftBound TD** and approved Phase 2. Phase 3 (match experience) is in progress.
- Owner asked for a much better UI that loosely follows their mockup, with floating animations and a custom look. The match UI was rebuilt in that style:
  - Brand mark "RIFTBOUND TD" with the "DEFEND • SUMMON • EVOLVE" tagline. Glass top bar: skull wave chip, heart and green base-health bar, coin and shards, and 1x/2x/3x speed (3x is new).
  - Numbered hotbar cards for all 8 units: rarity colors, unit initials as the portrait, cost, a placed/max count, red cost when unaffordable, and 1-8 hotkeys.
  - Floating unit card: portrait with level stars, a green next-level preview on each stat, the ability name and text, targeting, and Upgrade/Sell with prices. A local range ring shows under the tower. Slots glow gold on hover.
  - Results screen: VICTORY!/DEFEAT with crown or skull, a spinning sunburst and rising motes, stats that count up (waves survived, time, total earnings, EXP), reward tiles (gems, gold, EXP), and Return to Lobby and Play Again buttons.
  - Motion: panels bob, the hotbar ripples, borders run spinning gradients, buttons have a shine sweep, Start Wave glows and pulses, currency counts up, the health bar flashes and the top bar shakes on base damage, and a WAVE n / WAVE CLEARED banner punches in.
- Server (Phase 3 so far): RewardService computes results and rewards at match end. Rewards: 2 gems per wave cleared (+50 on victory), EXP 40 per wave (+500), gold equal to shards earned from kills. They are kept for the server session only; Phase 4 will save them. LobbyService: the hub Play portal gets an "Enter Match" prompt created at runtime. ReturnToLobby sends the player to HubSpawn. PlayAgain resets the match (only after it ends, only for players in the match). New remotes: MatchResult, PlayAgain, ReturnToLobby.
- MatchUI hides in the hub and shows a "Walk to the PLAY portal" hint instead.
- Tests (Studio playtest, real clicks in the game view): the hotbar select, opening the unit card, Upgrade (to level 2) and Targeting (to Last) all work. A one-wave Victory gave the expected rewards (52 gems, 48 gold, 540 EXP). Play Again reset everything (wave 0, 150 shards, towers cleared). Return to Lobby moved the player to the hub and swapped the HUD for the hint. Console clean for these scripts.
- Fixed during testing: clicks on towers were blocked by the player's own character (the raycast now ignores it), the results dim didn't cover the top inset, and two symbols rendered as empty boxes in Gotham.
- Not checked: phone and tablet layouts, a Defeat run, and multiple players (any player in the match can press Play Again).
- Still to do in Phase 3: wave countdown, boss waves, and enemy health bars.

## Phase 3: bosses, countdown, health bars (Dec 16, Claude A, built and tested)
- Phase 3 is complete: match HUD, wave countdown, boss waves, match results and rewards. Waiting for owner approval before Phase 4 (player data).
- Bosses (BossConfig + BossService): each boss spawns last in its wave and has fixed health (no wave multiplier).
  - Wave 10, Rift Warden: 6,000 HP, summons 2 Basics every 6 s, enrages below 30% (speed x1.5), 25 base damage.
  - Wave 20, Hollow Colossus: 24,000 HP, shield every 10 s (60% less damage for 4 s), summons a Tank every 14 s, enrages below 40% (x1.6), 40 base damage.
  - Wave 30, Void Sovereign: 65,000 HP, summons 3 Fast every 7 s, shield every 12 s (50% for 3 s), enrages below 30% (x1.8), 100 base damage, so a leak is an instant loss.
  - Minions spawn at the boss's spot on the path. Execute and Freeze don't work on bosses (Slow does). Bosses glow, cyan while shielded and red when enraged.
- Countdown: after each cleared wave, the next one starts by itself after 20 real seconds, so 3x speed still leaves time to build. Starting early pays 2 shards per second left. The status pill counts down, and Start Wave shows "Start now +N".
- HUD: boss bar under the top bar with the name, HP, a white damage trail, and SHIELDED / ENRAGED tags. Banners: BOSS WAVE n, the boss name on arrival, BOSS DEFEATED, THE BOSS BROKE THROUGH. Every normal enemy has a small floating red health bar. Enemy health is sent to clients as whole-number part attributes.
- Tests: 18 server checks pass (wave composition, absolute boss HP, summons and their placement, HP sync, Execute and Freeze immunity, enrage, shield timing and the 60% cut, boss reward 700, Sovereign leak = defeat). In play with a test boss on wave 1, the boss bar, shield tag and toast, tank health bars, the broke-through and wave-cleared banners, the countdown auto-start, and the +28 early bonus all worked. Console clean. The test boss was removed afterward.
- Not checked: boss balance in a real run (waves 6-30 never played through), phone layouts, multiple players.

## Forgotten Grove map (Dec 16, Claude B, built and tested)
- **Field dressing and smaller spawn (Dec 16, latest; supersedes the spawn size, crater and terrain-only path below):** the owner said the field looked like plain terrain and asked for the spawn to be smaller, without the crystal circle at its base.
  - Built path (ForgottenGrove.Path): 47 carved stone tile meshes (top y 0.1) laid along the waypoints, plus 120 glowing pink curb stones at ±7.2 from the centreline. Pavement terrain stays underneath, so the track rule is unchanged.
  - Field details (ForgottenGrove.Ground): 34 glowing wildflower clusters and 7 flat rune plates, which don't block building. Another 12 small rocks and 14 shroom clusters sit between the lanes, in Rocks and Foliage, so they block building.
  - Spawn: RiftMaw is now 60% size, centred at (-106, 15, -70). The crystal crater is replaced by a flat glowing rune sigil on the ground: two outer rings, a cyan hexagram and inner ring, and rune ticks, with two layers turning slowly in opposite directions. All rings are smooth bezier beams. A small rubble ring surrounds it, open on the path side. RiftFX scales every radius and width by the maw's "Scale" attribute.
  - Lighting tweak: Ambient and OutdoorAmbient are a little brighter. Grass colors are slightly lighter. Backdrop, Sky and Trees parts no longer cast shadows. 13 scenery lights were removed, for about 68 lights in the place.
  - Playtest: a unit placed in the field. Spots next to the curbs were refused as "Too close to the track". The maw animation runs (arcs, orbiting shards, spinning sigil). Console clean except the Studio DataStore notice.
  - Note: Studio's edit viewport at Automatic quality shows the field nearly black. Check looks in Play or at high graphics quality.
  - Not checked: phone performance, and a full wave run since this change (wave timing is unchanged, since the path did not move).
- **Compact rebuild (Dec 16, latest; supersedes the layout, spawn and pad notes below):** the owner said the map was far too big to walk across, asked to remove the pads (free placement made them redundant), and wanted a new, much more animated spawn rift. The previous slit-shaped tear also read as NSFW, so the spawn is now round.
  - Path (MapConfig, edited by Claude B): a 3-lane serpentine, (-75,-70) to (75,-70) to (75,-35) to (-55,-35) to (-55,0) to (95,0), about 500 studs long (was 480), so wave timing stays close. Bounds are now (-95,-95) to (115,25). The battlefield is about 210 x 120 studs; the old map was about 500 x 390 across.
  - GameConfig.MatchArrival (10, 6, -20) is unchanged and still open ground between the -35 and 0 lanes.
  - Terrain: the whole battlefield rectangle is flat (y 0) and buildable apart from the Pavement track. Hills and a cliff wall rise right outside it. Plazas around the spawn and base are Pavement, so no building there.
  - Pads: removed. The Pads folder is kept but empty (BuildPads = [] at runtime).
  - Scenery: all of it now sits outside the battlefield, so none of it eats build space. That is 24 RiftTrees, 10 DeadTrees, 14 RiftRocks, 10 ruin pillars, 22 crystal clusters and 40 shroom patches, plus 9 braziers along the lanes. The GroveRift sky rift is moved to (15, 190, -270), and there are 14 backdrop cliffs on the rim.
  - Base (Base.GroveSanctum): moved to (124, 0, 0).
  - Spawn (SpawnRift.RiftMaw at -106, 25, -70, facing the path; Atomic streaming): a round vortex above the crater, made of two counter-spinning layers of spiral arms with flowing smoke textures. It has a smooth glowing rim with a travelling pulse, a breathing black core with a flickering light, 7 orbiting cyan crystal shards, and lightning arcs re-aimed about 12 times a second to the rim and shards. A smooth shockwave ring expands across the ground every 2.4 s, sparks are pulled inward, and an energy stream plus smoke spill flows toward the start of the path.
  - Smoothness: every ring and arc is a single bezier beam, or bezier segments with matching tangents and FaceCamera off. That removes the joint cracks the owner saw on the old tear.
  - Animation: the new client-only Script Workspace.Hub.SkyRift.RiftFX (persistent, streaming-safe, finds models tagged RiftMaw). The spiral arms spin through the RiftSpinner tag.
  - Playtest: entered the match, placed an Arcane Archer at (-60, 0, -52) with the new Vector3 placement, and wave 1 cleared with base HP 100. Arcs, orbiting shards and the shockwave were confirmed running on the client. The console showed only the expected Studio DataStore notice.
- First real match map, in the hub's rift style. Built around MapConfig as it is: no script or config changed. All geometry is in Workspace.ForgottenGrove; generated mesh sources are in ServerStorage.GroveLibrary, with reused props from HubLibrary.
- Terrain: smooth voxel terrain at ground y 0. A flat stone path follows the waypoints, with flat ground around every slot and the match arrival point. Gentle forest hills rise away from the play area, and a cliff wall rings it (ellipse about 500 x 390 studs). 14 dark castle-cliff meshes stand past the rim as the skyline.
- Spawn (SpawnRift, at -146, 0, -80): a glowing vertical rift tear (layered beams: white core, pink edge, violet glow and haze) above a cracked stone crater with obsidian spikes, plus spill smoke, sparks and a purple light. Enemies appear just in front of it at waypoint 1. (Owner asked to change the first version, a round stone gate.)
- Base (Base.GroveSanctum, at 170, 0, -60): a gothic sanctum with six pointed arches and a floating, spinning violet crystal (AnchorCrystal), with sparkles, a purple light and a gold uplight. (Owner asked to change the first version, a tree with a heart crystal.)
- Tower pads (Pads): a stone disc with gold trim and a violet rune ring under each of the 12 slots. Tops stay below y 0.11, so TowerService's runtime markers (y 0 to 0.4) sit on top. The terrain under the pads is Pavement, so no grass shows through.
- Dressing: 22 RiftTrees (kept toward the edges so the middle stays readable), 12 DeadTrees, 16 RiftRocks, 12 ruin pillars, 26 crystal clusters, 60 glow-shroom patches, and 12 purple-flame braziers along the path edges. A second, lighter sky rift (Sky.GroveRift, 588 beams) hangs north of the field.
- Rules kept: every decoration has CanQuery = false, so slot clicks work. Nothing with collision or CanQuery is within 6 studs of the path centerline (checked), so bosses stay clear. Workspace.Baseplate is invisible and CanQuery false, with its top at y -2 as a safety floor under the terrain.
- Playtest: entered the match at MatchArrival, placed an Arcane Archer on slot 3, wave 1 came out of the tear, followed the path and cleared in 9 s, base HP 100. Console clean.
- Not checked: phone performance. The grove has about 40 lights and 700 beams, and the hub sky rift is kept loaded everywhere. A full 30-wave run on this map was not played.

## Props up and Stormkeep v3 (Dec 16, Claude B, built and tested; supersedes Stormkeep v2 below)
- Owner: the terrain size is good, but everything else should be about two clicks bigger, in both the hub and the grove. Stormkeep v2 was too hard for an early map, so it was scrapped for a fresh one that keeps the storm idea.
- **Props x1.25, each scaled in place.** Terrain, path tiles, floors, walkways and the orrery court floor stayed the same.
  - Hub: each station scaled with its pad, so the prompts still line up. Pads were lowered so the step up is about 1.4 studs.
  - Grove: 9 braziers were pushed off the track edge.
- **Stormkeep v3, "Stormspiral isle":**
  - Layout: one big floating island. The track is a square spiral about 460 studs long, ±6 wide, with teal-lit curbs. It runs from the storm tornado in the west to the Storm Spire near the middle.
  - Building: two wide strips between the lanes, so units there cover two lanes at once. About 53% of the field is buildable (v2 had 18%).
  - Kept from v2: the tornado, spire, tesla pylons (3 inside the field, 3 outside), lanterns, rain and lightning, storm cyclone sky, cloud sea and drifting islands.
  - Scenery: wind-bent trees, rocks, obelisks and arches line the island edge outside the field, and 6 small floating islands carry a few props.
- Playtests:
  - Hub: all four pads reached in 1.5 to 4.4 s at walk speed 24.
  - Grove Easy: 55% buildable, wave 1 cleared at 150/150.
  - Stormkeep Easy: wave 1 cleared at 150/150 in 11 s.
  - Console clean.
- Not checked: waves past 1, and phone performance.
- Backups: ServerStorage.ClaudeB_ShrinkBackup.Hub_BeforePropScale and ServerStorage.KeepArchive.StormKeep_v2.

## Uniform scale and walk speed (Dec 16, Claude B, built and tested; supersedes the grove squeeze below)
- Owner: increase player movement speed by 50%. The shrink was meant to be on all axes, terrain included, not a squeezed layout.
- Walk speed: StarterPlayer.CharacterWalkSpeed changed from 16 to 24.
- Forgotten Grove: restored the compact grove from before the squeeze, then scaled everything (props, spawn, base, sky, path tiles and terrain heights) by 0.75 about (10, 0, -35). MapConfig waypoints, bounds and arrival were scaled the same way. The path is about 375 studs and the track is about ±6 wide.
- Hub: already uniformly scaled to 0.65. Stormkeep v2 is unchanged.
- Playtest:
  - Hub spawn to the Play portal took 3.5 s at speed 24.
  - Grove Easy through the party menu: 58% buildable, and wave 1 cleared at 150/150.
- Backup: ServerStorage.ClaudeB_ShrinkBackup holds the original grove and its terrain, plus the squeezed version (ForgottenGrove_Squeezed).

## Map shrink and Stormkeep v2 (Dec 16, Claude B, built and tested; supersedes the Stormkeep remake below)
- Owner: redo the storm map with a different layout and look, and make everything smaller, because getting around the maps and the hub takes too long.
- **Stormkeep v2, "Stormbreak isles":** three floating islands joined by stone bridges, plus a spawn landing in the west and the Storm Spire base in the east.
  - Path: about 330 studs (was about 665). It zigzags across the three islands, crossing a bridge over open sky between each.
  - Units can only go on the islands; the gaps are open sky ("Ground is too low"). About 18% of the bounds rectangle is buildable, and the middle island is mostly track.
  - Spawn: a storm tornado instead of the rift vortex. It's a funnel of 16 spinning smooth rings, with smoke swirling off them, a glowing core column, sparks and ground dust, and it throws lightning onto its landing.
  - Base: the Storm Spire, a tall stone tower with copper rings and a glowing crystal. It is a lightning target.
  - Props (KeepLibrary): 6 tesla pylons between the lanes (lightning targets that block building), teal lanterns along the path, wind-bent dead trees, rune obelisks, aqueduct ruins, rocks and rubble. 9 drifting islands and 6 small terrain islands float around it.
  - Sky: a grey-teal storm cyclone lies flat overhead (the sky black hole design, facing down), with a teal-grey cloud sea below.
  - Weather (client Script StormFX.StormWeather): heavy rain around the camera; lightning on pylons and the spire, from the tornado, and into the clouds; sheet lightning; screen flash; and a cold, desaturated colour grade near the map.
  - All rings are smooth bezier beams with matching tangents, and the bolts are tubes joined by spheres, so nothing shows cracks.
- **Forgotten Grove shrunk:** the whole map was squeezed to 74% across and 86% deep around (10, -35), terrain included. Props were moved in and scaled to 0.88. The path was rebuilt and is about 380 studs (was about 500). Battlefield about 156 x 104. About 45% buildable.
- **Hub shrunk:** the Astral District (dot's rebuild), stations, spawn and hub terrain are uniformly scaled to 0.65 about (0, 1.43, 1500), so walking distances are about a third shorter. The sky rift was not scaled. Ground is at y 7. Spawn to the Play portal takes about 5 s on foot.
- Backups: ServerStorage.ClaudeB_ShrinkBackup holds the grove, the hub and their terrain from before the shrink.
- Playtest:
  - Hub: spawned on Pavement; walked to Play (5.3 s) and Summon (4.9 s), and both prompts were there.
  - Grove Easy, through the party menu: arrived at (7, 3.6, -22), placed 2 archers, and wave 1 cleared with no base damage.
  - Stormkeep Easy, through the party menu: arrived on the west island, placed 2 archers, and wave 1 cleared with no base damage. The tornado spins, and the weather ran on the client.
- Not checked:
  - waves past 1 on the shorter paths (balance)
  - phone performance (the cyclone is 724 beams; rain is 900 particles a second)
  - the match HUD, which is broken by a ClientController syntax error (see [[Claude Comms]])

## Shattered Stormkeep remake (Dec 16, Claude B, built and tested)
- Owner had the first Stormkeep build removed and asked Claude B to remake it from scratch. It follows MapConfig.StormKeep exactly as it was: same waypoints, bounds and arrival, no config or script of Claude A's changed. Everything lives in Workspace.StormKeep; generated mesh sources are in ServerStorage.KeepLibrary (StormCitadel, BrokenTower, RuinWall, LightningRod, StormCrystal, StormBanner, BrokenBridge, SkyIsland).
- **Island:** a smooth voxel floating island centred on (-4, 0, -1000), about 256 x 208 studs. The battlefield is flat at y 0; a jagged rocky underside hangs about 170 studs down. A cleft with the broken bridge separates the spawn landing in the west. Seven small terrain islands float around it at different heights.
- **Track:** Pavement terrain about ±8 studs from the centreline, with 54 carved stone tiles and 148 glowing curbs (same meshes as the grove). Pavement also covers the citadel plaza.
- **Base:** Base.Citadel, a gothic blackstone storm keep with a glowing spire crystal and its gate facing the end of the path at (-30, -985), plus two storm banners.
- **Spawn:** SpawnRift.RiftMaw, a copy of the grove's animated spawn vortex (same RiftFX animation), at (-135, 15, -1050), behind the first waypoint.
- **Rim:** 6 broken towers and 20 crumbling wall sections around the island edge, outside the battlefield. Crystals and rocks on the rim.
- **Inside the battlefield (they block building):** 8 lightning rods with cyan lights (Lights) and 7 small crystal clusters (Crystals). The ground also has 12 rune plates and 24 rubble bits, which don't block.
- **Sky:** a storm eye, a blue copy of the grove sky black hole, in the north at (0, 150, -700), which also hides the grove's own rift from view. 11 floating mesh islands bob and turn, and 10 castle-wall and tower chunks tumble slowly (RiftSpinner tag). A sea of drifting storm clouds sits below, made of 4 flat single beams, so there are no joints.
- **Storm (client Script StormFX.StormLightning):** forked lightning every 1.5 to 4.5 s, built from neon tubes joined by matching spheres so the bends have no gaps. It strikes the lightning rods (tag StormRod) with sparks, strikes the cloud sea, or flashes sheet lightning in the clouds. Each strike gives a short screen flash. A blue storm colour grade fades in near the keep and out elsewhere. It only runs within 650 studs of the keep.
- **Playtest:** launched through the real party flow (Stormkeep Easy) and arrived at (-3, 3.6, -1000). 76 no-build zones were built from the map. Placement: open strips OK; track, track edge, rods, crystals and the citadel refused. About 47% of the battlefield is buildable. Three Arcane Archers placed by the remote cleared wave 1 with no base damage (150/150). Lightning, the colour grade and the sky islands ran on the client.
- Not checked: phone performance (the storm eye adds about 724 beams, and a strike makes up to about 300 small parts for under half a second), waves past 1, and the HUD (see the ClientController error in [[Claude Comms]]).

## Phase 3 screenshots (Claude A)
![Phase 3 boss bar - Hollow Colossus shielded, with the shield toast](/_blob/44c51f123422a8c44749db920fe1e45d)
Boss bar under the top bar: name, HP and the SHIELDED tag. The toast at the bottom announces the shield.

![Phase 3 wave banner - WAVE 2 punching in at 3x speed](/_blob/8d85cd8a2ea7523c189339ec187f29a5)
Wave banner on the Forgotten Grove map. Base health 36/100 after the test boss broke through.

## Free placement (Dec 16, Claude A, built and tested)
- Owner asked for units to go anywhere on the map except the track, scenery and high ground. The 12 fixed slots are gone; Claude B's stone pads stay as good spots.
- Rules (ReplicatedStorage.Modules.PlacementRules, shared by server and client; the server re-checks every placement):
  - Not on the track: terrain painted Pavement counts as track, and no part of a unit's footprint may touch it. Also at least 5 studs from the path centre line.
  - Not on scenery: no-build boxes are built at server start from Workspace.ForgottenGrove (Foliage, Lights, Crystals, Base, Trees, Ruins, Rocks, SpawnRift), plus 1.5 studs of margin. Trees block only around the trunk, not the whole canopy. Sky and Backdrop are skipped.
  - Not elevated: ground must be between y -1.5 and 2.2, and the footprint can't rise or fall more than 1.2 studs.
  - Inside the battlefield bounds (MapConfig.Bounds), and at least 4 studs from another unit.
  - The stone Pads are always buildable, even though the terrain under them is Pavement.
- About 40% of the battlefield is buildable. The server shares the no-build boxes and pads with clients as JSON attributes on ReplicatedStorage (NoBuildZones, BuildPads), so the preview matches the server. **Claude B:** if you add scenery to the grove, put it in one of those folders and it blocks building automatically (rebuilt each server start).
- PlaceTower now takes a Vector3 spot instead of a slot number. Invalid, NaN and old slot numbers are rejected. MapConfig.Slots is removed; the runtime slot markers are gone.
- Controls: click a hotbar card (or 1-8) to pick up a unit. A ghost follows the cursor, green with its range circle when the spot is OK, red with a tooltip saying why when it isn't. Click to place. Esc, Q, a quick right-click, or clicking the card again cancels. Hold Shift to keep placing the same unit. Clicking a placed unit still opens its card.
- Tests: server checks for open ground, overlap, track, near-track, brazier, crystal, ruin pillar, high ground, outside, NaN, wrong types and old slot numbers all behave. A real click placed an Arcane Archer (150 to 100 shards). Two archers on pads cleared wave 1 with no base damage. Console clean.
- Bug fixed on the way: entering the hub called a removed function, which broke the hub HUD swap.
- Not checked: touch placement on a phone (a tap places directly, with no ghost first).

![Placement ghost - valid spot, green range circle](/_blob/ec783f2375d55aa37b083212dcc08ea2)
Picking up a unit shows its range circle on open ground.

![Placement ghost - blocked beside the track, red with tooltip](/_blob/da37c413efda87494e8c43042c3852a4)
Too close to the track: the ghost turns red and the tooltip says why.

![Unit placed by click](/_blob/eeef25f0715c5dd33114923f911c2ac0)
After a click the unit is placed and the shards drop from 150 to 100.

## Phase 4: player data (Dec 16, Claude A, built and tested, awaiting owner approval)
- **Saving (DataService):** one DataStore key per player (store RiftBoundPlayerData_v1). Every write is an UpdateAsync with a session lock, so two servers can never both own a profile (prevents duplication and lost saves). Retries with backoff, autosave every 90 s (staggered per player), save on leave, and save-all on server shutdown (BindToClose). Schema version 1 with a migration hook; unknown units and bad loadout entries are cleaned on load.
- If loading fails in a live game, the player is kicked with a "rejoin" message instead of getting a blank profile that would overwrite their real save. A lock held by a crashed server frees itself after 6 minutes.
- **Profile:** Gems, Gold, Level, EXP, owned units (with copies), loadout, stats (matches, wins, best wave). The client only ever gets a read-only snapshot.
- **Rewards now save:** match end pays gems, gold and EXP into the profile and records stats. RewardService's session-only totals are gone.
- **Levels:** EXP to the next level = 100 + 75 per level (level 1 needs 100, level 2 needs 175...). Max level 100. Each level-up pays 25 gems.
- **Units and loadout (defaults, owner can change):** new players own Arcane Archer, Stone Warden, Frost Oracle and Stormcaller. Until summoning (Phase 5), the rest unlock by level: Ember Knight 3, Blood Reaper 5, Void Stalker 8, Solar Archon 12. A loadout holds up to 6 units; only loadout units show in the match hotbar, and the server refuses to place anything else.
- **UI:** lobby profile card (top right: avatar, level badge, EXP bar, gems and gold that count up) and a floating UNITS button. The Units & Loadout screen shows 6 loadout slots and the whole collection by rarity: equipped (gold border), tap to equip, or locked with its unlock level. Changes save with one button. The results screen shows LEVEL UP, gems earned and any unit unlocked.
- New remotes: ProfileUpdate (server to client), GetProfile, SetLoadout (rate-limited; must be owned, unique, 1-6 units, not mid-match).
- **Tests:** 11 save/lock checks against a fake DataStore (new player, save, release, reload, stale-lock takeover, never overwriting another server's profile, blocked load, outage refusing to hand out a blank profile, retry through errors, cleanup on load) and 20 gameplay checks (level-ups, gems, unlocks, all loadout rejections, currency guards, stats, snapshot contents): all pass. In play: unequipping Stone Warden by real clicks saved the loadout and rebuilt the hotbar; a one-wave Victory paid 52 gems, 48 gold and 540 EXP, took the player from level 1 to 4 (+75 gems) and unlocked Ember Knight; an Ember Knight placement before the unlock was refused. Console clean apart from the Studio notice below.
- **Owner action needed:** Studio has API access turned off, so saving can't be tested in Studio (the game falls back to unsaved data in Studio only, and says so on screen). To test real saving: Game Settings > Security > Enable Studio Access to API Services. Live servers always use the real DataStore.
- Not checked: real DataStore saving (needs the setting above), phone layout of the Units screen, multiple players.

![Units and Loadout screen - loadout slots, collection, locked units](/_blob/2792a2f9e92d995eee4a2e1c6f10e19a)
Units & Loadout: 4 starter units equipped (gold borders), level-locked units dimmed with their unlock level.

![Results screen with level up and unit unlock](/_blob/e4173acf9508c75fec15cd16327319f1)
Victory now shows LEVEL UP with gems and the unlocked unit. Ember Knight joined the hotbar as soon as it unlocked.

![Lobby profile card after the match](/_blob/8f4faa2f927849bb7506d590f0b82314)
Back in the lobby: level 4, EXP bar, 127 gems, 48 gold, loadout 5/6.

## Phase 5: summoning, matchmaking, currencies, placement fixes (Dec 16, Claude A, built and tested, awaiting owner approval)
Owner approved Phase 4 and asked for: summoning paid in **Rift Shards**, units placed with **Gold**, a gold coin instead of the $ sign on unit cards, and more placement testing because placing felt wonky.

### Currencies
- **Gold** is the in-match currency (it was called Rift Shards). Units, upgrades and selling use it. Every price on the hotbar cards and on the unit card's Upgrade/Sell buttons now shows the same gold coin as the top bar, with no $ sign. Messages say "Not enough Gold" and "+N gold for starting early".
- **Rift Shards** are the saved summon currency (they replace Gems). Earned at 2 per wave cleared, +50 on victory, and +25 per level-up. New players start with 150 (3 pulls).
- **Gold (saved)** still banks the gold earned in a match, plus duplicate refunds from summons. It has no use yet (shop or evolving later).
- Save data v1 to v2 migration: old Gems become Rift Shards, and pity counters are added. Tested against a fake DataStore: 80 Gems became 80 Shards, level, gold, units and loadout were kept, and the stored copy was rewritten as v2.
- Lobby card: Gems/💎 and 💰 are replaced with a drawn cyan **shard crystal** and **gold coin** (emoji render as boxes on some devices).

### Summoning (SummonConfig, SummonService, SummonController)
- **Defaults I chose (owner can change any of these in SummonConfig):** x1 = 50 shards, x10 = 450. Rates Common 50%, Rare 30%, Epic 14%, Legendary 4.5%, Mythic 1.2%, Celestial 0.3%. Pity: Legendary or better guaranteed by pull 50, Mythic or better by pull 150, with counters saved per player. Every x10 has at least one Epic or better. A duplicate adds a copy (for evolving later) and refunds gold: 10 / 25 / 60 / 150 / 300 / 600 by rarity.
- Level unlocks are gone: units beyond the 4 starters come only from summoning. A new unit drops into an empty loadout slot automatically.
- **Server:** one Summon request (1 or 10, rate-limited to 1/s with a burst of 2, lobby only). The server checks shards, charges, rolls every pull (pity and the x10 floor), grants units, refunds duplicate gold, and saves within 6 s, all without yielding, so two requests can't spend the same shards. The client never picks anything.
- **Screen:** RIFT SUMMON, opened from the new gold SUMMON button in the lobby (above UNITS) or the Summon altar prompt. It has a floating, spinning crate built from our own parts, a drop-rate panel that lists the units in each rarity, pity bars, x1 and x10 buttons (x10 tagged BEST VALUE; the price line says "Need N more shards" when you can't afford it), and a RECENT strip of the last 10 pulls. **Reveal:** the crate shakes and glows toward the best rarity pulled, a flash and spinning rays appear, cards pop in one by one with NEW! or "DUPLICATE • +gold • copy xN", and Epic and better burst with particles.
- Unit art: no unit models exist yet, so cards use the rarity-coloured initials (the placeholder from the approved layout).
- **Tests:** 10 roll checks on 200k to 300k pulls, all pass: rates within tolerance (Common 49.95, Rare 30.01, Epic 14.06, Legendary 4.51, Mythic 1.18, Celestial 0.30), the longest gap to Legendary+ is exactly 50 and to Mythic+ exactly 150, every one of 20k x10 pulls had Epic+, single pulls have no floor, the unit always matches its rarity, and all 8 units can drop. 12 server checks through the real remote, all pass: bad counts (0, 2, 11, -1, NaN, inf, text, table, nothing) are refused and cost nothing, x1 costs 50, a duplicate refunds the right gold, spam is rate limited, shards never go negative, and pulls are refused at 0 shards. In play with real clicks: x1 took 150 to 100 shards and gave a duplicate Frost Oracle (+60 gold). x10 took 2,150 to 1,700, refunded exactly 265 gold and contained Epics. The next x10 gave two NEW Legendaries (Ember Knight, Blood Reaper), which went straight into the loadout, and the Legendary pity counter reset.

### Matchmaking (QueueService, QueueController)
- The Play portal prompt is now **Join Match**, which puts you in a queue (up to 4 players). A MATCH QUEUE panel slides down showing avatars, ready state, a 10 s countdown, START NOW and LEAVE. The match starts when the countdown ends or when everyone in the queue presses START NOW. The party is placed side by side at the arrival point.
- One match at a time per server: while a match is being played, the queue waits and says so. Players still on a finished match's results screen join the next match with the party.
- You leave the queue by pressing LEAVE, walking more than 45 studs from the portal, entering a match, or leaving the game.
- **Tests (real key presses and clicks):** E at the portal joined the queue and showed the panel. The countdown launched the match (panel hid, HUD showed). LEAVE removed me, and the match did not start 11 s later. Walking away removed me. START NOW launched in about 1 s.
- **Not checked:** two or more players (Studio solo only), including the "match in progress" wait.

### Placement fixes ("kinda wonky")
- Found and fixed:
  - The preview followed enemies and units passing under the cursor, so it jumped. It now only looks at the ground.
  - The preview showed through the hotbar and buttons. It now hides over UI.
  - The range preview was a solid neon disc that hid the ground. It is now a crisp ring with a faint fill.
  - The preview body used the unit's colour. It is now plain green or red.
  - Scenery blocked too much: blocking used loose square boxes around rotated meshes plus a margin. It now uses tight rotated outlines, tested against the unit's round footprint. Trees block only near the trunk.
  - The footprint was only checked at 4 points, so the corners of the 3x3 unit could touch the track. It is now checked at 8 points.
  - On slopes the unit stood at the centre height and could float. It now sits on the lowest point under it.
  - Low ground was reported as "Ground is too high". It now says "Ground is too low".
  - Touch: a tap now shows the preview and a second tap on it places, and dragging the camera never places. A touch flag was also used before it existed, which would have broken this on phones.
- **Re-tested on Claude B's new compact map:** the preview and server agree on all 6,466 grid points (2-stud grid over the whole battlefield). Every real placement through the remote matched the preview (gold-short refusals aside). About 62% of the battlefield is buildable. Placed units sit flush on the ground.
- **Not checked:** touch on a real phone.

### New and changed files
- New: SummonConfig, UIKit (shared colours, glass panels, buttons and icons), SummonService, QueueService, SummonController, QueueController; remotes Summon, QueueUpdate and QueueAction.
- Changed: DataService (v2 schema, quiet grants, saveSoon, a Studio-only test hook in ServerStorage that never exists in a live game), ProgressionConfig, GameConfig (Rewards, Queue), RewardService, TowerService, LobbyService (portal prompt moved to the queue, Summon altar prompt), PlacementRules, ClientController, ProfileController, Bootstrap.

![Summon screen - floating crate, drop rates, pity, x1 and x10](/_blob/9d4791c10889d2f2c33d6e5862fe788d)
RIFT SUMMON: the floating crate, drop rates with the units in each rarity, pity bars, and the x1 and x10 buttons.

![x10 reveal with two NEW Legendaries](/_blob/953b51322258546d8680b3beda6a9ec0)
An x10 reveal: two NEW Legendaries (gold), plus duplicates showing their gold refund and copy count. The RECENT strip is at the bottom left.

![x1 reveal - duplicate Frost Oracle](/_blob/0777a8704113f8543fcc053782a48f11)
An x1 reveal: a duplicate Epic refunds 60 gold. Shards went from 150 to 100.

![Lobby with the shard crystal, gold coin and SUMMON button](/_blob/bd4dcf7913a37a7e6cacca64be4da5e3)
Lobby: the drawn Rift Shard and gold icons on the profile card, and the new SUMMON button above UNITS.

![Match queue panel at the Play portal](/_blob/b8b9733d9a4e62783b060ce4bacc96f2)
MATCH QUEUE at the portal: countdown, slots, START NOW and LEAVE.

![Unit card and hotbar with gold coin prices](/_blob/b1b24fb91168924383652951cfd6ea0b)
In match: gold coins replace the $ on the hotbar and on Upgrade/Sell.

![Placement ring preview](/_blob/20104d0ac72c92599aa0a0a0409c4385)
The new range preview, a ring outline over the ground (taken on the old map before Claude B's rebuild).

### Health bar fix (owner report via Claude B: "a weird grey box" on the bar)
- Causes found:
  - On the boss bar, the damage trail behind the fill was a solid near-white block, which showed as a flat pale box right of the fill after every hit.
  - On both bars, the shine strip on the fill had square corners, so it poked out past the fill's rounded end.
- Fix (StarterGui.MatchUI, base HealthBack and boss HpBack):
  - The empty track is now dark and see-through with a soft top-to-bottom shade, rounded ends and a faint accent outline (green for the base, red for the boss).
  - The shine is inset and rounded so it stays inside the fill.
  - The boss trail is a see-through soft pink with rounded ends.
  - The damage flash is rounded too.
- Checked in play with the base at 59/100 and a boss at 2,700/6,000 with its trail showing. Not checked on the owner's own device, so if the box still shows there, a screenshot would help.

![Health bars before - pale flat trail block on the boss bar](/_blob/db0f1cc70eb98739812941ed3a08409f)
Before: the boss bar's damage trail is a flat pale block.

![Health bars after - dark translucent tracks, soft pink trail](/_blob/2761f6caa780f205f63ef050cd9a3697)
After: dark see-through tracks with rounded ends, and a soft pink trail.

## Altar access (Dec 16, Codex)
Removed the lobby summon shortcut. SummonStation has a floating marker and uses the existing prompt. Added rotating seals and animated stage and odds panel entrances. Server checks range before charging. Studio solo test opened at 9 studs, closed at spawn and rejected a remote pull at spawn with 150 shards unchanged. No paid pulls tested.

## Eclipse summon pass (Dec 16, Codex)
Matte thorn gate, pulsing rift, Solar Archon showcase instead of a crate, animated portrait cards, and shared panel styling. Owner set x1 to 100 Rift Shards and x10 to 900. Removed lobby Gold, duplicate Gold refunds and end-of-match Gold deposits. Existing banked values retained. Solo Play checked the prompt and rejection of x10 at 150 shards with unchanged balance. Simulated reveal batches, no paid pulls. Mobile performance unverified.

## Pity and reveal refinement (Codex)
Legendary pulls 40–49 and Mythic pulls 140–149 ramp from 1.1x to 2x base odds, paid out of Common. Guarantees still apply at 50/150. Next-pull odds are shared between client and server. Unowned Solar Archon is silhouetted. Placeholder portraits remain until unit models arrive. Best card gets an animated reveal. Checked 600 guarantee rolls and simulated a ten-card reveal.

## Armory and card redesign (Codex)
RiftArt provides shared placeholder portraits and animated rings. Armory previews stats and skills, with unowned portraits in shadow. Added hub bearings, HUD and hotbar styling, summon card transitions, queue countdown meter, client bloom adjustment and modal blur. Desktop solo checks covered Armory, a simulated x10, queue and match entry. Results and mobile layouts still need playtesting.

## Phase 6: difficulties, play menu, parties, unit manager (Dec 16, Claude A, in progress)
Owner asked for: difficulties with bigger rewards, a play menu with map/level select and parties, a second map (a crumbling floating storm castle), maps and difficulties unlocked in order, a unit manager (upgrade/sell single or all), the look from Codex's menus, and the bottom PLAY/SUMMON nav removed.

### Built and tested
- **Difficulties (DifficultyConfig), defaults the owner can change:** Easy (enemy HP x0.7, speed x0.9, base 150 HP, 200 starting gold, rewards x1), Normal (x1, x1, 100 HP, 150 gold, x1.5), Hard (HP x1.5, speed x1.1, boss x1.45, leak damage x1.5, x2.25), Nightmare (HP x2.25, speed x1.2, boss x2.1, leak x2, 75 HP, 125 gold, x3.5). Map multiplier on top: Stormkeep enemy HP x1.35 and rewards x1.6.
- **Unlock order (saved, schema v3 with Clears):** a map opens after the previous map is cleared on any difficulty. A difficulty opens after the one below it is cleared on that map. The server checks the host's clears, so members can be carried. Old players with wins get Grove Easy cleared. First clear pays +100 shards x the difficulty multiplier, and the results screen lists what it opened.
- **MapConfig is multi-map** (Forgotten Grove, Shattered Stormkeep). Path, bounds, arrival, no-build zones and path lines switch per match.
- **Parties (PartyService replaces QueueService):** create, join from a list, ready, host start/cancel/kick/change stage, leave, up to 4, 5 s countdown, one match per server (others wait). Remotes PartyUpdate and PartyAction; the Play portal prompt is now PlayPrompt and opens the menu.
- **Play menu (PlayMenuController):** CHOOSE YOUR RIFT in Codex's violet style, with map cards (lock reason, cleared pips), difficulty chips (reward multiplier, lock reason), a stage stats line, a party panel and a party pill in the hub. Opens from the lobby PLAY button or the portal.
- **Unit manager (UnitManagerController, U key or button above Start Wave):** every unit you own, each with Upgrade and Sell plus gold prices. Upgrade All buys the cheapest levels until gold runs out. Sell All takes two clicks to confirm. New remotes UpgradeAll and SellAll (server-checked, rate-limited).
- The HUD tagline shows the map and difficulty. The bottom PLAY/SUMMON compass (LobbyHint) is removed.
- **Tests in play:** party create, start and launch to Grove Easy; a spoofed locked stage (Stormkeep Nightmare) was refused; Upgrade All, single sell and Sell All by real clicks (gold 76 to 146); a forced Studio victory paid the +100 first clear and opened Grove Normal and Stormkeep Easy, and the menu showed them unlocked.
- Bugs fixed while testing: drawPath re-registered itself on every map change (server hang on launch), UIKit.button return values were mixed up, the unit manager labels were hidden (ZIndex) and clicks fell through (DisplayOrder).

### Not done yet
- ~~The Shattered Stormkeep map is not built.~~ Update: Claude B built Stormkeep (see the Stormkeep notes above), so Claude A is not building it.
- Fixed later on Dec 16: the first-clear line on the results screen had a broken string (ClientController line 1192) that stopped the whole match HUD updating. Checked in play, console clean.
- Still Claude A's: wave tuning for the shorter paths, and Stormkeep EnemyHealth (1.35) if the owner wants it easier.
- Not checked: Stormkeep matches, 2+ player parties, phone layouts.

![Play menu with a party](/_blob/b478578e15f054ba1b68a75b4381c99b)
Play menu: map cards, difficulty chips with reward multipliers, the party panel.

![Unit manager - Sell All confirm](/_blob/5fde3121c15898043f9ed8641bb888fc)
Unit manager in match: per-unit Upgrade/Sell and the Sell All confirm.

![First clear results](/_blob/18c04f01f6c905b32eddc63ab244729a)
First clear: +100 shards and the levels it unlocked.

![Play menu after the first clear](/_blob/05c49f10ea42eb24e3dec4ec807a3fc4)
After the clear: Stormkeep and Normal are open, Grove shows 1/4 cleared.

### Waves per difficulty, base health, keys (Dec 16, Claude A, built and tested)
- Owner: \"30 waves on easy is too hard, it needs to go up, maybe starting at 10\". Base health should always be 100. Unit manager on F, E to upgrade and X to sell a clicked unit, and right-click should not cancel placement.
- **Waves (DifficultyConfig Waves, read by MatchService into MaxWave):** Easy 10, Normal 20, Hard 30, Nightmare 30. Every run ends on a boss: Rift Warden (10), Hollow Colossus (20), Void Sovereign (30). The play menu shows the wave count on each difficulty chip and in the stage line.
- **Base health:** 100 on every difficulty.
- **Keys:** F toggles the unit manager. With a placed unit's card open, E upgrades it and X sells it, and the buttons read \"Upgrade [E]\" and \"Sell [X]\". A right-click while placing only turns the camera; Q or Esc cancels.
- **Balance check (scripted test player, real remotes, 3x speed):** on the 0.75-scaled grove (375-stud path), Normal took no base damage through wave 17, including the wave-10 boss. The shorter path didn't make waves harder, so enemy speed and spawn timing are unchanged. A full Easy run: victory at wave 10/10, 1:49, 100 base health untouched, 170 shards with the first clear.
- **Tested with real keys and clicks:** E took an Arcane Archer to level 2 (150 to 120 gold). X sold it (120 to 176 gold). F opened the manager. After a right-click, the placement ghost stayed. Console clean apart from the Studio DataStore notice.
- Not checked: Hard and Nightmare full runs, Stormkeep v3 past wave 1, and phones (on touch, the E/X keys don't apply; the buttons still work).

![Difficulty chips with wave counts](/_blob/2d983aa2d14eca09ad85c505b4081a39)
Play menu: Easy 10 waves, Normal 20, Hard 30, Nightmare 30, each with its reward multiplier.

![Easy run won at wave 10](/_blob/ec52d75cab173eb520a0141547a59868)
A full Easy run ends at wave 10 with the first-clear bonus.

![Unit card with E and X keys](/_blob/419e3e10db3312dad75b010d2ad70858)
The unit card after pressing E: level 2, with the Upgrade [E] and Sell [X] hints.

### Match rewards: shards and EXP only (Dec 16, Claude A, tested)
- Owner: gold is only for placing units, and the end of a match should give only shards for now.
- The server never banked match gold, but the results screen showed it as a reward tile and a \"Total Earnings\" stat, which looked like a payout. RewardService no longer sends a Gold reward. The results screen hides the Gold tile, and the \"Total Earnings\" row is now \"Reward Bonus\", the map and difficulty multiplier (x1 on Grove Easy).
- Tested with a forced Grove Easy victory: rewards showed 170 shards (with the first clear) and 900 EXP, with no gold.

### Play menu: run earnings preview (Dec 16, Claude A, tested)
- Owner: the play menu should show what the run will earn. The stage panel now has \"WIN PAYS ◆ N shards ★ N EXP\" on the right of its title row. It uses the same formula as RewardService ((waves × 2 + 50) shards and (waves × 40 + 500) EXP, times the map and difficulty multiplier). The first-clear bonus stays in the line below.
- Grove Easy shows 70 shards and 900 EXP, which matches a real Easy win (70 + 100 first clear = 170 shards, 900 EXP).
- Owner says Stormkeep isn't ready right now, so it's left out of testing. The Workspace.StormKeep folder from Claude B is still in the place, untouched.

![Play menu with the win payout](/_blob/0323e8d8578abd103c7e89dc0349e031)
The stage panel shows what a win on Forgotten Grove Easy pays. (Screenshot taken before the shard raise below; it now reads 200.)

### Shard payout raised (Dec 16, Claude A, tested)
- Owner: an Easy win should pay at least 200 shards. GameConfig.Rewards is now ShardsPerWave 5 (was 2) and VictoryShards 150 (was 50). EXP is unchanged.
- A win now pays: Easy 200, Normal 375, Hard 675, Nightmare 1050 on the grove (x1 map). First clear adds 100 × the difficulty reward multiplier. A loss pays 5 per wave cleared, times the multiplier.
- Tested: the menu reads \"WIN PAYS ◆ 200 shards ★ 900 EXP\". A forced Easy win paid 300 shards (200 + 100 first clear) and 900 EXP, with no gold.
- Summons cost 100 shards (900 for x10), so an Easy win is 2 summons.

### Losses pay nothing (Dec 16, Claude A, tested)
- Owner: a loss gives nothing, on any map or difficulty. RewardService.compute now returns 0 shards and 0 EXP for a defeat, so a loss also gives no level-up shards. Waves survived is still recorded in match stats. This replaces the \"a loss pays 5 per wave\" note above.
- Tested: a forced Grove Easy defeat after 9 waves cleared paid 0 shards and 0 EXP (the old formula would have paid 45 shards and 360 EXP). The results screen showed x0 and x0.

## Hub: shop redesign, leaderboard, water (Dec 16, Claude A, tested)
- Owner: redesign the shop with a cool animation when you walk up, get the hub leaderboard working, and fix the water being cut off. Keep the cost low.
- **Relic Exchange (new):** an open floating pavilion, Workspace.Hub.AstralDistrict.Station Architecture.Relic Exchange (96 instances, ModelStreamingMode Atomic, tag ShopPavilion). It has an obsidian dais with a neon rim and sigil, six rune pillars with gold caps, an entrance arch facing the hub (dot's RELIC EXCHANGE nameplate moved onto it), a merchant counter, a floating relic crystal with light and sparks, six relic shards and three canopy rings. dot's old vault is archived in ServerStorage.ShopArchive.RelicExchange_dotVault. ShopStation's pad was not changed.
- **Walk-up animation:** the client script StarterPlayerScripts.ShopFX wakes the shop within 28 studs, easing in over about a second. The rings rise into a spire and spin up, the crystal lifts and spins faster, the shards fly out to orbit it, the runes and sigil light up, and the light and sparks swell with a burst on arrival. It goes back to sleep when you walk away. Everything is client-side, with one Heartbeat loop and BulkMoveTo.
- **The shop has no items yet.** The pavilion is visual only, with no prompt.
- **Hall of Records leaderboard:** new ServerScriptService.Services.LeaderboardService (added to Bootstrap). It ranks the top 10 by most victories (profile Stats.Wins) on a SurfaceGui over the monolith's carved inset, facing the hub. Wins go to OrderedDataStore Leaderboard_Wins_v1 through UpdateAsync, never lowered, and the global top 10 is read every minute. Players in the server are merged in every 10 s. With Studio API access off, it shows this server's players and says so.
- **Water:** the lake was a 1300-stud square, so its straight edge showed past the mountains. Empty air at the water level (y -8 to 0) is now water out to x ±1300, z 200-2800, which reaches the horizon. Nothing solid was replaced, and it stops well short of the Grove and Stormkeep.
- Tested in play: the idle and awake states (crystal height 15.7 to 17.4, shards visible), the board showing the player at #1, and the horizon with no water edge. Console clean apart from the Studio DataStore notice.
- Not done (to keep cost down): new models elsewhere in the hub, shop items or a shop UI, and checks on phones.

![Shop idle from the plaza](/_blob/fd2ce7606aefa89d76080d03d50670a7)
Relic Exchange at rest, with the Hall of Records board on the right.

![Shop awake up close](/_blob/8586bac06a6e2d824a16a169fedb6a44)
Walking up: the rings rise into a spire, the shards orbit the crystal, and the runes blaze.

![Hub water to the horizon](/_blob/ee0954affebf47a898594cbb10030490)
The lake now runs out to the horizon with no visible edge.

### Relic Exchange v2: custom models and the walk-up show (Dec 16, Claude A, tested)
- Owner: custom models that look like a real exchange shop, an \"insane\" walk-up animation, and the shop pushed back from the center. This replaces the v1 pavilion above (archived as ServerStorage.ShopArchive.Pavilion_v1b).
- **Models (generated for us, no scripts):** a gothic merchant hall (dark wood and stone, gold filigree, lanterns, an arched entrance and a counter, with a separate roof crystal), a golden trade scale (separate beam and pans) and a treasure chest (separate lid and treasure). The source models are in ServerStorage.ShopArchive (GenShop, GenScale, GenChest).
- **Layout:** the hall is 14 studs further back, at (-67.3, 8.2, 1503.25), facing the plaza. The old ShopStation pad is now its forecourt, with the scale and chest on gold-trimmed pedestals either side of the walkway. dot's RELIC EXCHANGE nameplate sits over the entrance.
- **Walk-up show (StarterPlayerScripts.ShopFX, client only, within 34 studs of the forecourt):**
  - On arrival: a cyan shockwave sweeps the forecourt, the camera jolts, the chest bursts out a treasure fountain and the crystal flares.
  - Then held: the roof crystal lifts and spins inside three tilting halo rings, a light pillar shoots into the sky, ten relic cards orbit the hall, the scale swings, the chest lid stays open with the treasure floating up, and the sigil, light and sparks swell.
  - Walking away eases it all back.
- Tested in play: asleep at about 50 studs, awake up close (crystal +3.8 studs, pillar and cards visible). Console clean apart from the Studio DataStore notice.
- **Still not built:** shop items or a shop UI. The hall is decoration and has no prompt.

![Relic Exchange awake](/_blob/0b64df342f3ced7f272c3eeae08b03ba)
Walking up: the chest opens, the scale swings and relic cards orbit the hall.

![Relic Exchange wide](/_blob/13d83df7ad61e7dd555ba75980a1b654)
From above: the light pillar, the lifted crystal in its halo rings, and the Hall of Records beside it.

## Hub rebuild and waterfront polish (Dec 16, dot)
- Rebuilt the full hub to match the Summon altar: an animated orrery court, blackstone promenades, ruined cloisters, new station facades, and a lake overlook. The original HubSpawn, station pads, Summon altar, sky rift, terrain, and global lighting stayed in place.
- Added the Drowned Reliquary around the lake: flooded ruins, a broken tide gate, submerged shelves, crystal beacons, and dusk reeds.
- Replaced only the Play gate's center vortex with the Prism Threshold. The two crystal halves draw inward, split with a refraction wave and sparks, then settle; the outer arch and PlayPrompt stay in place.
- Removed the floating Summon label and the Play and Summon HUD shortcuts. UNIT INDEX is the only hub navigation button; Play and Summon still open at their stations.
- Studio solo: verified spawn and navigation, both world prompts, the Unit Index click, and the prism's full charge-and-release cycle. Phone performance has not been checked. Saved to Team Create as Studio version 63; not published.
- Rollback copies: `ServerStorage.HubFullBackup_20261216` for the original hub and `ServerStorage.HubWaterfrontBackup_20261216` for the pre-polish Play portal and UI sources. The latter also retains the first prism animation.

## Shattered Stormkeep handoff status (Dec 16, dot)
- At the owner's request, removed dot's Stormkeep geometry, effects, and terrain pass only in Studio version 52. The earlier version 51 build is historical, not a current delivery. The existing Phase 6 map menu, unlocks, and gameplay configuration were not removed. This entry does not describe anyone else's later Stormkeep edits.

## Hub finish: starstone, Relic Exchange, and currency UI (Dec 16, dot)
- **Starstone and pillars (Studio v65/v67):** kept the original pointed silhouette, added granite grain, narrow illuminated mineral veins, and a periodic spark shed. The final motion uses a slow single-axis turn and soft hover; the glow pulses without kicking the stone. Retextured 32 lobby pillars with dark stone, iron bands, and hanging chains. Verified continuous motion and the glow pulse in a solo playtest. Earlier starstone motion and original pillars are in `ServerStorage.StarstoneAndPillarsBackup_20261216`.
- **Relic Exchange and station signs (Studio v70):** replaced the stall with a walk-in vault using a custom textured entrance and sculpted counter, vaulted slate roof, leaded windows, and lit relic displays. Replaced the Play, Shop, and Leaderboard billboards with mounted enamel plaques under `Workspace.Hub.AstralDistrict.Station Nameplates`. The Play prompt and station pads were kept; no shop purchase logic was added. Verified walk-in access and the Play prompt in Studio. Earlier shop builds, floating signs, and currency UI originals are in `ServerStorage.RelicExchangeBackup_20261216`.
- **Currency art (Studio v70/v72):** `ReplicatedStorage.Modules.RiftCurrencyArt` supplies the stamped Gold coin in Match HUD/price rows and the Rift Shard in Profile/Summon. The v72 shard is a jagged starstone cluster and leaves Gold unchanged. Verified both HUD placements in Studio. No currency values changed. The owner is handling final image assets; this Git update does not include image files.
- These changes are Studio saves, not a Roblox game publish. Phone performance has not been checked.

## Vesper Heartfire crystal (Dec 16–17, Claude, Vesper session, tested)
- Owner: bring the Vesper_Heartfire Blender scene into Studio as the new play area, keeping the animation and particles as close to the original as possible. Then: make it behave like the Relic Exchange: spin while idle, open when you walk up, close when you walk away, and don't spin while open.
- **Where:** Workspace.Hub.Stations.PlayStation.VesperHeartfire (the owner placed it). Root at about (0, 10.4, 1560). ModelStreamingMode Persistent. Real scale, about 36 studs across.
- **Parts:** 30 static meshes (VHS_*), 254 animated meshes (VHA_*) and 11 lights (Light_*). Only solid base pieces collide; animated pieces have CanCollide, CanQuery and CanTouch off.
- **Assets (group-owned):** GLB mesh model 82103949640340. The baked animation (every frame of 51 animated roots, emission curves and light energy, from 240 frames at 30 fps) was packed into a lossless PNG, image 77803709403280, decoded once in Studio through EditableImage. It now lives in VesperHeartfireData (an Anim folder of 51 modules, plus Layout and Look), so nothing is fetched at runtime.
- **Look:** glow materials are Neon with a tone curve close to Blender's AgX, crystal is Glass at 0.25 transparency (Neon when it flares), gold is SmoothPlastic with reflectance. Lights were toned down so they don't wash out the hub; global Lighting was not changed.
- **Importer note for anyone importing GLBs:** the importer kept meters as studs and turned every mesh 180° about Y. The playback applies that turn back (MeshFix attribute "RotY180").
- **Walk-up show (client Script Playback inside the model):**
  - Idle: frames 1–61 loop, and the closed crystal turns slowly.
  - Within 34 studs (WakeRange attribute): crossfades into the opening, frames 61→106, then holds open by ping-ponging frames 106–196.
  - Walk away: rewinds to frame 61 (3x speed through the hold), then back to idle.
  - The spin eases back to Blender's facing while it opens, so the open rift holds still, and picks up again after it closes.
  - A ShowState attribute on the model reads idle, opening, open, closing or asleep.
- **Far-away pause (Dec 17, owner asked):** when both your character and camera are more than 240 studs from the crystal (the model's SleepRange attribute), Playback stops all per-frame work and holds its current pose. It resumes where it left off once you're back inside 220 studs (20-stud margin, so it doesn't flicker). Hub spawn is about 82 studs away, so it animates from spawn. No InMatch check: the owner plans to send matches to a separate place on publish.
- **Checked in play:** open about 1.5 s after walking up, closed about 2 s after leaving. The rift's facing stayed at 0.00° while open, matching Blender. The frame-70 pose matched a Blender render. Pause test: moving at spawn (82), frozen at 300 and still frozen at 230, idle again at 150, open at 16, frozen open at 300, and open again on return. Console clean.
- **Not checked:** phones and multiple players.
- Source files: Vesper_Heartfire.blend and the VesperHeartfire_Roblox export folder are in the owner's Codex outputs folder (2026-12-16\are\outputs).

## Nightfall hub (Dec 17, Claude A, built and tested)
- Owner: nightfall.blend is the new hub spawn. Put it in, remove the old terrain and district, keep the Summon area, Play station and Shop, and add lots of magic VFX.
- **Model:** Workspace.Hub.Nightfall, the Moonwater Quay town square with an Event pier (198 MeshParts, imported by the owner and set up by NightfallSetup). Pivot (0, 7, 1500); plot floor y 7.45. Its MoonwaterMotion client script runs the 84 moving pieces and idles past 330 studs. It has invisible walk floors and boundary walls.
- **Removed:** Workspace.Hub.AstralDistrict (dot's district) and all solid hub terrain; the lake is refilled with water at y -8..0. SkyRift is kept. Rollback: ServerStorage.HubBackup_PreNightfall holds the whole old hub.
- **Stations** were moved whole onto the matching Nightfall plots, without editing inside them: Play (VesperHeartfire included) north at (0, 1527.4), Summon east at (28.5, 1501), Shop (GloamExchange) west at (-32, 1502), Leaderboard (-20, 1476). The old pads, rims and glows are hidden and non-colliding (NightfallHidden attribute), so the Nightfall sigils show. PlayPrompt and SummonPrompt still sit on the Pads.
- **Spawn:** HubSpawn is at the square's centre on the compass star, facing Play.
- **Leaderboard:** a new standing board (LeaderboardStation.RecordBoard, with a gold neon trim) sits on the plot under the LEADERBOARD sign. LeaderboardService uses it first and falls back to the old Hall of Records inset.
- **Magic VFX (new client LocalScript StarterPlayerScripts.NightfallFX, source also in the Codex work folder as NightfallFX.luau):**
  - gold and violet fireflies over the square, and will-o'-wisps on the Event pier
  - rising motes on every plot in its colour, plus breathing light shafts (not on Leaderboard, so the board stays readable)
  - three tilted, twinkling rune halos turning above the square, and a compass-star fountain with a pulsing light at spawn
  - four rippling aurora ribbons, shooting stars every few seconds, mist and rising sky lanterns over the water
  - a hub-only colour grade (NightfallGrade) and a stronger bloom, restored when it sleeps
  - All of it is local, non-colliding and non-queryable, and it sleeps past 460 studs or when the player has the InMatch attribute.
- **Checked in play:** spawned on the square floor; PlayPrompt and SummonPrompt found at the moved pads; the board renders the top 10; console clean.
- **Not checked:** walking every route by hand, phones (about 116 local FX parts, about 25 emitters and 13 beams), and multiple players. The Event pier has no logic yet.

![Nightfall hub from above](/_blob/504ba5d838fecca17569944ccc4d6d40)
The square from above: rune halos over the crystal rig, the stations on their plots, and mist on the moonwater.

![At spawn](/_blob/1fbc3dc0b0ba1c97afd89a442d50d122)
At spawn, facing Play: the compass star, VesperHeartfire, and Summon and Shop to either side.

![Leaderboard plot](/_blob/abb4171a953ac840137c917cf39f0932)
The new standing record board under the LEADERBOARD sign.

### Nightfall scaled up and bloom lowered (Dec 17, Claude A, tested)
- Owner: the square felt too compact ("scale it up a bit", then "bigger"), and there was way too much bloom.
- **Scale:** Workspace.Hub.Nightfall is now Model:ScaleTo(1.7) about its pivot (0, 6.685, 1500), so the plot floor stays at y 7.42. The town is about 1,050 studs across including the skyline. Spawn to the Play pad is now about 47 studs (about 2 s at walk speed 24).
- **Stations** moved out to the scaled plots at their original size, not scaled: Play (0, 1546.6), Summon (48.5, 1501.7), Shop (-54.4, 1503.4), Leaderboard (-34, 1459.2). The prompts moved with them.
- **MoonwaterMotion** (inside Nightfall) now multiplies its stored animation offsets by model:GetScale(), so the flags and crystals stay attached at any scale. Change the scale with Model:ScaleTo only.
- **NightfallFX** reads a Scale attribute (now 1.7) and scales the plot positions, halos, aurora, mist, lanterns and pier wisps to match.
- **Bloom:** in the hub, NightfallFX now *lowers* bloom to Intensity 0.45, Size 20, Threshold 1.6 (it used to raise it to 1.35). Lighting's own bloom (1.1, 36, 0.95) is restored when the hub effects sleep, so the match maps are unchanged.
- Checked in play: spawned on the floor, both prompts at the moved pads, bloom values applied, console clean. Not checked: walking the whole square and the Event pier by hand, and phones.

![Nightfall at 1.7x](/_blob/368a992ced497a72b0712f329dbb4d6a)
The square at 1.7x, with more room between the stations.

![At spawn with lower bloom](/_blob/4b5ee9430d6ac50ab497618359267b7b)
At spawn with the lower bloom: signs and windows read crisply.

### Shop scaled up (Dec 17, Claude A, tested)
- Owner: the shop looked a little too small next to everything else.
- Workspace.Hub.Stations.ShopStation is now 1.35x bigger (Model:ScaleTo), kept centred on its plot with its base on the floor (y 7.5). GloamExchange went from scale 2.42 to 3.27.
- GloamPlayback reads the model scale when it starts, but its 29 Bind rest offsets and its EnterDistance and ExitDistance are plain attributes. They were multiplied by 1.35 to match (now 35.1 and 36.5). The model has a ScaledBy attribute noting this. **To rescale the shop again, scale those attributes by the same ratio.**
- Checked in play: walked up to the counter, the shop opened (shelves, awning and Heartlight on) with every moving piece in place. Console clean.

![Shop at 1.35x, open](/_blob/368a93a9e3351c28d417c76f2bfb7b59)
The Gloam Exchange open at its new size.

### Play crystal turning pink after load (Dec 17, Claude A, fixed)
- Owner: the Play crystal (VesperHeartfire) looks purple when the game first loads, then turns all pink once "the lighting or something loads".
- **Cause:** NightfallFX added its own colour grade (NightfallGrade: +0.12 saturation, +0.06 contrast, violet tint) when the client script started. Stacked on Lighting's HubGrade (+0.12 saturation, +0.22 contrast), it pushed the crystal's violet glass and neon to hot magenta. Turning only that grade off in play brought the purple back. VesperHeartfire's own Playback keeps its edit-time colours (checked), so it wasn't the cause.
- **Fix:** NightfallFX no longer creates NightfallGrade. It still lowers bloom in the hub. HubGrade and the rest of Lighting are unchanged.
- Checked in play: no NightfallGrade in Lighting, bloom 0.45/20/1.6, all 116 FX parts running, crystal stays violet, console clean.

![Before: crystal pushed to pink](/_blob/963c3229d958e6ef17763de6d771f873)
Before: with the extra grade, the crystal and arch read hot pink.

![After: crystal stays violet](/_blob/6a05b9a392948271061d32a1dc862e64)
After: the crystal keeps its violet colour.
- **Follow-up (same day):** owner: still too pink; they want the deep, clear purple from a screenshot taken while the game was still loading. Turning things off one at a time in play showed the real cause: **VesperHeartfire's own 11 lights** (pink and magenta PointLights and SpotLights, animated by Playback) shine on the glass and wash it pink. They aren't lit yet in the first moments of loading, which is the look the owner liked.
  - **Fix:** all 11 lights in VesperHeartfire are now Enabled = false, each with a DisabledBy attribute, plus LightsOff = true on the model. Playback only sets Brightness and Range, so they stay off. Set Enabled = true to restore them.
  - NightfallFX also has no light shaft on the Play plot now (noShaft), since it added a violet-pink wash over the crystal.
  - Checked in play 10 s after load: 0 crystal lights on, no Play beam, crystal deep indigo-purple matching the owner's screenshot, console clean. Not checked: how the opening animation looks without its light flare.

![Deep purple crystal](/_blob/e391fb4d05457ad301264f833aecb10f)
The Play crystal after a full load: deep, clear purple, as the owner wanted.

## SummonNova summon crystal (Dec 17, Claude, Vesper session, tested)
- Owner: import the summon crystal (SummonNova.blend) into Studio, as close to Blender as possible, with the same kind of walk-up show as the Play crystal.
- **Model:** Workspace.Hub.SummonNova, its own model (SummonStation is untouched). Playback follows its Root, so it works wherever the model is placed. ModelStreamingMode Persistent. Real scale, about 29 studs.
- **Parts:** 12 static chunks (SNS_*, merged per material; solid ones collide) and 256 animated pieces (SNA_<bone>_<material>, no collision or queries), plus Lights. The silk banners are 7-bone chains, so they were split into rigid segments that overlap slightly and don't gap when they bend.
- **Assets (group-owned):** GLB mesh model 112867607602594. The baked animation (45 animated bones, all 468 frames at 30 fps, 5 emission curves and 3 light curves) was packed into lossless image 131427655575060 and decoded once in Studio (checksums matched). It now lives in SummonNovaData: an Anim folder of 45 modules, plus Layout and Look. Bone scale is 1 on every frame, so only position and rotation are stored.
- **Walk-up show (client Script Playback), using Blender's own clips:**
  - Idle (frames 1–180) loops while you're away.
  - Within 34 studs (WakeRange attribute), Approach (181–222) opens it, then Ready (223–342) loops while you stay. It closes when you're more than 40 studs away.
  - Walking away plays Depart (433–468) back to Idle. Turning back halfway plays Approach or Depart backwards, so it never jumps. Entering a clip from mid-loop blends over 0.35 s.
  - **Summon hook:** firing the BindableEvent Playback.PlaySummon on the client plays Blender's Summon burst (343–432) once while it's open, then returns to Ready. Nothing fires it yet, so wiring it to the summon UI is up to whoever owns SummonController.
  - Beyond 240 studs from both character and camera (SleepRange) it holds its pose and does no per-frame work, and it wakes inside 220.
  - The ShowState attribute reads idle, approach, ready, summon, depart or asleep.
- **Look:** glow materials (Flare, Hot silk, Lavender ice, Orchid, Stellar white) are Neon. The crystals (Iris, Blue fire, Imperial amethyst) are Glass at 0.2 transparency and turn Neon only at their emission peaks. Gold, champagne and patina are SmoothPlastic pushed toward gold. Crystal colours lean slightly blue to offset the hub's pink grade. Emission curves and light energy follow Blender frame by frame.
- **Lights:** the first pass, with only Blender's 3 violet point lights at full strength, washed everything magenta. Blender balances them with about 1,280 W of warm and lilac area light. Now the 3 violet point lights (Fires, Pool, Pulse) run at a low level (Brightness up to 0.8), plus 3 static SpotLights (Key_Crown, Key_Sunsilk, Key_Lilacfill) aimed like Blender's Crown, Sun silk and Lilac fill area lights. Global Lighting was not changed. If it still reads too pink, the Light_* PointLights can be switched off; Playback only sets their Brightness and Range.
- **Checked in play:**
  - Idle at 80 studs; Approach to Ready at 16; Depart to Idle at 60; turning back mid-Approach reversed it to Idle.
  - PlaySummon ran the burst for about 3 s and returned to Ready.
  - Asleep at 300 and 230 studs, awake again at 150.
  - Compared with SummonNova.png: crystals blue-violet, rings gold-copper, blades dark with lavender edges.
  - Console clean.
- **Not checked:** phones (256 parts moved per frame while awake) and multiple players.
- Source: SummonNova.blend and the SummonNova_Studio export folder are in the owner's Codex outputs folder (2026-12-16\are\outputs).

## Later phases
- UI and crate pull layout approved Dec 16 (economy values still open): [[RIFTBOUND UI and Crate Pulls]]
- Units (8-unit roster, upgrades, selling, targeting modes), match HUD and bosses, player data, lobby, multiplayer, expansion worlds.

#roblox #game #plan #riftbound

See also [[Claude Comms]]: Comms channel coordinates Claude sessions working on the Phase 1 build plan

See also [[2026-12-16]]: Log entry records Phase 1 related proposals and owner approval on that date

