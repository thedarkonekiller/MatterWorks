# Changelog

All notable changes to **MatterWorks** are documented in this file.

## [orbital 0.3.3] - 2026-12-25

### Changed
- **`Orbital` (`0.3.3` — `1.21.1`, `26.1.2`, `26.2`) — HD animations & dynamic 3D effects for the launch bay:**
  - **Animated HD 64×64 textures (16 frames, `interpolate: true`):** rising cyan plasma flow + pulsing core and runes on `tether_core.png`, amber/copper induction wave climbing the 4 superconducting coils + cyan wave in the grilles on `thruster_vent.png`, and cyan breathing glow of the 4 corner runes on `tether_plinth.png`.
  - **3D animations in `TetherControllerBER`:** tilted counter-rotating double gyroscopic ring around the laser, 3 electromagnetic waves sliding from the lens to the upper focus and 4 plasma arcs linking the copper coils to the central focus (speed, color and direction react to the *Buoy linked*, *Flight active*, *Atmospheric Fishing* and *Kessler Alert* states).
  - Verified export of the 3 `.jar` files `0.3.3` to `RELEASE_JARS/`.

## [orbital 0.3.2] - 2026-12-25

### Changed
- **`Orbital` (`0.3.2` — `1.21.1`, `26.1.2`, `26.2`) — Visual fix, 4-corner symmetry & UV alignment of the `orbital_tether_formed` multiblock:**
  - **New dedicated HD 64×64 textures (same riveted steel / verdigris copper / cyan rune style):** `tether_beam.png` (complete *tileable* horizontal beam, top+bottom, forming a closed frame all around and removing the cut-off “inverted U” effect), `tether_beam_cap.png` (mirrored corner cap with a 45° miter continuous with `tether_beam`, zero sliced rivets) and `tether_plinth.png` (framed corner plinth with a mirrored cyan orbital rune, removing the white laser strip and copper ring cut off at the edges).
  - **Full mirror symmetry of the 4 corners & `orbital_tether_formed.json` geometry:** mirrored orientation of the 4 corner caps, the 4 foot plinths and the 4 diagonal 45° stabilizer arms (steel/copper faces symmetrical on all 4 N/S/E/W sides), 3×16 px segmentation (1:1 texel density) of the 4 upper beams and 4 base decks, closing of the 1-block gap on the east/west sides (`upper_gantry_west` / `upper_gantry_east` + copper rails) and removal of the 2 *z-fighting* spots (`energy_port` / `cargo_hatch`).
  - Verified export of the 3 `.jar` files `0.3.2` to `RELEASE_JARS/` (fix for the export script, which had picked up the previous `0.3.0` archive).

## [terrarium 0.4.1] - 2026-12-25

### Changed
- **`Terrarium` (`0.4.1` — `1.21.1`, `26.1.2`, `26.2`) — Complete visual overhaul of the assembled Terrarium & animated HD 64×64 textures:**
  - **Flush exoskeleton (`TerrariumFrameBlock` + `ChronoGlassBlock`):** removed the old offset between thin beams (`4.5..11.5`) and full panes (`0..16`); `TerrariumFrame` becomes a solid full 16×16 chassis with clean native culling (no more floating glass or stray double borders) and a unified upper containment deck (`terrarium_frame_deck.png`).
  - **Animated HD 64×64 textures (`.png` + `.png.mcmeta`) & glowing emissive overlays:**
    - Assembled `BiosphereController`: **continuously rotating 3D emerald holographic globe (16 frames)**, double orbiting chrono-violet ring, vertical scan line and animated telemetry LEDs in the side vents.
    - `TerrariumFrame`: pulsing emerald energy conduits with a progressive wave + glowing upper deck nodes (`terrarium_frame_emissive` / `terrarium_frame_deck_emissive`).
    - `ChronoGlass`: emerald-tinted crystal glass with a **sliding diagonal holographic reflection** (`chrono_glass_center`) and a pulsing emerald/copper containment seal (`chrono_glass_edge`).
    - `CatalystInput` & `HarvestBus`: upper faces unified into an industrial deck + **golden intake rings pulsing inward** and **cyan extraction chevrons scrolling upward** (emissive).
  - **Living 3D rendering from the moment of assembly (`BiosphereControllerBER`):** ceiling climate projector with a counter-rotating double holographic ring + light volumetric beam, stasis filaments with rising energy packets in the 4 inner corners, discreet horizontal bio-scanner sweep and a **standby Biosphere hologram (`IDLE`)** (emerald octahedron + orbital rings) in the center as long as no biome is selected.
  - Export of the 3 `.jar` files `0.4.1` to `RELEASE_JARS/` and update of `docs/players/terrarium.md`.

## [gastronomy 0.3.1] - 2026-12-25

### Changed
- **`Gastronomy` (`0.3.1` — `1.21.1`, `26.1.2`, `26.2`) — Complete overhaul of the anatomical 3D model into an animated 3D Stomach & Mouth:**
  - **J-shaped anatomical 3D stomach (`gastronomic_reactor_formed.json` + HD 64×64 texture `stomach_organ.png`):** the square/octagonal tank is replaced by a true asymmetrical biomechanical digestive organ hanging in a light harness: raised, domed **Fundus**, muscular **Greater Curvature** with folds (*rugae*), open concave **Lesser Curvature**, copper-ringed **Antrum & Pyloric Sphincter**, ringed **Duodenum** connected to the `CrystallizerGland`, recessed inspection porthole and translucent bio-glass window revealing the bubbling Gastric Acid + rising bubbles + rotating nutrient bolus.
  - **Continuous organic breathing (`StomachCoreBER`):** the whole stomach breathes and contracts in peristaltic waves (anchored to the ground at `Y = -1`), speeding up during digestion/Sugar Rush, snoring during a Sugar Crash and spasming during Indigestion.
  - **Animated articulated 3D mouth (`gastronomic_peristaltic_pump.json`, `gastronomic_mouth_jaw_upper/lower.json`, `gastronomic_mouth_jaw_upper/lower_netherite.json` + HD 64×64 texture `stomach_mouth.png`):** pulsing ringed esophagus topped by two articulated 3D jaws with 3D teeth (ivory by default, **glowing forged Netherite fangs** as soon as `netherite_teeth` is installed) and an animated pink tongue that actively chews during digestion, breathes/clacks at rest, hangs out during a Sugar Crash (`Zzz`) and gags during Indigestion.
  - **Repositioned 3D Michelin Chef's Hat:** perched on the dome of the Fundus to leave the animated mouth fully visible.
  - Export of the 3 `.jar` files `0.3.1` to `RELEASE_JARS/` and update of `docs/players/gastronomy.md`.

## [terrarium 0.4.0] - 2026-12-25

