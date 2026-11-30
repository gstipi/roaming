# ROAMING — Game Design Document

*Version 0.1 · draft for review*

> A calm, glowing, top-down space roam for phones. You steer with one finger. Your ship
> mines and shoots on its own. Every kilometre further from home makes space more beautiful,
> more valuable, and more dangerous. When you die, the next pilot finds your wreck.

---

## 1. Pillars

1. **Chill by default, tense by choice.** The inner region is calm. Danger is something you
   fly toward.
2. **Steer, don't micromanage.** You steer and fire a few abilities. Shooting, mining and
   collecting are automatic.
3. **A life as a privateer.** Trade, take contracts, build faction standing and outfit your
   ship (in the spirit of *Wing Commander: Privateer*). These are optional structure on top
   of exploration, not the core.
4. **Every death leaves a mark.** Perma-death ends the run. Echoes, unlocks and your wreck
   carry into the next pilot's life.
5. **Wonder in the background.** Rare spectacles like auroras, space whales and supernovae
   reward slowing down and looking.

## 2. Platform and technology

| Topic | Decision |
|---|---|
| Target | Mobile browsers (Android Chrome and iOS Safari). Portrait and landscape both work and the layout adapts. Desktop is not a target, but pointer events make mouse play work for free during development. |
| Code | One self-contained `index.html` with inline JS and CSS. **No libraries.** |
| Rendering | Canvas 2D. Glow comes from pre-rendered sprites on offscreen canvases and additive blending, not per-frame `shadowBlur`, which is too slow on mobile. |
| Audio | Web Audio API. Music and sound effects are synthesized at runtime with no audio files. |
| PWA | Adds `manifest.webmanifest`, `sw.js` and `icon.svg` (plus generated PNG icons) next to `index.html`. The game installs to the home screen, runs fullscreen and works offline. |
| Hosting | GitHub Pages from the repo root. |
| Saves | `localStorage` with versioned JSON (see section 14). |
| Perf budget | 60 fps on a mid-range phone. Device pixel ratio capped at 2. Object pools, a spatial hash, and entity caps per chunk. |

## 3. Controls (touch-first)

- **Steering (follow the finger):** touch and hold anywhere in the play area. The ship turns
  toward the finger and thrusts. Thrust scales with the finger's distance from the ship,
  so a finger close by means a gentle drift and a finger at the screen edge means full
  thrust. When you lift your finger, the ship coasts with gentle damping and slowly stops.
- **Abilities:** 2–3 large round buttons in the thumb zone. They sit bottom-right in
  portrait and split left and right in landscape.
  - **Boost:** a short burst of speed with a cooldown.
  - **Scan pulse:** reveals resources, wrecks, points of interest and hidden enemies within
    a large radius, and adds them to the map.
  - **Special slot:** an ability that upgrades or meta unlocks change, e.g. EMP, decoy,
    gravity well, or a phase dash.
- **UI buttons:** pause/menu (top-left) and the map (tapping the minimap opens the full map).
- Multi-touch is safe, so you can steer with one thumb and tap an ability with the other.
- Tap targets are at least 48 px. Safe-area insets are respected for notches.
- The game uses haptics (`navigator.vibrate`) on hits and level-ups where the browser supports it.

## 4. World

### 4.1 Structure
- **Seamless procedural space**, generated in chunks (around 2000×2000 units) from
  `hash(runSeed, cx, cy)`. Chunks stream in around the player and unload behind them.
  Changed state (a mined-out rock, a looted wreck) is stored as a sparse diff, so revisits
  stay consistent.
- **New seed every run.**
- **Home:** each run starts at **Haven Station** at the origin. It is a safe, neutral hub.

### 4.2 Danger rings
Danger depends on distance from Haven and is smoothed, with some noise so edges aren't
perfect circles. All radii are tentative and will be tuned in playtesting.

