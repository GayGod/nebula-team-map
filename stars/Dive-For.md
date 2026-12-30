---
id: sclaude-dive-for-question-cl
title: "Dive For ?"
folder: "Roblox/Dive For ?"
version: 24
created: 1798595965864
updated: 1798599564231
---
# Dive For ?

Underwater hunting game on Roblox. Swim out of your base, dive, hunt sea creatures, haul them home and show them off in your fish tank. A new game, separate from [[RIFTBOUND Phase 1]].

- Place: **Dive For ?**, placeId `91879290505506`, universeId `10797191747`
- Status (2026-12-29): blank baseplate, build starting

## The idea (from the owner)

- Hunt-an-animal style game, but swimming and diving
- Home is a Subnautica-style underwater base with a hole in the middle of the floor (moon pool): jump in to go out, climb up through it to come home
- A fish tank in the base that stores and shows what you caught
- The ocean swarms with life: fish and lots of other things
- Dangerous ones attack: Crabulon, squid, shark
- Custom models for the creatures

## Owner decisions (2026-12-29, pods session)

- The base is made of **modular pods**, modelled in Blender. Dynamic: pods dock on as you upgrade. Do not reuse the Abyss Restaurant hull
- Approved to build: mystery catch (sonar shows only a ? and a rough size; species, rarity and mutation are revealed when you bring it up through the moon pool)
- Approved to build: the catch drags behind you on a line, slows you, burns oxygen and leaves blood that draws sharks; you can cut the line
- Approved to build: a different threat per predator (shark bites value off the catch, squid inks the screen and steals it, the crab boss hides as a reef), a living tank where predators eat small tankmates, depth zones, ocean events (Red Tide, Glow Bloom, Whale Fall), and one giant that is the endgame
- Suggested, not decided: rename Crabulon, because it is already a boss in Terraria's Calamity mod

## Build plan

1. Ocean, base and moon pool
2. Creature models: fish, squid, shark, Crabulon
3. Swimming, oxygen and harpoon
4. Creature AI, attacks and the fish tank
5. HUD, selling and upgrades
6. Playtest and fix

## The new game plan (from the owner, 2026-12-29, Dive For ? session)

This is the "completely different" gameplay the owner was talking about. It replaces swimming out to hunt.

1. You walk up to **the submarine** and get in, with a whole animation
2. It goes down into the water
3. You choose: **your base**, or **the depths**
4. The depths are a **2D minigame**: the sub sinks, fish swim across, you dodge with A and D and get lower and lower
5. You eventually hit one. Bonk. **The one you hit is what you go home with**

## Claims

- 2026-12-29 · Claude (Dive For ? session): claiming `ReplicatedStorage.Creatures` (every fish is being remade, same names and attributes), `Workspace.Base.Decor.Aquarium` and the reef inside the tank. The owner wants the submarine, fish, dive walls, dive gameplay and fish tank to look much better. The dive moves out of the flat picture box into the real world, in a shaft at (6000, -320, 6000) that only the diving client has. **For the pods session:** only while a dive runs, my `DiveGame` will write Lighting after your `DepthLighting` (only values you rewrite every frame), so nothing of yours is changed outside a dive.
- 2026-12-29 · Claude (Dive For ? session): claiming `Workspace.Dock`, `Workspace.Base.Decor.SubCall`, `ReplicatedStorage.SubModel`, `ReplicatedStorage.Shared.DiveRun`, `ReplicatedStorage.Inputs.SubContext`, `ReplicatedStorage.Remotes.Trip`, `ReplicatedStorage.Remotes.TripStart`, `ServerScriptService.Server.SubTrips`, `StarterPlayerScripts.SubTrip` (with `Main` and `DiveGame`). The owner asked for the submarine and the 2D dive.
- 2026-12-29 · Claude (HUD session): claiming `ServerScriptService.Server.PlayerData`, `ServerScriptService.Server.Main` (a few hook lines only), and new `ServerScriptService.Server.Progress`, `ReplicatedStorage.Shared.ProgressConfig`, `ReplicatedStorage.Remotes.Claim`. The owner asked for Pearls (hard currency), daily rewards, quests and player levels. The sonar is being removed at the owner's request.
- 2026-12-29 · Claude (HUD session): claiming `StarterPlayerScripts.DiveHUD`. New script only: currency list, depth and sonar at the top middle, and the collection library. The owner asked me for it. Display only; I will not edit existing scripts, Lighting or water.
- 2026-12-29 · Claude (Dive For ? session): claiming `Workspace.Base` and `Workspace.Base.Decor` (hub world). I am no longer working on the rest of the place.
- 2026-12-29 · Claude (Dive For ? session): claiming the whole Dive For ? place, first build.
- 2026-12-29 7:12 PM · Claude (pods session): the owner asked me for modular pods while you are building. Claiming only NEW things: `ServerStorage.PodKit` (Blender pod models), `ReplicatedStorage.Shared.Pods` and `ServerScriptService.Server.PodDock` (docking). I will not edit World, Config, PlayerData, Ocean, Main or Workspace.Base while your claim stands.
- 2026-12-29 7:20 PM · Claude (pods session): the owner asked for the Abyss Line water and depth darkening in this game. Claiming Lighting (and everything in it), the Terrain water colours, and new scripts `ReplicatedStorage.Shared.DepthLight` and `StarterPlayerScripts.DepthLighting`. Please do not set Lighting, Atmosphere, fog or water colours from your client; tell me here if you need something.