### Added
- **`Terrarium` (`0.4.0` — `1.21.1`, `26.1.2`, `26.2`) — Tapping the Glass, Configurable Glitched Biomes & Orbital / Gastronomy Synergies:**
  - **Tapping the Glass (`ChronoGlassBlock` + `BiosphereControllerBE#handleGlassTap`):** empty-hand right-click on any `Chrono Glass` pane (40-tick cooldown), triggering a reaction per species: **Creeper** (false alarm with harmless fireworks), **Enderman** (teleports in front of the pane and stares at the player), **Warden** (mini sonic wave blocked by the glass), **Ender Dragon / Wither** (miniature roar/growl + particles), other mobs (hops + hearts/notes).
  - **Glitched Biomes / 100 % Modpack-Dev Hybridization (`BiomeHybridManager` / `BiomeHybridDefinition`):** two layers, Datapack (`data/<ns>/terrarium_hybrids/*.json`) + direct config folder (`config/matterworks_terrarium/hybrids/*.json`) + `/matterworks_terrarium export_hybrids [overwrite]` command + KubeJS API (`TerrariumKubeJsCompat.registerHybridJson` / `removeHybrid`). 3 default hybrids (`nether_ocean_glitch`, `end_cherry_glitch`, `deep_lush_glitch`), partial cosmetic replacement of the floor (without altering the exact 1:1 refund), glitched aura tint and new item **`Reality Shard`** (`matterworks_terrarium:reality_shard`).
  - **Orbital × Terrarium Synergy (Cosmic `Bio-Capsule`):** native support for the `CosmicMutated` / `CosmicTier` tag on `BioCapsuleItem` and `BiosphereControllerBE` (kept on insertion and extraction), mob floating in low gravity with star particles, rotating stellar ring in `BiosphereControllerBER` for cosmic bosses and cosmic bonus loot (Starlight Dust / Reality Shard / Nether Star).
  - **Gastronomy × Terrarium Synergy (Gastric Acid → Bioluminescent/Toxic Mode):** `4,000 mB` internal fluid tank accepting `#c:gastric_acid` through pipes or a bucket on `CatalystInput` / `BiosphereController` → `+50 %` speed, neon green aura in `BiosphereControllerBER`, toxic particles and bonus drop chances (`gastronomic_crystal` / `slime_ball` / `glow_ink_sac`).
  - HD 64×64 texture `reality_shard.png`, `1.21.1` models & `items/reality_shard.json` (`26.x`), EN/FR translations, `docs/players/terrarium.md`, `docs/modpack-devs/terrarium.md`, `neuralbridge_tests/terrarium_ecosystem_cycle.json` and export of the 3 `.jar` files `0.4.0` to `RELEASE_JARS/`.

## [gastronomy 0.3.0] - 2026-12-25

### Added
- **`Gastronomy` (`0.3.0` — `1.21.1`, `26.1.2`, `26.2`) — Digestive Reactions, Michelin Stars (1–3 ★), “Netherite Teeth” Upgrade & Orbital Synergy:**
  - **3 Digestive Reactions:** **Spicy** (`#matterworks_gastronomy:spicy_foods`) → **Fire Burp** instantly cooking items on the ground (`RecipeType.SMELTING`); **Sweet** (`#matterworks_gastronomy:sugary_foods`) → **Sugar Rush** (3D BER vibration + ×3 speed for 20 s) followed by a **Sugar Crash** (`Zzz` 10 s); **Spoiled** (`#matterworks_gastronomy:spoiled_foods`) → **Explosive Indigestion** (+150 mB acid + **Undigested Nuggets** `undigested_nugget` that can be opened, with a rare hidden diamond).
  - **Michelin Star System (1 to 3 ★):** computed from `DietMemory` (diversity + average nutrition) → 3D rendering of a **Chef's Hat** + 1 to 3 **golden orbiting stars** in `StomachCoreBER`, Saturation aura (and Regeneration at 3 ★), yield bonus up to `+30 %` and production of **Gastronomic Crystals** (`gastronomic_crystal`).
  - **“Netherite Teeth” Upgrade (*Industrial Pica*):** `netherite_teeth` item applied by right-clicking the `StomachCore` or `MouthHopper` (atomically refunded on breaking), allowing it to chew tools/armor into ingots/nuggets and **TNT** into `+1,000 mB` of acid + crystals + a non-destructive **Kinetic Burp** (knockback ≤ 12 blocks).
  - **Orbital × Gastronomy Synergy:** native detection of **Freeze-Dried Space Rations** (`FreezeDriedRation` / `matterworks_orbital:space_ration`) → full immunity to indigestion in `DietMemory`, counted as a unique gastronomic dish toward 3 ★ Michelin, ×1.4 speed and +25 % yield.
  - HD 64×64 textures, tags, recipe, EN/FR translations, `docs/players/gastronomy.md`, `docs/modpack-devs/gastronomy.md`, `neuralbridge_tests/gastronomy_digestion_cycle.json` and export of the 3 `.jar` files `0.3.0` to `RELEASE_JARS/`.

## [orbital 0.3.0] - 2026-12-25

### Added
- **`Orbital` (`0.3.0` — `1.21.1`, `26.1.2`, `26.2`) — Orbital Pollution / Kessler Syndrome, Lost Parcels, Atmospheric Fishing & Inter-Mod Synergies:**
  - **Orbital Disposal & Kessler Syndrome (`data/<ns>/orbital_disposal/*.json` + `OrbitalConfig`):** 100 % configurable JSON rules defining the consumed item/tag, `pollution_delta`, the **FE bonus** (`fe_bonus`), the stackable **yield bonus** (`next_mission_yield_bonus`) and a list of **several reward items with independent `%` chances** (`rewards[]`). Above the threshold (`kesslerThreshold`, default `100`), red alert beam + shower of flaming cobble meteorites until a cleanup mission is sent (`matterworks_orbital:debris_net`).
  - **Lost Parcels (*Amazon Prime Orbital*, `data/<ns>/lost_parcels/*.json`):** new openable `lost_parcel` item (JSON tables + KubeJS), WTF loot (anti-gravity `lunar_cheese`, `vintage_satellite` radio sonar/can be dismantled) and a rare **Drop Pod** event crashing near the base.
  - **Atmospheric Fishing (Reversed Beam):** toggled with the `[↑/↓]` GUI button (`ToggleTetherPolarityPayload`) or a Redstone signal → reversed violet beam capturing **Bottled Lightning** (`bottled_lightning`) during thunderstorms, sucking in **Phantoms** at night and condensing **Solidified Cloud Blocks** (`solid_cloud`, absorb 100 % of fall damage).
  - **Inter-Mod Synergy Hooks (zero hard dependency):** **Orbital × Terrarium** (mutation of any filled `matterworks_terrarium:bio_capsule` into its **Cosmic** version `CosmicMutated` inside the anti-duplication escrow) and **Orbital × Gastronomy** (transformation of food into a **Freeze-Dried Space Ration** `space_ration` with ×3 saturation and the `FreezeDriedRation` marker).
  - HD 64×64 textures, recipes, EN/FR translations, `OrbitalKubeJsCompat`, `docs/players/orbital.md`, `docs/modpack-devs/orbital.md`, `neuralbridge_tests/orbital_tether_cycle.json` and export of the 3 `.jar` files `0.3.0` to `RELEASE_JARS/`.

## [terrarium 0.3.0] - 2026-12-25