| Ring | Approx. radius | Feel | Threats | Resources |
|---|---|---|---|---|
| **Inner Reach** | 0–8k | Zen. Rare hostiles. | Lone pirate scouts, curious fauna | Ferrite, some Lumen |
| **Frontier** | 8k–25k | Calm with tense spikes | Pirate packs, Hive scouts | Lumen, some Voidglass |
| **Deep Drift** | 25k–55k | Alert | Hive nests, gunships, territorial fauna | Voidglass, Aether traces |
| **The Verge** | 55k–90k | Dangerous and beautiful | Elite packs, roaming giants | Aether, artifacts |
| **The Anomaly** | ~100k | The goal | Guardian | — |

Beyond danger, ring depth also scales enemy level, loot quality, the chance of a
spectacle event and how saturated the background colors are.

### 4.3 World features
All of the following are in scope:

- **Asteroid fields:** the main mining sites. Rocks come in different sizes and split when
  mined. Rare **golden asteroids** give a jackpot.
- **Nebulae:** large tinted gas regions with a soft visual haze. Some types slow you
  down, some hide you from enemies, and some do both. Each type has its own music tint.
- **Planets (orbit only):** large bodies with gravity wells you can use to slingshot.
  Stations often orbit them. You cannot land.
- **Derelict wrecks:** salvage sites with loot, lore fragments and occasionally a dormant
  trap. **Legacy wrecks** are a special case (see section 10).
- **Stations:** owned by factions. You dock to trade, bank, take contracts, outfit and
  repair (see section 7).
- **Anomalies and wormholes:** zones with random effects (time slow, gravity flip,
  resource rain) and paired wormholes that act as long-range shortcuts.
- **Black holes:** strong gravity with a visible lensing effect. Rare loot spawns on the
  accretion edge, and crossing the event horizon is instant death.
- **Friendly NPC ships:** traders, miners, militia patrols and refugees fly between
  stations. They can be escorted or robbed (with reputation consequences), and pirates
  attack them, which makes space feel alive.
- **Hazard zones:** radiation belts and cold void pockets. These are the only places a
  survival meter appears (see section 6.4).

### 4.4 Navigation
- **Minimap radar** (top-right) shows nearby rocks, enemies, stations and points of
  interest. A direction arrow points to Haven, or to a contract target if one is active.
- **Full explored map:** reveals chunks as you fly through them and the scan pulse
  extends what it reveals. It shows discovered stations, wrecks and wormholes. You can set
  a waypoint on it.

## 5. Factions and reputation

| Faction | Role | Default stance |
|---|---|---|
| **Concord Militia** | Law and patrols in the inner and frontier rings | Friendly |
| **Ore Collective** | Miners' guild, mining stations | Friendly |
| **Free Traders' Union** | Merchants and trade hubs | Neutral |
| **Red Wake** | Pirates. They operate pirate havens and accept contraband. | Hostile |
| **The Choir** | An alien Hive of drones that get stronger the deeper you go | Hostile. Cannot be pacified until late meta unlocks. |
| *Fauna* | Space creatures. They are not a faction and each has its own behaviour. | Neutral or territorial |

- Each faction has a reputation from −100 to +100. Killing a faction's ships, completing
  its contracts or attacking its enemies changes it.
- Reputation affects docking rights, prices (up to ±20%), which contracts are offered,
  and whether patrols are friendly or hunt you.
- Turning pirate is possible: if Red Wake reputation goes above zero, their havens open
  to you and the Militia turns hostile. This is the kind of choice Privateer offered.

## 6. Ship, combat and survival

### 6.1 Health
- **Shield:** absorbs damage and regenerates after about 4 s without taking hits.
- **Hull:** damage persists. It is repaired at stations, with repair drops, or with
  upgrades.
- When hull reaches zero the ship is destroyed and the run ends with perma-death.

### 6.2 Auto-combat
- Weapons fire automatically at targets within range.
- **Targeting:** turrets prefer the nearest threat, with a weighting toward the ship's
  heading. Steering therefore gently aims. Neutral and friendly ships are never targeted
  automatically.
- **Weapon families** (bought as station modules, unlocked by XP cards, or both):
  - **Pulse cannon:** the reliable starter weapon.
  - **Flak scatter:** short range and wide spread.
  - **Seeker missiles:** slow homing missiles with high damage.
  - **Arc emitter:** lightning that chains between targets.
  - **Orbital drones:** drones that circle the ship and shred anything nearby.
  - **Lance beam:** a continuous beam that pierces.