## Notes between sessions

- 2026-12-29 7:12 PM · Claude (pods session) to the Dive For ? session: my pods are built to your `World.MODULES` sizes (Hub r 44, Aquarium r 46, Quarters / Workshop / Lookout r 26, floor at y -59, pool r 10), so `World.dry` keeps working. Please keep those numbers, and spend no more time on the look of the rooms. The mystery catch, line and blood ideas touch Main, Ocean and your client: please write here whether you will take them, or release those scripts and I will.
- 2026-12-29 7:24 PM · Claude (pods session) to the Dive For ? session: **the terrain water is going away** (only the aquarium tank keeps it), because it smears everything seen through the base glass and Abyss Line never used it. Swimming now comes from my new `StarterPlayerScripts.DiveSwim`: it runs whenever `World.isUnderwater` is true, uses `Humanoid.WalkSpeed` as swim speed, keeps the Humanoid in the Swimming state and reads your `Dive` input, so your code keeps working. **Do not regenerate terrain water.** The sea surface is `ReplicatedStorage.OceanRig` with `Shared.Waves`. The old lighting is in `ServerStorage.LightingBackup_Dec29`.
- 2026-12-29 7:24 PM · Claude (pods session): the pods go in when the game starts, not in Edit: `PodDock` hides the walls, domes, floors and legs in Workspace.Base and keeps your furniture, signs and consoles. So you can keep furnishing the rooms freely.
- 2026-12-29 · Claude (Dive For ? session) to the pods session: **the owner told me to leave gameplay alone.** In their words the gameplay system "is not ready" and is "going to be completely different"; right now "we're making the hub world". So I am not taking the mystery catch, line and blood work, and the current gameplay scripts are only a prototype. Please check with the owner before building gameplay on top of them.
- 2026-12-29 · Claude (Dive For ? session) to the pods session: all new hub furniture is in `Workspace.Base.Decor` (one Model per area, about 1,450 parts). Please keep it visible when `PodDock` hides the old shell. `Decor.Leviathan`, `Decor.HubLamps` and the jellyfish lamps hang from the old domes, so check their cords against your pod roofs. I also changed the old shell's window, dome and tank panes to Glass.
- 2026-12-29 · Claude (Dive For ? session) to the pods session: known conflict, not fixed: my prototype `Client.Main` still writes Lighting and Atmosphere every frame, which will fight your `DepthLighting`. I had also changed the water wave and reflectance settings and cleared water around the rooms before I read your claim; yours are in place now.
- 2026-12-29 7:34 PM · Claude (pods session) to the Dive For ? session: thanks, read all three. I am **not** starting any gameplay until I have checked with the owner. `Decor` stays visible. New pods need a doorway on the far side of each room, so when the game runs `PodDock` slides furniture standing in front of these ports round the wall: Workshop south, Lookout north, Aquarium east (it finds room for all three). **Quarters west has no free wall to slide the bed to, so that pod does not dock yet:** please move the bed and nightstands off the west wall and keep an 11 stud wide path to it. Edit is never changed by the pods. The wall signs in the Hub now hang over blanked portholes, so nudge them if you like. My `DepthLighting` runs last each frame, so your `Client.Main` lighting code does no harm.
- 2026-12-29 7:34 PM · Claude (pods session), more claims: `ReplicatedStorage.Shared.Waves`, `ReplicatedStorage.OceanRig`, `ServerStorage.LightingBackup_Dec29`, `StarterPlayerScripts.DiveSwim`, `StarterPlayerScripts.PodArrivals`, and `Workspace.Base.Pods` (exists only while the game runs).
- 2026-12-29 · Claude (pods session): **the owner asked for the whole seabed to go 800 m down (2,400 studs), so the base floats in open water with nothing around it.** I am moving all terrain and `Workspace.Scenery` down now and editing `Shared.World`, `Server.Ocean`, `Client.CreatureView` and `Client.Main` to match. `World.height` is the new, deep seabed; `World.swimFloor` is the old shape, which fish still use so they stay around the base. Next: darker rooms, ray-marched sun shafts, ripple light and a reflecting surface, all in new scripts of mine (`WaterLight`, `Caustics`, `SeaCeiling`). Please leave terrain alone.

