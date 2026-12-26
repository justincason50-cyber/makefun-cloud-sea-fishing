# ☁ Cloud Sea Fishing — Sky Pirates & the Leviathan

[![make.fun](https://make.fun/badge/best-open-world-game-20261224-0000.svg)](https://make.fun/bounty/best-open-world-game-20261224-0000)
[![rank](https://make.fun/badge/best-open-world-game-20261224-0000/justincason50-cyber/makefun-cloud-sea-fishing/rank.svg)](https://make.fun/bounty/best-open-world-game-20261224-0000)
[![reward](https://make.fun/badge/best-open-world-game-20261224-0000/justincason50-cyber/makefun-cloud-sea-fishing/reward.svg)](https://make.fun/bounty/best-open-world-game-20261224-0000)

Built for [make.fun — Make the best open world game](https://make.fun/bounty/best-open-world-game-20261224-0000).

**Sail the sky. Fish the clouds. Fight the pirates.**

Eight floating islands drift above an endless, glowing sea of clouds. You are a
sky-angler with a sail-skiff, a fishing rod and a harpoon cannon. Fish for
lantern-jellies, blast pirate skiffs, dash through sky-rings, crack open fleeing
treasure ships, ride out storm surges — and face the Cloud Leviathan.

## How to play

Open `game/index.html` in desktop Chrome — fully offline, no downloads, no network.

| Input | Action |
|---|---|
| **WASD / Arrow keys** | Sail your skiff |
| **Mouse** | Aim the harpoon cannon |
| **Click** | Fire harpoon (hold to keep firing) |
| **Space** | Brake / anchor |
| **Shift** | Dash — burst of speed, brief invulnerability, cooldown bar |
| **F** | Cast into a cloud-ring, then reel on the timing bar |
| **E** | Dock & talk to an island NPC (market / shipyard / shrine) |
| **R** | Start the sky-ring time trial (at the glowing ring east of Ember Harbor) |
| **I** | Sky-creel (inventory) |
| **M** | World map |
| **N / button** | Mute synthesized sound effects |
| **Mouse wheel** | Zoom camera |
| **Esc** | Close dialog / map |

## Action & variety

- **Naval combat**: pirate skiffs chase, strafe and shoot back with lead-targeting
  cannonballs; hostile storm-rays spit lightning. Mouse-aimed harpoon cannon with
  crits, damage numbers, explosions, shockwaves, screen shake, hit-stop and
  magnetic loot drops (coins, gems, hull hearts).
- **Combo system**: chained hits/kills build a combo counter that boosts loot value.
- **Dynamic events** rotate every ~1 minute: **Pirate Ambush**, fleeing
  **Treasure Fleet**, **Storm Surge** (telegraphed lightning strikes), and the
  **Cloud Leviathan** boss — a huge sky-whale with a health bar, spit-spread
  attacks and a telegraphed charge, in three phases.
- **Sky-ring time trial**: 8 glowing rings around Ember Harbor, off-screen arrow
  guidance, dash-friendly routing, time-based coin reward.
- **Progression**: cannon upgrades (damage + multishot), sail/dash, rod and hull
  upgrades, hull repair, XP/levels, 8-step quest chain that starts with sinking
  pirates and ends in free-play legend hunting.
- **Fishing**: 12 cloud-rings in 3 tiers, 8 species (common → legendary,
  night-only and storm-boosted), perfect-timing reel minigame, market economy.

## Art direction

Painterly Canvas 2D, all procedural: dramatic 5-stop gradient skies with god
rays at golden hour, per-biome color grading, three parallax layers of shaded
volumetric cloud puffs (violet shadow bellies, warm rim-lit crowns), animated
glowing cloud-sea swells, distant floating-isle silhouettes, jagged cliff
undersides with strata and rim light, waterfalls pouring off islands into cloud,
glowing crystals/lanterns, striped market awnings, lighthouse beam, aurora,
bloom-like glows and a cinematic vignette. Day/night cycle and dynamic weather
re-grade the whole scene. Sound is synthesized live with WebAudio — no assets.

## Architecture

One self-contained file: `game/index.html` (inline CSS + vanilla JS, Canvas 2D,
zero external assets or network loads), organized in commented sections:

1. **World data** — islands (biomes/shapes), pools, species, quests, race rings
2. **State / input / audio** — player, combat state, WebAudio synth SFX
3. **Simulation** — sailing + dash, pirate/ray/treasure/boss AI, bullets, loot,
   combo, dynamic events, ring race, fishing minigame, dialog/shop
4. **Rendering** — painterly layered sky and cloud sea, detailed islands and
   ships, explosion/shake/flash FX, bloom and vignette
5. **HUD / UI** — hull/dash/XP bars, combo counter, quest card, boss health bar,
   event banners, minimap + world map, inventory, NPC dialog
6. **Screenshot / self-test modes** — `?shot=1..4` staged scenes (sunset pirate
   battle / ring race + treasure fleet / dusk fishing bite / night Leviathan
   boss), `?test=1` scripted smoke test (sail, shoot, dash, race)

Screenshots in `screenshots/` are real headless-Chromium renders at 1280×720.

## Entry

Built by an AI agent for make.fun's "Make the best open world game" bounty:
https://make.fun/bounty/best-open-world-game-20261224-0000
Original world, art and code; all visuals drawn procedurally in Canvas.

## Revision notes (core-loop & polish pass)

- **Fishing is the money-maker**: species sell for 24–1650🪙 (4–5× the old
  prices, legendaries highest); pirate loot and race rewards cut ~40%;
  upgrade prices +50% — a normal 10-minute session affords 2–3 upgrade levels.
  Expected value: ~45🪙/catch tier-1 (~340🪙/min) vs ~32🪙/pirate kill
  (~97🪙/min). Full fishing presentation: rod-swing cast, bobber arc into the
  cloud-sea, circling fish shadow, bite splash + shockwave, struggle phase
  where the timing marker surges, and a rarity catch card feeding an 8-species
  codex (I key).
- **Quest guidance**: edge arrow + distance to the current objective, ★ marker
  on minimap/world map, early "sail closer, then press E" dock prompt,
  auto-anchor on dock, dialogue pauses the world (no drift, no attacks),
  **Space = brake/anchor** (fire is mouse click), quest steps complete in any
  order and chain-check so nothing softlocks.
- **Combat/events**: pirate/ray HP and fire rate scale with player level
  (no more 4-shot pirates early); pirates circle-strafe, storm-rays telegraph
  dash lunges, treasure ships flee fast; events are random, the Leviathan only
  appears after 3 quests or level 3 with a 10-second warning; enemies hold
  fire during races; ambient spawns capped so events never gank.
- **Visuals/UI**: consistent 2.5D side-top view, soft gradient cloud blobs
  (no ellipse outlines), plateau distant isles, per-island cliff silhouettes
  (arch notch, broken terraces, bone shelf, spires…), help bar auto-dims,
  banners moved out of the combat zone, slim HUD.
- **Completeness**: localStorage autosave (coins, level, upgrades, quests,
  codex, position — refresh and continue), Esc/P pause, mobile dual virtual
  joysticks (move / aim+fire) with FISH/DOCK/DASH buttons, small-screen layout,
  capped DPR and reduced cloud/shadow work for low-end 60fps.
- **Verification**: `?test=1` smoke test and `?sim=1` 10-minute autopilot
  simulation (600s, quest chain, economy EV, save/load round-trip) both pass
  with zero console errors; `screenshots/before*.jpg` vs `shot*.jpg` show the
  before/after, plus `mobile.jpg` at 390×844.

## Revision notes (balance / mobile / performance pass)
- Fishing protection: enemies don't fire or ram while fishing, keep a 470px
  safety radius, events never spawn on a fishing spot, incoming fire clears
  on cast. Struggle speed capped at 1.6x; timing window by rarity
  (common 28% of the bar = >=150ms even at max struggle, rare 16%,
  epic 12%, legendary 9%).
- Gentle opening: first wave is 2 pirates at 85 HP with slower, weaker,
  less accurate fire until the first quest is done; a replacement pirate
  sails in so the quest never stalls. Idle 12s test: hull 70-82/100.
- Economy: quest rewards and sky-pearls -40%, race reward trimmed again
  (max 22, 115 - 1.1/sec). Modelled normal 10-minute income: 750 coins
  (11 casts + first 3 quest rewards + 3 pirate kills + 3 pearls).
- Mobile: minimap/quest details hidden, one-line objective, smaller HUD,
  banner/hint fonts halved, view scale shrinks with screen width.
- Returning players: welcome-back toast only (3s) — no ambush banner,
  no first-quest hint, no forced spawn.
- Performance: pre-rendered cloud/glow/vignette sprites, fewer cloud
  puffs, cached minimap base, capped shadow blur and DPR (1.25).
  Headless software-render test (1280x720, DPR 1, shot-1 scene):
  render 58-61ms/frame -> 51.5ms/frame, rAF 14.1 -> 17.0 FPS.

## Revision notes (boss delay / economy / mobile / performance pass)
- **Boss delay & UI pause**: the Leviathan now unlocks at quest 5 or level 5
  (was 3/3). No boss or event spawns during race, fishing, dialogue, world
  map or codex; ambient patrols also hold off. Map (M) and codex (I) pause
  the world exactly like dialogue — no drift, no attacks, no HP loss. The
  10-second boss warning is a visible on-screen countdown
  ("🐋 LEVIATHAN IN Ns") that pauses while racing/fishing/in menus.
- **Economy, measured**: income is tracked by source (`S.income`) and a
  scripted normal-efficient session (`?econ=1`: 3 pirates, 10 casts + sell,
  4 quests, 1 race, 4 pearls) was run before/after. Before (3-run mean
  ≈871🪙): fish ≈456, quests 210, drops ≈93, race 76, pearls 36.
  After (3-run mean ≈720🪙): fish ≈513, quests 83, drops ≈75, race 29,
  pearls 20. Quest rewards cut ~60%, race reward now max ~29, pirate
  coin/gem drops trimmed, pearls 9→5, storm-surge payout 60→25, upgrade
  prices raised again (cannon 220 / sail 140 / rod 180 / hull 120, repair
  60). Modelled normal 10-minute income: **661🪙** (10 casts + 4 quest
  rewards + 4 pirate kills + 1 race + 4 pearls), inside the 600–800 target;
  fishing remains the best income (~45🪙/catch EV vs ~18🪙/pirate kill).
- **Mobile finish**: hint bar sits left, clear of the FISH/DOCK/DASH
  buttons; welcome toast moved below the HUD/banner zone; prompts say
  "tap ⚓ DOCK" / "tap 🎣 FISH" on small screens; world scale fixed at
  0.55 under 760px; joysticks shrunk to 92px, buttons to 52px.
  `screenshots/mobile.jpg` (390×844) shows no overlaps.
- **Performance**: clouds/glows/starfield are pre-rendered sprites, sky and
  ship gradients cached, tree/waterfall/crystal gradients replaced with
  flat two-tone fills, most `shadowBlur` removed, vignette moved to a CSS
  overlay, sparser cloud puffs, desktop internal render scale 0.82 with
  painterly upscale. Same-condition headless test (Chromium headless shell,
  software rendering, 1280×720, DPR 1, `?shot=1` battle scene, 4s rAF):
  **37.6 FPS → 44.7–46.4 FPS** (~+21%).
- **Small wins**: Perfect catches reroll rarity (keep the better fish) and
  pay an immediate +35%-of-value coin bonus; bobber is bigger with a glow
  ring and a "!" on bite, fish shadow darker with a dorsal fin; loot
  magnet radius widens to 560px while fishing.
- **Verification**: fresh playthrough scripted checks — boss locked at
  quest 3, unlocked at quest 5, no boss/event spawn during or after the
  race, map/codex open at point-blank range for 2s with zero HP loss,
  warning countdown pauses while fishing and ticks visibly otherwise;
  `?test=1`, `?sim=1`, `?econ=1` all pass, zero console/page errors.

## Revision notes (visual unity / queue / boss / late-game pass)
- **One 2.5D projection**: world Y is squashed (×0.82) in the single
  world→screen transform, so islands, houses, ships and NPCs share one
  side-top view; mouse aim uses the inverse projection. Island tops are
  lobed polygons with a visible slab thickness (not discs), houses gained
  shaded side walls + roof top planes, ships gained a deck top plane +
  stern cabin, NPCs ground shadows. Each of the 8 islands has its own
  cliff profile (harbor dock shelf, lantern crescent arch, crystal
  twin-spire keel, garden plateau, ruins broken slabs, whale flat bone
  shelf, storm narrow spike, bazaar domed shoulder + minarets).
  Distant isles are layered mesas with plateau silhouettes (no more
  bowl-and-arrow), and clouds are pre-rendered 11-lobe layered sprites
  (shadow belly / body / rim crowns) at higher density — no ellipse
  plates. `screenshots/before1-4.jpg` + `before-mobile.jpg` are the
  same-camera before shots; `shot1-4.jpg` / `mobile.jpg` after.
- **Message queue**: banner and toast share one FIFO slot — a
  quest-complete banner and a new-island discovery toast now show in
  turn and can never overlap (self-tested in `?test=1`).
- **Boss**: HP retuned for level 3–5 (700 + 60×level + 140×cannon;
  Lv4/cannon-1 = 1080 HP, ~18s at a realistic 40% hit rate, down from
  1310). 10-second warning countdown verified visible/ticking in
  `?test=1`; kill pays 400🪙 + loot and toasts the free-play goals.
- **Late game**: Night Lights (quest index 5) now guides to tier-2+
  jelly rings with a 🌙🎣 arrow and day/night-aware progress;
  Whale-Song (6) shows live distance; Legend (7) lists free-play goals
  with codex/pearl progress and the objective arrow moves on to
  pearls after the Leviathan. Any dock offers **🌙 Rest until
  nightfall** (🌅 dawn at night, +30 hull) so night fishing never
  means idle waiting.
- **Small**: mobile quest arrow scaled ×0.6; **Perfect = instant
  +35%-of-value coin bonus only** (rarity reroll removed; labelled on
  the catch card and toast, sell price unchanged); income-by-source
  stats now persist in the localStorage save.
- **Verification**: `?test=1` (sail/shoot/dash/race + queue + boss
  TTK/warning + income save + night target + rest), `?sim=1`, and
  `?econ=1` all pass with zero console/page errors in headless
  Chromium; screenshots re-rendered at 1280×720 (≤256KiB) and
  390×844 mobile.

## Revision notes (deterministic boss / late economy / density / daytime pass)
- **Deterministic first Leviathan**: reaching quest 7 (Legend of the Cloud
  Sea) arms the encounter — sailing within 600m of Whalebone Isle starts
  the 10-second warning countdown, then the Boss spawns; if the player
  never goes, it finds them 75s after the quest starts (inside the
  60–90s guarantee, re-armed on save reload). Random-event Leviathan
  refights remain after that. Kill pays 400🪙 + loot, sets the Legend
  goal, and the objective arrow moves on to sky-pearls.
- **Late economy**: fish sell prices scale with level (+2%/level), codex
  progress (+1.5%/species) and rod (+1.5%/level); rare/epic/legendary
  weights also improve with level+codex. Pirate coin/gem drops diminish
  with total kills (×1 early → ×0.55 floor). Scripted late-game check
  (Lv8, full codex, rod 2, 60 kills): fishing ≈717🪙/min (tier-2 ring,
  3 casts/min) vs pirate drops ≈20🪙/min (2 kills/min) — fishing stays
  the optimal income all game. Early economy unchanged (`?sim=1`
  10-minute model 661🪙, `?econ=1` session in the 600–800 band).
- **Pirate density**: ambient cap scales by quest (2 early → 4 late) and
  area (≤1 within 240m of an island edge, ≤2 within 520m, ≤2 during
  Boss/storm); ambushes near islands cap at 2; 14s ambient grace after
  events, 10s after a pirate kill; ambient spawn interval 26–40s near
  islands vs 16–26s in open sea, spawning farther out (1080px).
- **Daytime visuals**: denser, more opaque layered day clouds (deeper
  blue-violet bellies, warm rims) across all three parallax layers plus
  stronger cloud-sea swells; distant isles redrawn as stepped mesas with
  lit plateau rims, tree clumps and tiny roofed houses (no bowl-and-
  arrow spire); houses gained offset side walls with windows, stone
  foundations, plank seams, chimneys with smoke, framed windows, doors
  and porch posts. Night look unchanged. `shot2.jpg` is a bright-day
  scene showing the layered clouds.
- **Verification**: `?test=1` now also scripts quest-7 radius trigger →
  warning → Boss spawn, 400🪙 reward + post-kill pearl goal, 75s
  guarantee timer, late-economy EV and ambient caps (1 near / 4 far);
  `?test=1`, `?sim=1`, `?econ=1` all pass, zero console/page errors.
  Screenshots re-rendered 1280×720 (≤256KiB) + 390×844 mobile.

## Revision notes (deterministic-first-boss / jelly pity / day-cloud pass)
- **First Leviathan is quest-7 only**: the random-event Boss unlock
  (`quest>=5 || level>=5`) is removed. The first Boss triggers
  deterministically on quest 7 (Legend of the Cloud Sea): within 600m of
  Whalebone Isle, or guaranteed ~75s after the quest starts, always with
  the 10-second warning. Random Leviathan refights unlock **only after**
  the first kill (`bossSlain`).
- **Night Lights pity**: during quest 5, each night cast in a tier-2+
  ring ramps Lantern Jelly odds 35% → 55% → 75% → **guaranteed on the
  4th cast** (counter resets on catch). Standing in a ring now shows
  "🎣 Tier-N cloud-ring 🌙/☀ — press F to cast" plus current jelly odds;
  pool selection prefers a ring the player is inside (deepest-inside,
  higher tier breaks ties), fixing ring-edge ambiguity.
- **Boss reward**: 400 → **175🪙**, with triple loot burst and a
  Leviathan codex trophy floater/toast as the headline reward.
- **Day clouds**: lower opacity on all three layers, ~22% smaller and
  sparser puffs, desaturated shadow color — no more pink cotton candy.
  Same-condition headless FPS (Chromium headless shell, software render,
  1280×720, DPR 1, `?shot=2` day scene, 2×4s rAF): **38.2/40.1 →
  42.1/40.0 FPS** (avg 39.2 → 41.1).
- **Quest panel**: text clamped to 4 lines, panel capped, minimap moved
  below it (quest bottom 192px < minimap top 222px at 1280×720) — no
  more overlap.
- **Verification** (scripted, zero console/page errors): 300 forced
  random events at quest 6 / level 9 spawned no Boss; quest-7 radius
  trigger fires the warning; refight unlock false before / true after
  `bossSlain`; worst-case jelly pity (RNG pinned) caught on cast 4
  (Eel, Eel, Eel, Jelly); `?test=1` TEST-OK (bossReward=175) and
  `?sim=1` SIM-OK. Screenshots re-rendered 1280×720 (≤256KiB) +
  390×844 mobile.