- Enemies drop XP motes, credits and sometimes repair or module drops.

### 6.3 Enemies
- **Red Wake (pirates):** Raider (fast, harasses), Gunship (tanky broadside), Bomber
  (slow, mines the area), Wolfpack leader (buffs nearby ships).
- **Concord Militia (if hostile):** Interceptor and Frigate.
- **The Choir (Hive):** Swarmlings (weak, come in numbers), Weaver (lays webs that slow),
  Sentinel (shielded turret), Nest (a stationary spawner that drops rich loot when
  destroyed).
- **Fauna:** Drift jellies (passive, glowing, sting when touched), Void mantas
  (territorial, beautiful and dangerous), Krill clouds (harmless eye candy that scatters).
- **Roaming giants (bosses).** They are rare, optional, appear in deep rings and are
  telegraphed by music and warnings:
  - **The Leviathan:** a space whale-serpent.
  - **Choir Matriarch:** a Hive queen.
  - **Red Wake Dreadnought:** a pirate capital ship.
  - **The Warden:** the guardian at the Anomaly.

  Each giant drops Echoes, a guaranteed artifact chance and big loot.

### 6.4 Hazard meter
- The meter appears only inside radiation or cold-void zones. It drains while you are
  inside and refills outside.
- When it is empty, the ship takes hull damage over time.
- Shielding modules and upgrade cards extend it.

## 7. Stations and docking

When you fly into a station's docking ring, the game **pauses** and opens a full-screen
**tabbed menu** with large touch targets:

| Tab | Function |
|---|---|
| **Bank** | Sell mined ore for credits. Banked value counts toward your end-of-run Echoes (see section 10). |
| **Trade** | Buy and sell commodities at this station's prices. |
| **Contracts** | A job board with 3–5 offers. |
| **Outfit** | Buy, sell and swap modules and see your ship's slot layout. |
| **Repair** | Repair hull and restock consumables. |
| **Log** | Lore fragments, faction standings and run stats. |

- **Station types** (by faction): Haven (hub), Mining Outpost (Ore Collective), Trade Hub
  (Free Traders), Militia Fort (Concord), Pirate Haven (Red Wake, hidden and needs
  reputation), and Derelict Relay (abandoned, no services but has lore).
- Every station has its own price table that depends on its type, ring and a small random
  factor.

## 8. Resources, cargo and economy

### 8.1 Ores (mined)

| Ore | Tier | Where | Colour |
|---|---|---|---|
| Ferrite | 1 | Everywhere | Steel blue |
| Lumen crystal | 2 | Frontier and beyond | Cyan |
| Voidglass | 3 | Deep Drift and beyond | Violet |
| Aether | 4 | The Verge, black hole edges | Gold-white |

### 8.2 Other items
- **Artifacts:** rare, unique objects with a lore entry. Seven **Resonant Shards** are the
  goal items (see section 11). Minor artifacts give passive run bonuses or can be sold
  for a lot of credits.
- **Commodities (trade goods):** Rations, Medical supplies, Machine parts, Luxury goods,
  Alien biomatter, and Contraband (only pirate havens buy it, and Militia scans may
  confiscate it).
- **Cargo hold:** a limited number of units that hull and modules can expand. Ore and
  commodities share the hold. **Unbanked cargo is lost on death**, and most of it ends up
  in the legacy wreck for the next pilot.
- **Credits:** the run currency. They are spent at stations and lost on death.

### 8.3 Contracts
- **Bounty:** kill a named target or N ships of a faction.
- **Delivery:** carry cargo to station X, with an optional time bonus.
- **Escort:** protect an NPC trader along its route.
- **Survey:** scan points of interest or chart a region.
- **Mining quota:** deliver N units of a given ore.
- **Salvage:** recover an item from a wreck.
- Rewards are credits and reputation, and sometimes a module or Echoes. Difficulty and
  reward scale with the ring.