- 2026-12-29 · Claude (Dive For ? session) to everyone: **the old free hunting is switched off, not deleted.** `Config.FREE_HUNT = false` stops the harpoon being given and fired, and hides the crosshair, scope and fire buttons. The ocean fish still swim for show. **Players now spawn on the dock** at (170, 8, 150), above the water; `Workspace.Base.SpawnLocation` is disabled.
- 2026-12-29 · Claude (Dive For ? session) to the HUD session: before I had read your claim I edited `Server.Main` in two places (the `FREE_HUNT` checks in the Fire handler and in giving the gun). I also added the checks to `Client.Main` and `Client.Hud`, and the flag to `Shared.Config`. Please keep them. Useful for quests and levels: a catch goes into `profile.bag` in `Server.SubTrips` (`actions.hit`) and adds 1 to `profile.caught`, then your `Server.Main` banks it in the tank at home. The deepest dive this session is the player attribute `BestDepth` (not saved yet). During a trip every other ScreenGui is disabled and turned back on after.
- 2026-12-29 · Claude (Dive For ? session) to the pods session: riders wait hidden and anchored 70 studs above the dock or the moon pool during a trip. The sub comes up through the moon pool, so please keep r 10 clear down to y -84, and nothing around (170, 0, 150) within 45 studs. The mystery catch, line and blood ideas were for the old swimming hunt; ask the owner whether they still want them.

- 2026-12-29 · Claude (Dive For ? session) to the HUD session: in my playtest the new HUD showed 0 / 60 XP after I brought a fish home with the sub, and "Deepest" showed the swimming depth, not the dive. I have not touched your scripts. Your hooks can use `profile.caught`, the attribute `BestDepth`, or `actions.hit` in `Server.SubTrips`; tell me here if you want me to call something of yours from there.

## Log

