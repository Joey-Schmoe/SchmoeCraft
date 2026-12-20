# Decisions, Issues and Open Tasks

The current mod list is `mods/*.pw.toml`. Each change's reason is in its commit message. This file records **decisions and their reasons, config choices with non-obvious reasons, known issues, and open tasks**. Update it only when one of those changes.

## Direction

- **Vanilla+ around Create.** Core, proven Create addons rather than niche Aeronautics addons. Airships are for transport, exploration and showcase builds, not combat. Trains are a priority.
- **Mods do one specific thing.** Avoid mods that add many items, enchantments, mobs or gear. Avoid duplicated systems (hence one recipe viewer, one electricity mod).
- **Progression:** Create, then Oritech (power), then AE2 (storage).

## Decisions

### Content

- **Create Aeronautics (with Sable)** is the must-have mod the pack exists for.
- **Create Crafts & Additions** is the electricity bridge out of Create. Other mods' machines are fine if they accept FE.
- **Oritech replaced Mekanism (Nov 16).** Wanted a two-phase progression: Create, then one tech mod. Oritech has a gentler on-ramp from Create (new ores and alloys, an Assembler gating advanced parts) and uses standard RF, which fits Crafts & Additions. Trade-off: Oritech's 1.21.1 version only gets bugfixes now, and it has less depth than Mekanism. Oritech has no storage system, so AE2 stays for late-game storage.
- **LaserIO removed (Dec 13).** AE2 covers late-game logistics.
- **Skipped Create: Steam 'n' Rails.** Its NeoForge 1.21.1 port was alpha with severe bugs. Base Create trains only.
- **Farmer's Delight is the only non-Create content mod.** Rejected Alex's Mobs and Alex's Caves (change the game too much, add too many items), Dungeons and Taverns (bloat), Incendium (huge structures, custom bosses, added gear).
- **Create: Resource Tweaks is the user's own mod** (repo `Joey-Schmoe/create-resource-tweaks`). It adds ore-processing chains for iron, copper, zinc, gold and tuff.

### World generation