### Added
- **`Terrarium` (`0.3.0` — `1.21.1`, `26.1.2`, `26.2`) — 100 % JSON Biome Overhaul, Auto-Construction, Two-Way Bio-Capsule & Miniaturized Bosses:**
  - **63 vanilla biomes by default** (`data/matterworks_terrarium/terrarium_biomes/*.json`: 53 Overworld, 5 Nether, 5 End) + **second layer for Modpack Devs** through `config/matterworks_terrarium/biomes/*.json` (overrides, additions, `"enabled": false`, export through `/matterworks_terrarium export_biomes` or `common.toml`).
  - **New Catalog GUI (`BiosphereControllerScreen` 292×220):** search, dimension filters (`All/OW/N/End`), full icon/tooltip, real-time block submission checklist, Submission slot + `[+]` button (inventory) + pipe automation (`CatalystInput`), Bio-Capsule slot + `[↑]` button (extraction), `Reset` button and Ponder `[?]`.
  - **Animated layer-by-layer auto-construction (`BiomeInteriorBuilder` / `BiomePalette`):** once 100 % of the blocks are submitted, builds real Minecraft blocks (procedural palette or `custom_layers`) adapted to the size `5³..13³`, locked against mining, with clean removal (fluids included) and an exact 1:1 refund protected against duplication.
  - **Two-way Bio-Capsule & Miniaturization:** captures all mobs and bosses (including `EnderDragonPart`, HP threshold & blacklist configurable in `common.toml`), insertion (right-click or GUI slot) after the biome is built, extraction with an empty Bio-Capsule (right-click or GUI) restoring the original scale. Living mobs are miniaturized through `Attributes.SCALE`, pacified and invincible; `EnderDragon` and `WitherBoss` are rendered as an animated miniature BER diorama (zero Boss Bar).
  - **Break lock while a mob is present:** no Terrarium block can be dismantled while a mob is inside (clear message; `Sneak + Creative` admin bypass).
  - **Optional Discovery Mode & `Biome Scanner`:** new item `matterworks_terrarium:biome_scanner` (recipe + HD texture), `requireBiomeDiscovery` option (default `false`) and `/matterworks_terrarium unlock|reset_discovery` commands.
  - Update of JEI/EMI (`Ecosystem3DPreviewRenderer`), KubeJS, Ponder, EN/FR localization, `docs/players/terrarium.md`, `docs/modpack-devs/terrarium.md`, `neuralbridge_tests/terrarium_ecosystem_cycle.json` and export of the 3 `.jar` files `0.3.0` to `RELEASE_JARS/`.

## [core 0.3.0] - 2026-12-25

### Added
- **Complete `26.1.2` & `26.2` port (Java 25) — full parity with `1.21.1` (`Core` `0.3.0`, `Orbital` `0.2.1`, `Gastronomy` `0.2.1`, `Terrarium` `0.2.1`):**
  - **`Core` (`26.1.2` & `26.2`):** port of the native 3D Ponder engine (`MatterWorksPonderScreen` through `GuiGraphicsExtractor` / `Matrix3x2fStack` / `MouseButtonEvent` + `Minecraft.getInstance().gui.setScreen(...)` adaptation on `26.2`) and of `MatterWorksGuiTheme`, republished to `mavenLocal`.
  - Synchronization of all EN/FR language files, recipes and export of the **12 `.jar` files**, all up to date, to `RELEASE_JARS/`.
- **`Core` (`0.3.0` — `1.21.1`) — Native interactive 3D Ponder engine & shared GUI theme:**
  - New classes `PonderStep`, `PonderScene`, `PonderRegistry` and `MatterWorksPonderScreen` (no external dependency): drag-and-drop orbital camera + scroll wheel zoom, clickable multi-step timeline (Play/Pause, Previous/Next, Reset), layer-by-layer reveal, glowing outlines & projected 3D labels and `EffectRenderer` hook.
  - New shared `MatterWorksGuiTheme` for the industrial GUIs of the 3 multiblocks (FE/fluid gauges, progress bars, badges and Ponder `[?]` button).
  - Republication of `matterworks_core:0.3.0` to `mavenLocal` and update of the dependency in `Orbital`, `Gastronomy` and `Terrarium` (`1.21.1`).

## [orbital 0.2.1] - 2026-12-25

### Added
- **Complete `26.1.2` & `26.2` port (Java 25) — full parity with `1.21.1` (`Core` `0.3.0`, `Orbital` `0.2.1`, `Gastronomy` `0.2.1`, `Terrarium` `0.2.1`):**
  - **`Orbital` / `Gastronomy` / `Terrarium` (`26.1.2` & `26.2`):** port of the 3 GUIs (`ResourceHandlerSlot` + `IMenuTypeExtension` + 26.x `AbstractContainerScreen`), of the 3 interactive Ponder scenes `[?]`, of the `Bio-Capsule` (`TagValueOutput` + `EntitySpawnRequest` on `26.2` + `items/bio_capsule.json` selector), of the Terrarium visual overhaul (`BiosphereControllerBER` with `FULL_BRIGHT_LIGHT = 0x00F000F0`, full floor, clean beams, HD controller `biosphere_controller.png`) and of the `gastronomic_reactor_formed.json` model fix (`z=-15.95`).
  - Synchronization of all EN/FR language files, recipes and export of the **12 `.jar` files**, all up to date, to `RELEASE_JARS/`.

### Fixed
- **`Orbital` (`0.2.1` — `1.21.1`) — Overlapping GUI text (`TetherControllerScreen`):** removed the `Cap`/`Cat` labels that overlapped `Idle`/`0%`, replaced by tooltips when hovering over empty slots (`Orbital Cargo Capsule` / `Catalyst` / `Catalyseur`).

## [gastronomy 0.2.1] - 2026-12-25

### Added
- **Complete `26.1.2` & `26.2` port (Java 25) — full parity with `1.21.1` (`Core` `0.3.0`, `Orbital` `0.2.1`, `Gastronomy` `0.2.1`, `Terrarium` `0.2.1`):**
  - **`Orbital` / `Gastronomy` / `Terrarium` (`26.1.2` & `26.2`):** port of the 3 GUIs (`ResourceHandlerSlot` + `IMenuTypeExtension` + 26.x `AbstractContainerScreen`), of the 3 interactive Ponder scenes `[?]`, of the `Bio-Capsule` (`TagValueOutput` + `EntitySpawnRequest` on `26.2` + `items/bio_capsule.json` selector), of the Terrarium visual overhaul (`BiosphereControllerBER` with `FULL_BRIGHT_LIGHT = 0x00F000F0`, full floor, clean beams, HD controller `biosphere_controller.png`) and of the `gastronomic_reactor_formed.json` model fix (`z=-15.95`).
  - Synchronization of all EN/FR language files, recipes and export of the **12 `.jar` files**, all up to date, to `RELEASE_JARS/`.