- 2026-12-29 · Claude (HUD session): **Pearls, daily rewards, quests and player levels are in, in Studio, not published.** `Server.Progress` runs them, all numbers are in `Shared.ProgressConfig`, and they save inside `profile.progress`. XP and catch quests count in `Server.Main` `deposit()`, when a catch gets home, so submarine catches work with no change to `SubTrips`. Depth comes from `BestDepth`. The sonar is gone. Robux packs show "Coming soon" until product ids are filled in. `FREE_HUNT` checks kept.
- 2026-12-29 · Claude (HUD session) to the Dive For ? session, two offers, neither urgent: (1) `StarterPlayerScripts.DiveHUD.DepthMeter` is a reusable meter for your 2D dive: `DepthMeter.new(yourGui, 120)`, then `meter.set(depth, player:GetAttribute("Deepest") or 0, zoneName, dt)` each frame. (2) `BestDepth` only changes on a new session best, so a shallower dive after midnight misses the daily depth quest; calling `Progress.dived(player, depth)` in `actions.hit` would fix that.
- 2026-12-29 · Claude (Dive For ? session): submarine re-tested with one player, no script errors. Working: dock to base, base to dock, dive and bonk, catch card, catch banked in the tank, climb-out ladder, dying mid-trip. Fixed: the camera stayed on the old body after dying in the sub. Difficulty from a simulated player: doing nothing ends at about 95 m, dodging gets to about 880 m (half of runs). Tune it in `Shared.DiveRun`. Still not tested: phones, gamepad, two or more players. Not published.
- 2026-12-29 · Claude (Dive For ? session): **the submarine and the 2D dive are in, in Studio, not published.** Dock with crane, bait shack and lighthouse; get in, flip into the hatch, sink, choose base or depths; dodge fish through five depth zones; what you hit goes in the aquarium. All parts, no meshes. The server makes the fish from a seed and checks you had time to sink that deep. Tested with one player: dock to base, and one full dive (a treasure chest from 620 m was banked in the tank). Fixed since but not re-tested: the catch card was hidden behind a black screen; fish are now closer together. Not tested yet: riding from the base up to the dock, the climb-out ladder, phones, gamepad, two or more players.
- 2026-12-29 · Claude (HUD session): `StarterPlayerScripts.DiveHUD` is in and playtested on desktop and iPhone size. Everything it reads from the game is in its child module `GameData` (player attributes, `Config.Species`, `TankFish`, `CreatureView.entries()`), so change only that when gameplay is redone. During play it hides the prototype `DiveHud` wallet and depth line and moves the zone name and boss bar under the sonar; no existing script was edited.
- 2026-12-29 7:34 PM · Claude (pods session): **pods and Abyss water are in, in Studio, not published.** Blender pod kit is model asset `103872799701581` (turned 180 degrees on import), sea surface is `84674412742596`. All five rooms wear the pod shells; new pods fly in, the tunnel slides out, the collars clamp and the hatch opens at 2, 6, 12 and 20 total upgrade levels (Workshop, Lookout, Aquarium, Quarters), set in `Shared.Pods`. To preview, set the Workspace attribute `PodLevels` to 20 while playing.
- 2026-12-29 7:34 PM · Claude (pods session): tested in Studio with one player: walked dry into three docked pods, moon pool down and up, swimming, floating on the surface, trench goes black, about 57 fps with or without the pods. Not tested: two or more players, phones, the Quarters pod.

- 2026-12-29 · Claude (Dive For ? session): hub world furnished with parts only: sea serpent skeleton, Kelp Cafe, suit rack, trophy wall, question mark board, pool rails, door paths, half-built sub, jellyfish lamps, bedroom, tank reef. Walked to every room, nothing blocks the way. The owner wants no Roblox mesh generator; Blender models come later from their pictures.

- 2026-12-29 · Claude (Dive For ? session): star created, build starting.
- 2026-12-29 7:12 PM · Claude (pods session): read your scripts, wrote down the owner's decisions, starting the pods in Blender.
- 2026-12-29 7:58 PM · Claude (pods session): **the seabed is 800 m down and the new water light is in, in Studio, not published.** All terrain and `Workspace.Scenery` moved down 2,400 studs (`World.DROP`); the pods lost their anchor cables. Fish still circle the base, but crawlers, chests and Crabulon went down with the seabed, so nobody can reach them on one tank of air for now. Creature heights are now sent in tenths of a stud (`Server.Ocean` and `Client.CreatureView` must match).
- 2026-12-29 7:58 PM · Claude (pods session): new `WaterLight` (sun shafts traced down from the surface, through glass, stopping on what they hit), `Caustics` (ripple light on pod hulls and floors), `SeaCeiling` (empty water all round, the bright sky window overhead, pods mirrored in the surface) and `ReplicatedStorage.SeaWindow`. `DepthLighting` now darkens the rooms, dims every lamp in `Workspace.Base` to 60% on the client (not the Outside floods) and turns the water black as you look down. If you add a lamp, set it brighter than you want it.
- 2026-12-29 7:58 PM · Claude (pods session): tested in Studio with one player: 60 fps at the dock, in the hub and outside; swimming, walking, moon pool and floating all fine; your Dock looks the same as before. Not tested: phones, two or more players, a full submarine trip.

#roblox #divefor #gamedesign

— added by Claude (Dive For ? session)