- **Tectonic + Terralith**, both as mods (not datapacks, and not "Terratonic", which is only for datapack users). They are designed to work together. Only one Overworld biome mod. Terralith plus TerraBlender-based biome mods (Biomes O' Plenty, Regions Unexplored) shrinks biomes.
- **YUNG's structure suite + Towns and Towers.** Skipped YUNG's Better Caves and Cave Biomes (overlap with Terralith and Tectonic caves).
- **Nether (changed Nov 16):** BetterNether: New Dawn was dropped as too cluttered (too many blocks, overpowered structure loot). Now Amplified Nether (terrain only) plus Moog's Nether Structures plus YUNG's Better Nether Fortresses. Rejected Repurposed Structures. Biomes O' Plenty not wanted for the Nether.
- **End:** Nullscape, Moog's End Structures, YUNG's Better End Island.
- **Moog's structures are trimmed with a datapack** (`config/paxi/datapacks/schmoecraft_moogs_tweaks`): it empties 14 Moog's End structure sets (the mega ships, Enderbloom Grove, Enderkeep Courtyard, Enderpin Spikes, Endscraps, Monolith, Mythic Garden, Placid Prairie) and 3 Nether sets (Mega Fortress, Sandy Skull, Train), and trims the Nether's Mega Arenas set down to the Dragon Arena only. Reasons: some Nether chests held netherite and ancient debris, and some vanilla mobs were buffed (custom-named wither skeletons with high HP and permanent Strength). Removing structures was chosen over editing loot tables, so mod updates don't leave stale copies. Paxi loads the datapack.
- **The current world was generated after the Nov 16 mod changes** (new Nether, End and structure setup, with Tectonic retuned). `LEVEL_TYPE` is blank (default world). An earlier world was abandoned because the world-gen stack changed.
- Worldgen changes only affect ungenerated chunks. To test, reset the dimension folder (`DIM-1` is the Nether, `DIM1` is the End) or use a new world with the same seed.

### Recipe viewer

- **EMI + EMI for Create**, not JEI, because EMI alone doesn't show Create machine recipes and JEI+EMI together have open bugs. EMI's recipe-tree feature isn't used.
- **TooManyRecipeViewers** was added so the Stock Ticker's "Fill Items" works: it runs JEI plugins inside EMI. It fixed regular recipes. Mechanical Crafting recipes are never eligible, so the fill button stays greyed out.
- A move back to JEI is being considered (see open tasks).

### Tooling

- **packwiz + GitHub, Modrinth first** (CurseForge downloads can be restricted for third parties).
- **Access via Tailscale**, working without issue. No ports are exposed.
- **Backups:** Simple Backups (3 rotating) plus manual downloads. Remote backup is prepared but off (see runbook).

## Config choices with non-obvious reasons

Current values are in `/config`; `git log -p config/<file>` shows what changed.

| File | Setting (current) | Why |
|---|---|---|
| `create-server.toml` | `maxChainConveyorLength = 64`, `mechanicalPumpRange = 32` | Doubled (defaults 32 and 16) for longer chain conveyors and to reduce pump spam. |
| `create-server.toml` | `packagePortRange = 10` | Raised from 5. Reason not recorded. |
| `create_jetpack-common.toml` | `hover_descend = -0.001` | Slower descent while hovering (default -0.03). Edit the file, not the in-game menu (crashes the server). |
| `DistantHorizons.toml` | `logGarbageCollectorWarning = false`, `showGarbageCollectorWarning = false` | Suppress a false-positive warning in logs and on client join. |
| `DistantHorizons.toml` | `numberOfThreads = 2` (was 4) | The server has 4 cores, shared with the media stack. Distant terrain fills in more slowly; players with a faster PC can raise it in their own game. |
| `DistantHorizons.toml` | `ignoredRenderBlockCsv` lists all 17 copycat blocks from Create and Create: Connected | Distant Horizons draws copycats wrong, so they are hidden in LODs. |
| `DistantHorizons.toml` | `enableAutoUpdater = false` | Players keep the version the pack ships. |
| `fallingtree.json` | `maxSize = 200` | Allow larger trees to be cut in one go (default 100). |
| `tectonic.json` | `continents_scale = 0.25`, `ocean_offset = -0.85` | Continent and ocean size. In Tectonic's config, lowering numbers tends to *increase* effects. `ocean_offset` at -1 or lower generated landless mushroom-field biomes in the ocean, spawning mod structures underwater. -0.8 is the default; -0.85 is **confirmed working** on the current world. History: ocean_offset -2, -1, -0.75, -0.85; continents_scale 0.3, 0.1, 0.15, 0.25. |
| `terralith.json` | `skylands = false` | Removes floating (sky) islands. |
| `travelersbackpack-server.toml` | `chance = 0.001` (default 0.005); overworld spawns limited to zombies and skeletons; Nether spawns to piglins; backpack lists limited to mob-themed backpacks | Keep backpacks rare and mob-appropriate. Original lists were not recorded. |
| `waystones-common.toml` | teleport XP cost `scaled_add_xp_cost(distance, 0.10)` (was 0.01); capped by `max_xp_cost(27)` | Teleporting is deliberately costly so travel goes by train or airship. |
| `quark-common.toml` | The automation, world and mobs categories are disabled, along with the Q button and many individual building, tweak and oddity features. The other categories stay on. | Keep Quark's QoL features without its extra content. See `git log -p config/quark-common.toml`. The reasons for individual features were not recorded. |

## Notes on non-obvious mods

| Mod | Why it's there |
|---|---|
| Create Collision Crashfix | Third-party fix for the Create 6.0.10 `mf.axis` crash. **Remove when Create 6.0.11 releases.** |
| Aeronautics Hot Air Fix | Fixes a graphical error on hot air envelopes with Iris shaders. |
| Copycats+ aeronautics weight, Jade Sable Compat | Sable compatibility (mass for copycat blocks, correct Jade selection on sub-levels). |
| Colorwheel | Shader compatibility with Flywheel (Create's renderer). |
| Paxi | Datapack loader for the Moog's tweaks. Requires YUNG's API. |
| Shuffle | Works with copycat blocks, which Quark's Trowel doesn't. |
| Elytra Slot + Caelus | Own equipment slot for elytras (via Curios) and Create: Jetpack functionality on them. |
| Create: Oxidized | Copper aging recipes. |
| Dynamic Waters | Flowing rivers. |
| Distant Horizons | LOD rendering. Also usable as the pregenerator. **Pinned at 3.3.3 (Dec 20).** Updating to 3.4.1 resets the whole config file to Distant Horizons' defaults, on the server and for every player (tested). After such an update, rebuild the pack's config from the new version's file. 3.4.0 also draws nearby LODs with real block shapes by default (`enableBlockModels`), which may cost performance; not measured. |

**Version constraints:** Sodium must be 0.8.12 or newer for Sable 2.0+ and Aeronautics 1.3+ (older advice for Sodium 0.6.x is outdated). Mods that depend on Sodium Options API are incompatible. Shaders and Iris have known rendering problems with Aeronautics contraptions, so keep them optional. Addon blocks from other mods may need Sable compat patches for mass and behavior (check the Sable Addons directory).

## Known issues and watchlist

- **Sable and chunk loading.** Vehicles larger than the simulation distance may fail to load their chunks. Chunk loaders should be used on large vehicles.
- **Create: Power Loader with Sable sub-levels.** The changelog lists compatibility and a later memory-leak fix, but users still report issues on the newest version. A separate compatibility mod exists (Sable Power Loader Compat) and is not installed. Watch whether loaders on Aeronautics vehicles keep both the real-world and sub-level chunks loaded.
- **Create logistics and unloaded chunks.** Packages sit in conveyor block data and only move when their chunks tick, so chain conveyors stall at unloaded chunks (a Create maintainer calls this intended). The far Packager must also be loaded to fill an order. `/forceload add x1 z1 x2 z2` (block coordinates, 256-chunk cap) is the vanilla workaround.
- **Create Slice & Dice vs Create: Central Kitchen.** Both convert Farmer's Delight's cutting recipes, with unknown interaction. Not yet tested. Central Kitchen covers everything Slice & Dice does except its Sprinkler block, so the fix would be to remove Slice & Dice.
- **Early-game bottlenecks.** Iron and zinc felt very scarce, and the Blaze Burner (for mechanical crafters) was the second wall. These notes predate Create: Resource Tweaks, so re-evaluate.
- **AE2 meteors spawn too frequently.**
- **Respawn point on a Sable sub-level sends the player to plot-space coordinates (Dec 14). A sleeping bag on an Aeronautics contraption put a player at about x=20.48M, z=20.48M on respawn. Chunk generation there threw an NPE (ChunkMap.acquireGeneration, chunkholder null), and the server hung. Logging in repeats it because the bad position is saved in the player data. Fix: edit playerdata/<uuid>.dat (Pos, Dimension, Spawn* tags). Rule: no beds or bags on contraptions until fixed upstream.**

## Open tasks

- [ ] **Pregeneration tool: Chunky vs Distant Horizons.** Undecided; no pregen has been run since the world was created. Research which to keep long-term. DH's pregenerator avoids the mod swap and builds chunks and LODs in one pass, but has no pause/resume. See the runbook for both workflows.
- [ ] **Enderman and creeper griefing without turning off `mobGriefing`** (it would also stop villager crop harvesting). Enderman idea: a datapack that empties the `minecraft:enderman_holdable` block tag. Creepers: no clean vanilla option; a server-side mod ("Creeper No Break Blocks") was suggested. Neither is in the repo yet.
- [ ] **JEI vs EMI.** Test JEI on a branch with the five EMI mods removed (EMI, EMI for Create, EMI Loot, EMI Ores, TMRV) and see whether the Mechanical Crafting fill button works. Unknown whether it will, since TMRV already runs Create's JEI plugin. JEI has no direct equivalents for EMI Loot and EMI Ores.
- [ ] **Mod update triage.** Not done. Pending updates seen on Dec 4 included Create Connected, Controlling and Distant Horizons.
- [ ] **Performance** (consolidated):
  - A spark report with a single player showed an average of about 14 ms per tick (MSPT), a 214 ms spike, and a host with 27.9 of 33.4 GB RAM in use. The CPU is a 4-core i3-12100 shared with the media stack.
  - Two players flying at elytra speed get rubber-banding and stalls at unloaded chunks. Capture a spark profile with two players flying, including the call tree.
  - Try a 12 GB heap, check autosave-interval spikes, and check the world is on `/mnt/cache`, not `/mnt/user`.
  - Pregeneration and simulation/view distance are the main levers for chunk stalls.
- [ ] **Enable the remote backup** once it can only run while the server is stopped.
- [ ] **`test` branch plus test server** (needs a finalized world so a consistent world file can be copied over).
- [ ] **Progression gates for each tech stage.**
- [ ] **Confirm Create 6.0.11 and remove the crashfix** when it releases.
- [ ] **Remove leftover items:** `laserio.pw.toml` is still in the repo as of the Dec 13 commit.