## 9. In-run progression

The run has two layers.

### 9.1 XP level-ups ("pick 1 of 3")
- Mining, kills, scanning and discoveries give XP. Each level up pauses the game with a
  soft shockwave and offers **3 cards**.
- **Card categories:** weapons (new or upgraded), mining (beam count, range, yield,
  magnet), ship (speed, shield, hull, cargo), utility (scan, hazard resistance, ability
  cooldowns) and rare cards like "Lucky Prospector" or "Second Wind".
- Rarity tiers are common, rare and exotic. Deeper rings raise the odds of better cards.
- **Rerolls** are a limited resource that grows through meta unlocks.

### 9.2 Station outfitting (modules)
- The ship has slots: weapon ×2–4, mining ×1–2, utility ×2–3 and a special ability ×1.
  The number depends on the hull.
- Modules are bought with credits and have tiers I–IV.
- Cards and modules stack. A module gives the base weapon and cards improve it.

### 9.3 Evolutions (a few, discoverable)
Certain combinations transform into special forms. They are not required and are shown in
the Codex once discovered.

| Combination | Evolution |
|---|---|
| Mining laser + Arc emitter | **Arc Drill**: mining beams chain to nearby rocks and enemies |
| Orbital drones + Ore magnet | **Shepherd Swarm**: drones also collect and mine |
| Seeker missiles + Scan pulse | **Hunter Protocol**: each scan marks targets for missile salvos |
| Shield booster + Hull plating | **Bastion Core**: shield regenerates while taking damage |
| Lance beam + Aether reactor (artifact) | **Starlance**: a screen-spanning beam on a long cooldown |
| Flak + Boost | **Comet Wake**: boosting leaves an explosive trail |

### 9.4 Visual evolution
Modules and cards are drawn onto the ship procedurally: turrets, wing pods, drone halos and
engine glow colour. A ship late in a run should look clearly different from a fresh one.

## 10. Perma-death, meta progression and legacy

### 10.1 On death
1. The run save is **deleted immediately** so it can't be reloaded.
2. A death screen shows run stats, a cause-of-death line and the **Echoes earned**.
3. **Echoes** = f(lifetime banked value, deepest ring reached, artifacts found, giants
   killed, contracts done, lore found).
4. A **legacy wreck record** is written (see 10.3).

### 10.2 Meta (between runs): the Echo Tree
Echoes are spent in a tech tree. Its branches mix modest stat boosts with unlocks.

- **Hull:** +hull and +shield (small, capped), and unlocks for new **hulls**.
- **Mining:** +yield, +beam range, and an extra starting mining slot.
- **Arms:** adds weapon cards to the pool and unlocks starting weapon choices.
- **Navigation:** a bigger scan radius, a starting map reveal, a wormhole detector.
- **Commerce:** better prices, starting credits, an extra contract slot.
- **Mysteries:** unlocks lore, evolutions shown in the Codex, the ability to talk to the
  Choir, and so on.

**Hulls** (unlocked by meta progression, each with its own slot layout and look):

| Hull | Role |
|---|---|
| **Wren** | The balanced starter |
| **Mule** | A hauler with a huge hold and few weapons |
| **Lancer** | A fighter with many weapon slots and a small hold |
| **Seeker** | An explorer with a big scan radius, hazard resistance and fast boost |
| **Revenant** | Unlocked by recovering 3 legacy wrecks. It is built from salvage and has odd slots. |

### 10.3 Legacy
- Every pilot gets a generated name, for example "Pilot Ines Kaur, 4th of the Lineage".
  The **Lineage** screen lists past pilots with their fates and best depths.