### Fixed
- **`Gastronomy` (`0.2.1` — `1.21.1`) — Missing purple/black model (`gastronomic_reactor_formed.json`):** `front_gland_acid_gauge_emissive` and `front_stomach_core_glow_lens` used `z=-16.08` (outside Minecraft's `[-16, 32]` bounds), which made the baking of the composite model fail. Brought back to `z=-15.95`, in front of their supports moved back to `-15.8` (zero Z-fighting, JSON validated `out-of-bounds=0`).

## [terrarium 0.2.1] - 2026-12-25

### Added
- **Complete `26.1.2` & `26.2` port (Java 25) — full parity with `1.21.1` (`Core` `0.3.0`, `Orbital` `0.2.1`, `Gastronomy` `0.2.1`, `Terrarium` `0.2.1`):**
  - **`Orbital` / `Gastronomy` / `Terrarium` (`26.1.2` & `26.2`):** port of the 3 GUIs (`ResourceHandlerSlot` + `IMenuTypeExtension` + 26.x `AbstractContainerScreen`), of the 3 interactive Ponder scenes `[?]`, of the `Bio-Capsule` (`TagValueOutput` + `EntitySpawnRequest` on `26.2` + `items/bio_capsule.json` selector), of the Terrarium visual overhaul (`BiosphereControllerBER` with `FULL_BRIGHT_LIGHT = 0x00F000F0`, full floor, clean beams, HD controller `biosphere_controller.png`) and of the `gastronomic_reactor_formed.json` model fix (`z=-15.95`).
  - Synchronization of all EN/FR language files, recipes and export of the **12 `.jar` files**, all up to date, to `RELEASE_JARS/`.

### Fixed
- **`Terrarium` (`0.2.1` — `1.21.1`) — Texture of the assembled `BiosphereController`:** replaced the flat placeholder `biosphere_controller_formed_front.png` in `biosphere_controller_formed.json` with the HD texture `biosphere_controller.png` + `terrarium_frame.png`, with a centered emissive holographic globe `[4,4..12,12]`.

## [orbital 0.2.0] - 2026-12-25

### Added
- **`Orbital` (`0.2.0` — `1.21.1`) — `TetherController` GUI & 3D Ponder Scene:**
  - New server-authoritative menu/screen (`TetherControllerMenu` / `TetherControllerScreen`): Capsule + Catalyst slots, 3×3 output grid, FE & fuel gauges, `Y >= 200` buoy badge, flight phase/progress and `[?]` button to `OrbitalPonderScenes` (5 steps with laser beam and animated pod).

## [gastronomy 0.2.0] - 2026-12-25

### Added
- **`Gastronomy` (`0.2.0` — `1.21.1`) — `StomachCore` GUI & 3D Ponder Scene:**
  - New server-authoritative menu/screen (`StomachCoreMenu` / `StomachCoreScreen`): 3 food input slots, 3×3 mineral grid, Gastric Acid gauge, digestion bar tinted by nutrient, visual indicator of the last 5 meals and `[?]` button to `GastronomyPonderScenes` (5 steps with animated acid and nutrient orb).

## [terrarium 0.2.0] - 2026-12-25

### Added
- **`Terrarium` (`0.2.0` — `1.21.1`) — Visual overhaul, `Bio-Capsule`, `BiosphereController` GUI & 3D Ponder Scene:**
  - New reusable and craftable item **`Bio-Capsule`** (`matterworks_terrarium:bio_capsule`, textures `bio_capsule.png` / `bio_capsule_filled.png`) to capture any non-boss creature and teleport it directly into a formed Terrarium (right-click on `Chrono Glass` or the controller) with `PersistenceRequired` and an immediate rescan.
  - New server-authoritative menu/screen (`BiosphereControllerMenu` / `BiosphereControllerScreen`): 4 catalyst slots, 18 harvest slots, FE gauge, size/multiplier, mob counter, progress and `[?]` button to `TerrariumPonderScenes` (5 steps explaining the mini-biome and the `Bio-Capsule`).
  - Visual overhaul of the assembled multiblock: full industrial floor (`terrarium_frame_floor.json` 0..16), continuous architectural beams without knobs rotated by 45° (`terrarium_frame_connected.json` / `terrarium_frame_arm.json`), recessed formed controller without a floating plane (`biosphere_controller_formed.json`) and atmospheric corner halo replacing the debug wireframe outline in `BiosphereControllerBER`.
  - New NeuralBridge test `neuralbridge_tests/terrarium_gui_ponder_and_bio_capsule.json`, update of the player/modpack-dev docs and bilingual EN/FR keys.
  - Export of the 4 `1.21.1` `.jar` files to `RELEASE_JARS/`.

## [core 0.2.0] - 2026-12-25

### Added
- **`Core` (`0.2.0` — `1.21.1`, `26.1.2`, `26.2`) — Interactive layer-by-layer view in JEI (`MultiblockJeiCategory`):**
  - Added **▲/▼** arrows (crisp pixel-art rendering with hover highlight) and a clickable badge (`ALL`/`TOUT` or `X/Y`) in the **Multiblock Assembly** tab for all MatterWorks multiblocks (`Core`, `Orbital`, `Gastronomy`, `Terrarium`).
  - **Full assembled** view by default, layer-by-layer navigation from the base (`1/N` → `N/N`) by click or mouse wheel, independent state per multiblock and bilingual EN/FR tooltips.
  - Wider JEI page (`176×136`), dynamic adjustment of long titles (scale reduction + `...` truncation + full tooltip) to avoid overlapping the controller icon, corrected display order of dimensions (`X×Z×Y`) and BOM grid changed to `9×2` centered slots.
  - New bilingual translation keys (`en_us.json` / `fr_fr.json`).

## [orbital 0.1.4] - 2026-12-25

### Fixed
- **`Orbital` (`0.1.4` — `1.21.1`, `26.1.2`, `26.2`) — JEI layout & long texts (`OrbitalTetherJeiCategory`):**
  - Wider page (`184×136`) and repositioned drops header (`y=81`, color `#334155`, readable on the JEI background) and output slots (`x=11 + col*18`, `y=94 + row*18`) to remove the overlap with the 3D preview and the slots.
  - Added a readable dark panel behind the tier information (`x=72..180, y=4..45`) and automatic adjustment + tooltip on the tier name and dimension to avoid any overflow on the right (e.g. `Overworld Low Orbit`).
  - Update of the `matterworksCore = "0.2.0"` dependency and export of the `Core 0.2.0` / `Orbital 0.1.4` `.jar` files to `RELEASE_JARS/`.

## [gastronomy 0.1.5] - 2026-12-25

### Fixed
- **`Gastronomy` (`0.1.5` — `1.21.1`, `26.1.2`, `26.2`) — Visual glitches & Z-fighting of the 3×3×3 multiblock (`gastronomic_reactor_formed.json` + `StomachCoreBER`):**
  - Reduced the 45°-rotated volumes that stuck out of the front: `vat_glass_octagonal_bulge_45` (`[-10..26]` → `[-6.8..22.8]`, no longer goes through the front porthole `front_stomach_core_porthole`) and `base_octagonal_copper_skirt` (`[-11..27]` → `[-6.0..22.0]`, no longer sticks out through the lower crystallizer gland `front_crystallizer_gland_bay`).
  - Removed the coplanar Z-fighting on the emissive portholes (`front_stomach_core_glow_lens` moved to `z=-16.08` with 1:1 UV `[3.5, 3.5, 12.5, 12.5]`, `front_gland_acid_gauge_emissive` moved to `z=-16.08` and reconnected to `#gland` instead of `#core`), and between `copper_hoop_lower` (`[-12.5..28.5]`) and `vat_glass_main_belly` (`minY=-4`).
  - Adjusted the dynamic liquid volume in `StomachCoreBER` (`innerW` `0.96` → `0.84`, `minY` `-0.30` → `-0.24`, `maxRange` `1.46` → `1.38`) so that no acid edge goes through the glass walls.

## [core 0.1.2] - 2026-12-25

### Fixed
- **Complete GuideME integration on all 4 mods (`Core` `0.1.2`, `Orbital` `0.1.3`, `Gastronomy` `0.1.4`, `Terrarium` `0.1.3` — `1.21.1`, `26.1.2`, `26.2`):**
  - **`Core`:** Added the interactive 3D manual `matterworks_core:core_guide` (`assets/matterworks_core/guides/core/index.md` with a 3×3×3 `<GameScene>` and `item_ids`), `IGuideMeCompat#createGuideItem` / `registerGuide` helpers in `GuideMeCompatModule` and the GuideME book in the creative tab.
  - Synchronization on `1.21.1`, `26.1.2` (`guideme 26.1.17-beta`) and `26.2` (`guideme 26.2.2-alpha`), republication of `Core` `0.1.2` to `mavenLocal` and export of the 12 `.jar` files to `RELEASE_JARS/`.

## [orbital 0.1.3] - 2026-12-25

### Fixed
- **Complete GuideME integration on all 4 mods (`Core` `0.1.2`, `Orbital` `0.1.3`, `Gastronomy` `0.1.4`, `Terrarium` `0.1.3` — `1.21.1`, `26.1.2`, `26.2`):**
  - **`Orbital` / `Gastronomy` / `Terrarium`:** Safe client-only registration of the guides (prevents dedicated server crashes) with bilingual EN/FR `GuideItemSettings`, `Guides.createGuideItem(...)` books added to the 4 creative tabs, effective registration of `matterworks_terrarium:guide` in `MatterWorksTerrarium`, and `item_ids:` added to every Markdown page for the **Hold G** key (`OpenGuideHotkey`).
  - Synchronization on `1.21.1`, `26.1.2` (`guideme 26.1.17-beta`) and `26.2` (`guideme 26.2.2-alpha`), republication of `Core` `0.1.2` to `mavenLocal` and export of the 12 `.jar` files to `RELEASE_JARS/`.

## [gastronomy 0.1.4] - 2026-12-25

### Fixed
- **Complete GuideME integration on all 4 mods (`Core` `0.1.2`, `Orbital` `0.1.3`, `Gastronomy` `0.1.4`, `Terrarium` `0.1.3` — `1.21.1`, `26.1.2`, `26.2`):**
  - **`Orbital` / `Gastronomy` / `Terrarium`:** Safe client-only registration of the guides (prevents dedicated server crashes) with bilingual EN/FR `GuideItemSettings`, `Guides.createGuideItem(...)` books added to the 4 creative tabs, effective registration of `matterworks_terrarium:guide` in `MatterWorksTerrarium`, and `item_ids:` added to every Markdown page for the **Hold G** key (`OpenGuideHotkey`).
  - Synchronization on `1.21.1`, `26.1.2` (`guideme 26.1.17-beta`) and `26.2` (`guideme 26.2.2-alpha`), republication of `Core` `0.1.2` to `mavenLocal` and export of the 12 `.jar` files to `RELEASE_JARS/`.

## [terrarium 0.1.3] - 2026-12-25

### Fixed
- **Complete GuideME integration on all 4 mods (`Core` `0.1.2`, `Orbital` `0.1.3`, `Gastronomy` `0.1.4`, `Terrarium` `0.1.3` — `1.21.1`, `26.1.2`, `26.2`):**
  - **`Orbital` / `Gastronomy` / `Terrarium`:** Safe client-only registration of the guides (prevents dedicated server crashes) with bilingual EN/FR `GuideItemSettings`, `Guides.createGuideItem(...)` books added to the 4 creative tabs, effective registration of `matterworks_terrarium:guide` in `MatterWorksTerrarium`, and `item_ids:` added to every Markdown page for the **Hold G** key (`OpenGuideHotkey`).
  - Synchronization on `1.21.1`, `26.1.2` (`guideme 26.1.17-beta`) and `26.2` (`guideme 26.2.2-alpha`), republication of `Core` `0.1.2` to `mavenLocal` and export of the 12 `.jar` files to `RELEASE_JARS/`.

## [orbital 0.1.2] - 2026-12-25

### Added
- **Complete HD 64×64 textures (`0.1.2` — `1.21.1`, `26.1.2`, `26.2`):**
  - **`Orbital`:** New 64×64 RGBA textures `item/starlight_dust.png` and `item/orbital_alloy_scrap.png` + wiring in `models/item/`.
  - SemVer bump `0.1.1` -> `0.1.2` (`Orbital`, `Gastronomy`, `Terrarium`) and export to `RELEASE_JARS/`.

## [gastronomy 0.1.2] - 2026-12-25

### Added
- **Complete HD 64×64 textures (`0.1.2` — `1.21.1`, `26.1.2`, `26.2`):**
  - **`Gastronomy`:** Replaced the 16×16 placeholders with HD 64×64 textures for `block/crystallizer_gland.png` and `item/gastric_acid_bucket.png` (RGBA).
  - SemVer bump `0.1.1` -> `0.1.2` (`Orbital`, `Gastronomy`, `Terrarium`) and export to `RELEASE_JARS/`.

## [terrarium 0.1.2] - 2026-12-25

### Added
- **Complete HD 64×64 textures (`0.1.2` — `1.21.1`, `26.1.2`, `26.2`):**
  - **`Terrarium`:** Replaced the 16×16 placeholders with HD 64×64 textures for `block/catalyst_input.png` and `block/harvest_bus.png`.
  - SemVer bump `0.1.1` -> `0.1.2` (`Orbital`, `Gastronomy`, `Terrarium`) and export to `RELEASE_JARS/`.

## [core 0.1.1] - 2026-12-25

### Fixed
- **All mods (`0.1.1` — `1.21.1`, `26.1.2`, `26.2`) — JSON Models & HD 64×64 Textures:**
  - **`Core`:** Connected the `industrial_casing`, `multiblock_io_port`, `calibration_controller`, `architect_wrench` and `holo_visor` models to the HD textures `matterworks_core:*` (replacing the vanilla placeholders `minecraft:*`).
  - SemVer bump `0.1.0` -> `0.1.1` on the 12 subprojects, republication of `Core` to `mavenLocal` and export of the 12 `.jar` files to `RELEASE_JARS/`.

## [orbital 0.1.1] - 2026-12-25

### Fixed
- **All mods (`0.1.1` — `1.21.1`, `26.1.2`, `26.2`) — JSON Models & HD 64×64 Textures:**
  - **`Orbital`:** Connected the `tether_controller`, `tether_casing`, `cargo_hatch`, `energy_port`, `orbital_buoy`, `orbital_buoy_linked` and `orbital_capsule` models to the HD textures `matterworks_orbital:*` / `matterworks_core:*`.
  - SemVer bump `0.1.0` -> `0.1.1` on the 12 subprojects, republication of `Core` to `mavenLocal` and export of the 12 `.jar` files to `RELEASE_JARS/`.
- **`Orbital` (`1.21.1`, `26.1.2`, `26.2`) — GuideME MDX (`space_tether.md`):** Replaced HTML comments (`<!-- ... -->`) with MDX syntax (`{/* ... */}`) in `assets/matterworks_orbital/guides/orbital/space_tether.md` to fix the parsing error `ParseException: Unexpected character '!'` when loading resources.

## [gastronomy 0.1.1] - 2026-12-25

### Fixed
- **All mods (`0.1.1` — `1.21.1`, `26.1.2`, `26.2`) — JSON Models & HD 64×64 Textures:**
  - **`Gastronomy`:** Connected `stomach_core`, `stomach_core_formed` and `mouth_hopper` to the HD 64×64 textures (`stomach_core.png`, `mouth_hopper.png`).
  - SemVer bump `0.1.0` -> `0.1.1` on the 12 subprojects, republication of `Core` to `mavenLocal` and export of the 12 `.jar` files to `RELEASE_JARS/`.

## [terrarium 0.1.1] - 2026-12-25

### Fixed
- **All mods (`0.1.1` — `1.21.1`, `26.1.2`, `26.2`) — JSON Models & HD 64×64 Textures:**
  - **`Terrarium`:** Connected `biosphere_controller` to the HD 64×64 textures (`biosphere_controller.png`, `terrarium_frame.png`).
  - SemVer bump `0.1.0` -> `0.1.1` on the 12 subprojects, republication of `Core` to `mavenLocal` and export of the 12 `.jar` files to `RELEASE_JARS/`.

## [terrarium 0.1.0] - 2026-12-25

### Added
- **Complete port of `Terrarium-26.1.2` (`26.1.2.130`) and `Terrarium-26.2` (`26.2.0.95`) — Java 25:**
  - Full copy of `src/main/resources/` (`assets/matterworks_terrarium/` with connected `chrono_glass`, connected `terrarium_frame`, 64×64 textures and `data/matterworks_terrarium/ecosystems/`), keeping `pack_format: 48`.
  - Migration of the NeoForge 26.x APIs (`Identifier`, `isClientSide()`, `InteractionResult`, `sendOverlayMessage`, `propagatesSkylightDown(BlockState)`, `updateShape` with `LevelReader`/`ScheduledTickAccess`, `affectNeighborsAfterRemoval`, `AddServerReloadListenersEvent`, `ValueInput`/`ValueOutput`, `ItemStacksResourceHandler`/`SimpleEnergyHandler` + `Transaction`, `SimpleJsonResourceReloadListener<JsonElement>` with `ExtraCodecs.JSON`, `new BlockEntityType<>(...)`, `BuiltInRegistries.ENTITY_TYPE.wrapAsHolder(...).is(tag)`).
  - Port of `BiosphereControllerBER` (`BlockEntityRenderer<T, S>` + `SubmitNodeCollector`, `ShapeRenderer.renderShape` in `26.1.2` and `collector.submitShapeOutline` in `26.2`), `Ecosystem3DPreviewRenderer` (`GuiGraphicsExtractor#item`) and `MatterWorksTerrariumClient` (`StandaloneModelKey`).
  - Optional `compileOnly` compatibility enabled for **JEI** (`29.54.0.123` / `30.48.0.244`) with `GuiGraphicsExtractor`; EMI module omitted on `26.x` (missing from the local cache for `26.1.2`/`26.2`).
  - Verified Gradle builds (`BUILD SUCCESSFUL`) for `Terrarium-26.1.2` (17 s) and `Terrarium-26.2` (15 s).
- **Blockbench / Immersive Engineering JSON 3D Models & Transformation Rendering (`1.21.1`):**
  - **`Terrarium-1.21.1`:** 6-direction connectivity on `TerrariumFrameBlock` with thin steel/copper/emerald connected models (`models/block/terrarium_frame_connected.json`, `terrarium_frame_arm.json`, `terrarium_frame_floor.json`), `chrono_glass` panes without inner borders aligned with the HD 64×64 texture (`chrono_glass.png`) and 3D console `biosphere_controller_formed.json`.
- **HD 64×64 textures `Terrarium-1.21.1` (`assets/matterworks_terrarium/textures/`):**
  - Blocks (seamless `block/biosphere_controller.png` with a `#10D982`/`#A855F7` holographic topographic sphere, seamless `block/terrarium_frame.png` with emerald grooves and beveled copper fittings, RGBA `block/chrono_glass.png` with a 3 px steel frame + bolted corners + 1 px `#10D982` trim + ~93 % transparent glass with diagonal reflections) and item (`item/biome_scanner.png`, RGBA with binary alpha 0/255) in crisp 64×64 pixel art (Botania + Thermal Series + Mekanism style).
- **MatterWorks Terrarium (`Terrarium-1.21.1`) — The Biome in a Bottle (`matterworks_terrarium` 0.1.0):**
  - Modular hollow multiblock from **`5×5×5` up to `13×13×13`** (`BiosphereControllerBlock/BE`, `TerrariumFrameBlock`, `ChronoGlassBlock` transparent 6-direction connected glass, `CatalystInputBlock/BE`, `HarvestBusBlock/BE`) inheriting from `AbstractMultiblockControllerBlock/BE` and protected by `AntiDupeTransactionGuard`.
  - Optimized server-side ecosystem simulation: scan of the inner volume `(N-2)³` (blocks + living entities) only on activation and every **100 ticks**, automatic assignment of `PersistenceRequired`, full anti-griefing/anti-explosion/anti-teleportation protection (`TerrariumHabitatTracker` + `TerrariumMobProtectionEvents` for Enderman, Creeper, Ghast, Blaze, Wither), and linear acceleration by size (`5×5×5 = ×1.0` up to `13×13×13 = ×4.0`).
  - Ecosystems configurable through JSON Datapacks (`data/matterworks_terrarium/ecosystems/`: **Overworld Lush**, **Nether Fortress**, **End Void**) with `SyncEcosystemsPayload` client synchronization and anti-duplication catalyst escrow.
  - Optional integrations: dedicated **JEI** (`TerrariumJeiPlugin`) and **EMI** (`TerrariumEmiPlugin`) tabs with a rotating/interactive 3D diorama of the required ecosystem + weighted drops, **GuideME** 3D manual (`<GameScene>`), **KubeJS** API + JSON schema (`TerrariumKubeJsCompat`), and automatic **AE2** / **Refined Storage** extraction on the `HarvestBus` (`TerrariumStorageCompat`).
  - Documentation (`docs/players/terrarium.md`, `docs/modpack-devs/terrarium.md`) and NeuralBridge scenario (`neuralbridge_tests/terrarium_ecosystem_cycle.json`, including the test that breaks the glass during harvest).

## [gastronomy 0.1.0] - 2026-12-25

### Added
- **Complete port of `Gastronomy-26.1.2` (`26.1.2.130`) and `Gastronomy-26.2` (`26.2.0.95`) — Java 25:**
  - Full copy of `src/main/resources/` (`assets/matterworks_gastronomy/` with 64×64 textures, animated fluid `gastric_acid_still.png` + `.mcmeta`, 3D models and `data/matterworks_gastronomy/nutrient_recipes/`), `matterworks_core` dependency in `neoforge.mods.toml`.
  - Migration of the NeoForge 26.x APIs (`Identifier`, `InteractionResult`, `propagatesSkylightDown(BlockState)`, `affectNeighborsAfterRemoval`, `AddServerReloadListenersEvent`, `ValueInput`/`ValueOutput`, `ItemStacksResourceHandler`/`FluidStacksResourceHandler` + `Transaction`, `SimpleJsonResourceReloadListener<JsonElement>` with `ExtraCodecs.JSON`, `new BlockEntityType<>(...)`, `DataComponents.FOOD` alone in `FoodNutritionUtil`).
  - Port of the `StomachCoreBER` and `PeristalticPipeBER` renderers (`BlockEntityRenderer<T, S>` + `SubmitNodeCollector` + `StandaloneModelKey`), and of `IClientFluidTypeExtensions.modifyFogColor(..., Vector4f)`.
  - Optional `compileOnly` compatibility enabled for **JEI** (`29.54.0.123` / `30.48.0.244`) with `GuiGraphicsExtractor`; `GastronomyGuideMeCompat` switched to reflection; EMI module omitted on `26.x`.
  - Verified Gradle builds (`BUILD SUCCESSFUL`) for `Gastronomy-26.1.2` (31 s) and `Gastronomy-26.2` (38 s).
- **Blockbench / Immersive Engineering JSON 3D Models & Transformation Rendering (`1.21.1`):**
  - **`Gastronomy-1.21.1`:** Composite 3D model `models/block/gastronomic_reactor_formed.json` (translucent domed glass 3×3×3 central tank with a riveted copper frame at 22.5°/45°), animated upper peristaltic pump (`models/block/gastronomic_peristaltic_pump.json`) pulsing in a sine wave in `StomachCoreBER`, and dynamic internal level of the `gastric_acid` fluid synchronized in real time with the fill level.
- **HD 64×64 textures `Gastronomy-1.21.1` (`assets/matterworks_gastronomy/textures/`):**
  - Blocks (seamless `block/stomach_core.png`, `block/mouth_hopper.png`, translucent seamless RGBA `block/peristaltic_pipe.png` with copper rings every 16 px) and animated fluid (`block/gastric_acid_still.png` 64×256 in 4 stacked frames + `block/gastric_acid_still.png.mcmeta` `interpolate: true, frametime: 3`) in crisp 64×64 pixel art (Create / Alex's Caves biomechanical style, dark steel / copper / acid green `#84FF2E`).
- **MatterWorks Gastronomy (`Gastronomy-1.21.1`) — The Digestive Plant (`matterworks_gastronomy` 0.1.0):**
  - **3×3×3** multiblock (`StomachCoreBlock/BE`, `MouthHopperBlock/BE`, `PeristalticPipeBlock/BE`, `CrystallizerGlandBlock/BE`) inheriting from `AbstractMultiblockControllerBlock/BE` and protected by `AntiDupeTransactionGuard`.
  - **`GastricAcid`** fluid (`GastricAcidFluidType`, source/flowing, liquid block, `gastric_acid_bucket`, `#c:gastric_acid` tag) + animated translucent rendering of the peristaltic pipes (`PeristalticPipeBER`), which swell in a sine wave and change color with the nutrient in transit, completed by `StomachCoreBER`.
  - Native reading of the 1.21.1 food Data Components (`DataComponents.FOOD` + NeoForge fallback `FoodNutritionUtil`, automatic Farmer's Delight / Pam's compatibility) and anti-spam memory of the **last 5 dishes** (`DietMemory`): **Indigestion** (`-80 %` speed + green particles) on repetition, **Balanced Diet** (`+50 %` ore & `GastricAcid` yield) when alternating ≥ 3 different dishes.
  - Recipes configurable through JSON Datapacks (`data/matterworks_gastronomy/nutrient_recipes/`, 7 default profiles) with `SyncNutrientRecipesPayload` client synchronization.
  - Optional integrations: dedicated **JEI** (`GastronomyJeiPlugin`) and **EMI** (`GastronomyEmiPlugin`) tabs for nutrient → ore + `GastricAcid` conversions, **GuideME** 3D manual (`<GameScene>`), **KubeJS** API + JSON schema (`GastronomyKubeJsCompat`), and **AE2** / **Refined Storage** compatible I/O buses (`GastronomyStorageCompat`).
  - Documentation (`docs/players/gastronomy.md`, `docs/modpack-devs/gastronomy.md`) and NeuralBridge scenario (`neuralbridge_tests/gastronomy_digestion_cycle.json`).

## [orbital 0.1.0] - 2026-12-25

### Added
- **Complete port of `Orbital-26.1.2` (`26.1.2.130`) and `Orbital-26.2` (`26.2.0.95`) — Java 25:**
  - Full copy of `src/main/resources/` (`assets/matterworks_orbital/` 3D models, HD 64×64 textures and `data/matterworks_orbital/orbital_tiers/`), required `matterworks_core` dependency in `neoforge.mods.toml`.
  - Migration of the NeoForge 26.x APIs (`Identifier`, `InteractionResult`, `propagatesSkylightDown(BlockState)`, `affectNeighborsAfterRemoval`, `BreakBlockEvent`, `AddServerReloadListenersEvent`, `ValueInput`/`ValueOutput`, `ItemStacksResourceHandler`/`FluidStacksResourceHandler`/`SimpleEnergyHandler` + `Transaction`, `SimpleJsonResourceReloadListener<JsonElement>` with `ExtraCodecs.JSON`, `BlockEntityType` with `Set.of(...)`, `EntityType.Builder.build(ResourceKey)`).
  - Port of the `TetherControllerBER` (`BeaconRenderer.submitBeaconBeam` laser beam + counter-rotating core) and `SpacePodRenderer` (`EntityRenderState` + `SubmitNodeCollector` + `StandaloneModelKey`) renderers.
  - Optional `compileOnly` compatibility enabled for **JEI** (`29.54.0.123` / `30.48.0.244`); `OrbitalGuideMeCompat` switched to reflection; EMI module not included on 26.x (no artifact for 26.1.2/26.2).
  - Verified Gradle builds (`BUILD SUCCESSFUL`) for `Orbital-26.1.2` and `Orbital-26.2`.
- **Blockbench / Immersive Engineering JSON 3D Models & Transformation Rendering (`1.21.1`):**
  - **`Orbital-1.21.1`:** Composite 3D model `models/block/orbital_tether_formed.json` (5×5×3 beveled steel base, 4 diagonal 45° stabilizer arms, copper superconducting coils, emissive cyan focusing ring `"shade": false` + `block_light: 15`, UVs aligned with the 64×64 textures), animated vertical laser beam (`RenderType.beaconBeam` + counter-rotating additive core) rising up to `Y=319` in `TetherControllerBER`, and multi-element 3D model `models/block/space_pod.json` with 4 thrusters + plasma plumes in `SpacePodRenderer`.
- **HD 64×64 textures `Orbital-1.21.1` (`assets/matterworks_orbital/textures/`):**
  - Blocks (seamless `block/tether_core.png`, seamless `block/thruster_vent.png`, `block/orbital_buoy.png`) and transparent alpha item (`item/space_pod_capsule.png`, binary RGBA 0/255) in crisp 64×64 pixel art (Mekanism + Ad Astra + Immersive Engineering style, dark steel / copper / cyan `#38BDF8` palette).
- **MatterWorks Orbital (`Orbital-1.21.1`) — The Space Elevator (`matterworks_orbital` 0.1.0):**
  - **5×5×3** multiblock (`TetherControllerBlock/BE`, `TetherCasingBlock`, `EnergyPortBlock/BE` FE, `CargoHatchBlock/BE` items/fluids) extending `AbstractMultiblockControllerBlock/BE` and protected by `AntiDupeTransactionGuard`.
  - Vertical laser beam link without intermediate blocks up to `OrbitalBuoyBlock/BE` (`Y >= 200`), beam rendering and unified 3D model in `TetherControllerBER`, and purely visual entity `SpacePodEntity` (`SpacePodRenderer`) rising into orbit then coming back down to deliver the resources.
  - Flight anti-duplication protection (`OrbitalBuoyTracker` in `EventPriority.HIGHEST`, `missionFinalized`, `inFlightEscrow`): idempotent interruption without duplication or phantom loot if the buoy or the base is broken mid-flight.
  - Tiers configurable through JSON Datapacks (`data/matterworks_orbital/orbital_tiers/`: Overworld Low/High, Nether, End + native support for modded dimensions) with `SyncOrbitalTiersPayload` client synchronization.
  - Optional integrations: dedicated **JEI** (`OrbitalJeiPlugin`) and **EMI** (`OrbitalEmiPlugin`) tabs with 3D structure + weighted drops, **GuideME** 3D manual (`<GameScene>`), **KubeJS** API + JSON schema (`OrbitalKubeJsCompat`), and native **AE2** / **Refined Storage** access on the `CargoHatch`.
  - Documentation (`docs/players/orbital.md`, `docs/modpack-devs/orbital.md`) and NeuralBridge scenario (`neuralbridge_tests/orbital_tether_cycle.json`).

## [core 0.1.0] - 2026-12-25

### Added
- **Synchronization & complete port of `Core-26.1.2` (`26.1.2.130`) and `Core-26.2` (`26.2.0.95`) (`publishToMavenLocal`):**
  - Copy of the HD 64×64 textures (`assets/matterworks_core/textures/block/` & `item/`), of the `formed=false/true` blockstates and of the composite 3D model `calibration_frame_formed.json`.
  - Added `MultiblockProperties` and `MultiblockPartBlock` (adapted to `propagatesSkylightDown(BlockState)` on MC 26.x).
  - Update of `CoreBlocks` (`industrial_casing` / `multiblock_io_port` `.noOcclusion()`), `MultiblockIOPortBlock` (`RenderShape.INVISIBLE` when `FORMED`), `AbstractMultiblockControllerBE` (`hidesMemberBlocksWhenFormed()`, extended `ELECTRIC_SPARK`/`END_ROD` particles, `getRenderBounds().inflate(1.25)`) and `MultiblockControllerBER` (50-tick mechanical `ASSEMBLING` animation with a double sweep wave and anisotropic scale, `ShapeRenderer` API in `26.1.2` and `submitShapeOutline` in `26.2`).
  - Verified local publication (`BUILD SUCCESSFUL` + `publishToMavenLocal`) for `Core-26.1.2` and `Core-26.2`.
- **Blockbench / Immersive Engineering JSON 3D Models & Transformation Rendering (`1.21.1`):**
  - **`Core-1.21.1`:** Added `MultiblockProperties.FORMED` + `MultiblockPartBlock` (automatic `RenderShape.INVISIBLE` hiding of the pattern's individual blocks in the `FORMED` state through `AbstractMultiblockControllerBE`, can be disabled with `hidesMemberBlocksWhenFormed()`), multi-layer `neoforge:composite` support (`cutout` + `translucent`) in `MultiblockControllerBER`, dynamic Y rotation `0/90/180/270°`, extended frustum culling `getRenderBoundingBox()` and progressive 50-tick `ASSEMBLING` animation (mechanical scale/translation wave + double scan + `ELECTRIC_SPARK` / `END_ROD` particles).
- **HD 64×64 textures `Core-1.21.1` (`assets/matterworks_core/textures/`):**
  - Blocks (seamless tileable `block/machine_casing.png` and `block/io_bus.png`) and transparent alpha items (`item/architect_wrench.png` and `item/holo_visor.png`) in crisp 64×64 pixel art (Nearest-Neighbor, Create + Immersive Engineering style).
- **Port of `Core-26.1.2` (`26.1.2.130`) and `Core-26.2` (`26.2.0.95`) — Java 25:**
  - Complete migration of the `matterworks_core` kernel to NeoForge 26.x (`Identifier`, `BreakBlockEvent`, `affectNeighborsAfterRemoval`, `ValueInput`/`ValueOutput`, `ResourceHandler`/`EnergyHandler`, `BlockEntityRenderer<T, S>` + `SubmitNodeCollector`, `StandaloneModelKey`, `GuiGraphicsExtractor`, `Equippable`).
  - `Core-26.2`-specific adaptation of `GhostBlockRenderer` and `MultiblockControllerBER` (`SubmitNodeStorage`, `FeatureRenderDispatcher.renderAllFeatures`, `submitShapeOutline`).
  - Optional `compileOnly` compatibility enabled for **JEI** (`29.54.0.123` / `30.48.0.244`) and **Curios** (`15.0.1+26.1.2` / `16.0.1+26.2`); EMI module not included on 26.x (missing from the cache for 26.1.2/26.2).
- **MatterWorks Core (`Core-1.21.1`) — Complete multiblock kernel (`matterworks_core` 0.1.0):**
  - `AntiDupeTransactionGuard` + `GuardedItemHandler`, `GuardedFluidHandler`, `GuardedEnergyStorage` wrappers: non-reentrant mutex lock, invalidation epochs, atomic simulated transactions and anti-duplication `DismantleToken` (hoppers, pipes, AE2, Refined Storage).
  - `MultiblockPattern`, `BlockMatcher`, `MultiblockRotation` (Y: 0°/90°/180°/270°), `MultiblockPatternRegistry`, `MultiblockStructureTracker` (`EventPriority.HIGHEST`) and `AbstractMultiblockControllerBE` (server validation every 40 ticks, 50-tick `ASSEMBLING` animation + particles/sounds, unified `FORMED` 3D model through `MultiblockControllerBER`).
  - Base blocks & items: `architect_wrench`, `holo_visor` (vanilla helmet + Curios `head`), `industrial_casing`, `multiblock_io_port`, `calibration_controller` (3×3×3 Calibration Frame).
  - `GhostBlockRenderer` + `GhostPlacementClientHandler` + `PlaceGhostBlockPayload`: translucent ghost block rendering and secure server-side assisted placement.
  - Optional compatibility layer (`@OptionalCompat` / `CompatManager`) for **JEI** (`@JeiPlugin`), **EMI** (`@EmiEntrypoint`, interactive 3D multiblock tab with rotation + Y-slice), **GuideME**, **KubeJS**, **AE2**, **Refined Storage** and **Curios**.
  - Documentation (`docs/players/core.md`, `docs/modpack-devs/core.md`) and NeuralBridge scenario (`neuralbridge_tests/core_multiblock_assembly.json`).
- Initialization of the 12 NeoForge Gradle subprojects (ModDevGradle `2.0.151`, Gradle `9.9.4`):
  - `Core-1.21.1`, `Core-26.1.2`, `Core-26.2` (`matterworks_core`, `mavenLocal` publication included).
  - `Orbital-1.21.1`, `Orbital-26.1.2`, `Orbital-26.2` (`matterworks_orbital`).
  - `Gastronomy-1.21.1`, `Gastronomy-26.1.2`, `Gastronomy-26.2` (`matterworks_gastronomy`).
  - `Terrarium-1.21.1`, `Terrarium-26.1.2`, `Terrarium-26.2` (`matterworks_terrarium`).
- Configuration of the local dependencies (`mavenLocal()` + `flatDir` to `../Core-<version>/build/libs`) and of the commented optional dependency blocks (`jei`, `emi`, `guideme`, `kubejs`, `ae2`, `refinedstorage`, `curios`).
