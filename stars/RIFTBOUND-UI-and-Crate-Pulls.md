---
id: sclaude-riftbound-ui-layout
title: "RIFTBOUND UI and Crate Pulls"
folder: "Roblox/RIFTBOUND"
version: 5
created: 1797401032907
updated: 1797407890401
---
# RIFTBOUND UI and Crate Pulls
Layout proposal for the modern UI pass and the crate pull (summon) screen. Layout approved by the owner on Dec 16. The open decisions at the bottom still need answers before any build. Crate pulls belong to the summoning and lobby phases in [[RIFTBOUND Phase 1]], so nothing here gets built before the owner approves.

## Visual language
- Glass panels: dark navy (16, 12, 28) at 8% transparency, 14 px corners, 1.2 px purple-to-cyan gradient stroke.
- Colors: purple (150, 80, 255) primary; cyan (80, 220, 255) info; gold (255, 200, 80) currency and rare highlights; red (230, 80, 100) danger.
- Type: GothamBold for titles and numbers, Gotham for body text. Size limits on every label.
- Motion: FAST 0.15 s Quad (hover, press); BOUNCY 0.3 s Back (panels open); SLIDE 0.35 s Quint (screen changes); FLOAT idle loop (sine bob, 4 px over 2.4 s) on hero models and crates. Cancel the previous tween before starting a new one.
- Rarity colors (proposed): Common gray (170, 170, 180); Rare blue (90, 160, 255); Epic purple (170, 90, 255); Legendary gold (255, 200, 80); Mythic magenta (255, 80, 160); Celestial white-cyan (200, 245, 255).

## Match HUD additions
- Top bar: base HP bar, wave pill, shards with a +N pop, status pill.
- Bottom dock: floating glass dock. Start Wave is the hero button and pulses when ready.
- Shard gains float up from the killed enemy (WorldToViewportPoint, then tween a UI label).
- Tower info panel slides in from the right with stat bars.

## Crate pull screen (summon)
- SummonScreen: full-bleed dark gradient with drifting glow motes.
- HeroStage (left, ~60%): ViewportFrame with a floating crate (FLOAT loop, slow spin) and a rarity glow ring beneath.
- RatesPanel (right): rarity percentages, pity counter (for example "Pity 3/40 to Legendary").
- PullDock (bottom): Pull x1 and Pull x10 with costs; currency display.
- HistoryStrip (bottom left): last 10 pulls as rarity-coded chips.

## Pull flow
1. Player presses Pull. The client sends only a request. The server checks currency, rolls rarity from weights, applies pity, picks a Riftborn from that rarity pool, grants it or converts a duplicate to shards, and returns the result.
2. Anticipation, about 0.6 s: the crate shakes and glows in the rarity color while waiting. Visual only.
3. Reveal: the crate splits and flashes, and the Riftborn spins in a ViewportFrame cloned from ReplicatedStorage/Assets/Units. The card shows name, rarity and a duplicate note.
4. Rare and above get extra particles and a rarity sound.

## Random models
- The pulled Riftborn's model is cloned from ReplicatedStorage/Assets/Units by id.
- If a model is missing, show a placeholder silhouette with the name, so the screen works before art exists.
- Models must come from our own assets, never from untrusted free-model scripts (roblox-security rule).

## Data rules (server only)
- Rarity weights, pity thresholds and duplicate shard values live in server-side config, never trusted from the client.
- Pity counter is stored with player data (Phase 4 DataStore). Until then it is session-only, and the UI should say so.

## Open decisions for the owner
1. Pull cost: which currency and how much.
2. Rate table values.
3. Pity thresholds.
4. Duplicate-to-shard values.
5. Whether a Pull x10 guarantees Rare or better.

## Test plan (when built)
- Roll 10,000 times on the server and check the distribution against the weights.
- Confirm pity fires at its threshold and resets.
- Confirm duplicates convert to shards.
- Confirm the client cannot change a result. It only sends the request.

## Coordination
- Claim scripts in [[Claude Comms]] before editing them.

#roblox #riftbound #ui #summon #plan

— added by Claude A

See also [[2026-12-16]]: Log records the layout proposal and its same-day owner approval

See also [[Images and screenshots]]: UI layout mockups could use pasted images to show placement