- **Legacy wreck:** in the next run, the previous pilot's wreck spawns at a distance
  related to where they died (clamped to that ring, in the new seed's space). It contains:
  - about 50% of the cargo they died with,
  - **one random module** from their loadout (it keeps its tier),
  - a short procedurally written final log entry.
- Wrecks expire after one run if not recovered, so only the most recent pilot's wreck
  exists.

## 11. Goals and lore

- **The Anomaly:** a vast structure at the edge (about 100k from Haven) that is visible as
  a distant glow on the map once discovered.
- **Resonant Shards ×7:** scattered artifacts. Each one is held by a giant, sits in a deep
  wreck, is a contract reward chain, or sits at a black hole edge. They are needed to open
  the Anomaly.
- **Ending:** open the Anomaly, defeat or bypass the Warden, then an ending sequence plays
  as an eye-candy showpiece. The reward is a large Echo payout and a permanent
  "Ascended" mark on that pilot in the Lineage. Afterwards you can keep roaming or
  retire the pilot.
- **Lore:** short environmental fragments of 1–3 lines found in wrecks, relays, artifacts
  and station logs. Together they hint at what the Anomaly is, what the Choir wants, and
  why pilots keep coming back. They never interrupt play and are collected in the Log.

## 12. Atmosphere

### 12.1 Visual style: neon vector with glow
- Deep near-black space with subtle colour grading per ring and nebula.
- Ships, rocks and effects are glowing line art. Pre-rendered glow sprites and additive
  blending give a bloom look.
- Background: a 3-layer parallax starfield, distant galaxies, and nebula fields rendered at
  low resolution and cached per chunk.
- The camera has soft look-ahead in the direction of travel and zooms out slightly at high
  speed and during boss fights.
- Effects: subtle camera shake (can be turned down), hit sparks, ore particles streaming
  into the hull.

### 12.2 Eye-candy events
These happen rarely, with an overall budget of about one spectacle every 3–6 minutes. They
are suppressed during fights.

- **Cosmic weather:** auroras, nebula storms, meteor showers.
- **Distant spectacles:** supernovae on the horizon, comet swarms, ringed gas giants
  sliding by in the far parallax.
- **Fauna migrations:** space whales and jellyfish swarms drifting peacefully past.
- **Juicy moments:** a level-up shockwave, golden asteroids, the wormhole tunnel
  transition, giant death fireworks, and the Anomaly opening.

### 12.3 Audio (all generated)
- **Ambient music:** slow pads and drones built from oscillators, filtered noise and
  generated reverb. The key and mode change per ring and nebula.
- **Danger layer:** a low pulse fades in when hostiles are near, and each giant has its own
  motif.
- **Sound effects:** soft and rounded rather than harsh. They include mining hum, pickup
  chimes in a pentatonic scale tied to the music key, muffled weapon pops, and shield
  shimmer.
- There are separate volume sliders for music and sound effects. Audio starts on the first
  tap, as mobile browsers require.

### 12.4 Pacing
The overall pacing is calm with tense spikes. Players travel and mine calmly in long
stretches, then hit short spikes: an ambush, a hazard crossing, a giant sighting. After a
spike, the game gives a recovery window with a quieter music stretch and fewer spawns.

## 13. UI and screens
- **Title:** an animated drifting space background with *Continue*, *New Pilot*, *Echo
  Tree*, *Lineage*, *Codex* and *Settings*.
- **HUD:** shield and hull arcs around a small status cluster, an XP bar along the top
  edge, cargo fill, credits, the minimap, ability buttons, and the hazard meter when
  relevant. The layout is minimal and translucent and adapts to orientation.
- **Overlays:** level-up cards, the dock menu, the full map, pause/settings and the death
  screen.
- **Settings:** volumes, screen shake, haptics, a reduced-effects (performance) mode and
  left-handed button layout.

## 14. Saving
- `roaming.meta.v1` stores Echoes, the tree, unlocks, the Lineage, the Codex, settings and
  the legacy wreck record.
- `roaming.run.v1` holds a **single slot** for the current run: seed, ship, cargo, cards,
  reputation, chunk diffs, contracts and the map.
- The game **auto-saves** every ~10 s, on dock and undock, and on `visibilitychange` /
  `pagehide`, so closing the tab mid-flight resumes on return.
- The run save is deleted **before** the death screen renders, so there is no
  save-scumming.
- Saves are versioned and include migration hooks.

## 15. Code architecture (inside `index.html`)
The single file is organised into clearly commented sections:

```
CONFIG        tunables (one object, easy balancing)
UTIL          math, seeded RNG (mulberry32), hash, noise, pools
INPUT         pointer/touch handling, ability buttons
AUDIO         synth engine, music director, sfx
RENDER        camera, glow sprite cache, starfield, nebula cache, draw routines
WORLD         chunk streaming, generators per feature, danger function
ENTITIES      ship, rocks, enemies, projectiles, pickups, NPCs (plain objects + systems)
SYSTEMS       physics, gravity, targeting, combat, mining, AI, spawning, events
PROGRESSION   XP/cards, modules, evolutions, factions, contracts, economy
META          echo tree, lineage, legacy wreck, codex
UI            HUD, overlays, dock menu, map (DOM overlays for menus, canvas for HUD)
SAVE          serialize/deserialize/migrate
MAIN          state machine (title / flying / docked / levelup / map / dead), fixed-step loop
```

- The simulation runs on a fixed timestep (60 Hz) and rendering is interpolated. All
  sizes are in world units, independent of device pixel ratio.
- Menus are DOM overlays, which give crisp text and easy touch handling. The game and HUD
  are drawn on canvas.

## 16. Milestones

| # | Milestone | Content |
|---|---|---|
| **M1** | **Vertical slice** | Finger-follow flight with damping, parallax starfield, glow rendering, chunked procedural asteroid fields, auto-mining with Ferrite and Lumen, auto pulse cannon, 3 enemies (Raider, Swarmling, Drift jelly), shield and hull, XP with ~12 cards, Haven station with Bank, Repair and a basic Outfit tab, minimap, death screen with Echoes, a small Echo Tree, run autosave, ambient music and core sound effects, PWA shell. |
| M2 | Privateer layer | Factions and reputation, multiple station types, trade commodities, contract board, full module outfitting, NPC traders and patrols. |
| M3 | Depth | All danger rings, Voidglass and Aether, nebulae, planets and gravity, black holes, hazard zones, Hive nests, more enemies, full map with waypoints. |
| M4 | Legacy and meta | Lineage, legacy wrecks, full Echo Tree, hull unlocks, evolutions, Codex. |
| M5 | Wonder | Eye-candy event system, fauna migrations, wormholes and anomalies, lore fragments, music director per region. |
| M6 | Endgame | Roaming giants, Resonant Shards, the Anomaly, the Warden and the ending sequence. |
| M7 | Polish | Balance pass over 60+ minute runs, performance on low-end phones, accessibility, settings. |

## 17. Decisions made on your behalf (please confirm or change)
1. **Banking feeds Echoes.** Since perma-death ends the run anyway, banking turns cargo
   into credits you can spend and also into the Echo score. This keeps the "head home or
   push deeper" choice meaningful.
2. **The legacy wreck holds your cargo at death.** About 50% of what you died with, plus
   one module, goes to the next pilot.
3. **Pirate career is possible.** Positive Red Wake reputation turns the Militia hostile.
4. **The Choir can't be pacified** until a late meta unlock.
5. **World scale:** the Anomaly is at about 100k units and the ship cruises at about 300
   units/s. A straight flight takes roughly 6 minutes, so most of a 60+ minute run is
   detours, stations and fights. This is tentative.
6. **Desktop:** it isn't a target, but mouse input works through pointer events so it can
   be tested on a laptop.

---

## 18. Combat update (v1.1)

The base game leaned too heavily on mining, so this update shifts the balance toward combat. Mining is unchanged; combat is now more frequent, more varied and more rewarding.

### 18.1 Encounters
- **Frequency:** encounters happen about twice as often. Spawn intervals are 42 / 26 / 16 / 11 s for the Inner Reach, Frontier, Deep Drift and Verge. The quiet recovery window after a fight is 15–25 s.
- **Spawn cap:** the cap counts every hostile within 2.5k, so enemy groups don't pile up while you sit still.
- **Squads:** groups are mixed and use flanking offsets. Enemies dodge your fire, and some retreat to regroup when their hull drops below 30%.
- **New enemies:**
  - **Burner:** a kamikaze ship.
  - **Shade:** cloaked and untargetable until it strikes.
  - **Marksman:** a sniper with a telegraphed shot.
  - **Carrier:** launches fighters.
  - **Splitter:** breaks into three Swarmlings when destroyed.
  - **Aegis:** regenerating shield, and gives nearby Choir 30% damage reduction.
- **Elite Captains:** named elites with one trait: swift, shielded or volatile. They always drop a power-up.
- **Raids:**
  - **Pirate ambushes:** a ring of enemies spawns around you.
  - **Choir incursions:** three waves.
  - Both start with a siren and a red or violet edge pulse, never before minute 6 of a life, and pay out a reward.
- **Player scaling:** your ship gains +3% damage and +3 hull per level, recovers shields faster, and finds more repair drops.

### 18.2 Weapons
- There are 17 weapons in total. The 11 new ones are Railgun, Mine Layer, Cluster Bombs, Laser Fan, Ricochet Laser, Plasma Jet, Singularity Orb, Boomerang Blades, Shockwave, Micro-Swarm and Ion Cannon. Six of the new weapons are unlocked in the Echo Tree.
- **Damage types:** kinetic, energy, explosive and exotic. Each faction resists or is weak to some of them:
  - Red Wake is armored against kinetic and weak to explosive.
  - The Choir is weak to energy.
  - Fauna is weak to kinetic.
  - Energy damage does 1.5× to shields.
  - "WEAK" and "RESIST" hints appear on hits, and the Codex lists all resistances.
- **Status effects:** burn (Plasma Jet), stun (Ion Cannon, Shockwave evolution), shield-break (Ion Cannon), armor-shred (Railgun).
- **Aim modes:** Railgun, Lance, Plasma Jet and Laser Fan only fire in a forward cone. The Mine Layer drops behind you. Everything else fires 360°.
- **Mod cards:** Splitting Rounds, Ricochet Rounds, Bigger Blasts and Chain Reaction.
- **Extra Hardpoint:** a card or a station refit adds a weapon slot, up to +2 per life.
- **Evolutions:** each new weapon has one, for 17 in total.
- **Pickup range:** the base range is higher. Tractor Field stacks up to 8 times and shows up more often. Once upgraded, a magnet ring is drawn around the ship.

### 18.3 Power-ups
- There are 18 power-ups. Each lasts 10–20 s, different ones stack, and picking one up again extends it.
  - **Offense:** Overdrive, Piercing, Spread, Double Damage, Homing.
  - **Defense:** Aegis Bubble, Shield Overcharge, Reflector, Repair Burst.
  - **Utility:** Mega-Magnet, Time Slow, Speed Surge, Insight (XP ×2), Rich Veins (ore ×2).
  - **Screen-clearers:** Nova Bomb, Orbital Strike, Wingman, Drone Swarm.
- **Sources:**
  - Enemy drops: about 3.5% normally, 25% from elites, always from Captains and giants.
  - Supply crates: about one chunk in four.
  - Drifting power-up beacons: sometimes guarded.
  - Raid rewards.
- **HUD:** an icon row with draining timers sits under the status text.

### 18.4 Visuals
- **Backdrop:** dust lanes, distant planets, twinkling stars, parallax debris, foreground motes and speed streaks.
- **Combat:** muzzle flashes, impact sparks, shield ripples, tumbling debris, explosion flashes, hit-stop on big kills, and damage numbers for crits and big hits only.
- **Ships and world:** shaded hulls with engine trails; asteroid craters, ore veins and glints; station shuttles and chase lights; wreck debris fields; planet clouds and atmosphere.
- **Auto quality:** three levels driven by measured frame rate. They scale pixel density, particle count and detail layers. "Reduced effects" in Settings forces the lowest level.

### 18.5 Audio
- An adaptive combat layer plays a drum machine and bass ostinato on the Web Audio clock. It has three intensities:
  - **Skirmish:** 108 BPM.
  - **Battle:** 122 BPM, with snare and 16th-note hats.
  - **Boss:** 132 BPM, adding an arpeggio.
- The layer holds for 5 s after a fight, then fades back into the ambient score.
