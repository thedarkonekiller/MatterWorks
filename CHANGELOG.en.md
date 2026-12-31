# Changelog

What changes in **MatterWorks** for players and modpack creators, version by version. A line that names no Minecraft version applies to all of them.

## [terrarium 0.5.0] - 2026-12-30

### Added
- The mod is available for Minecraft `26.3`.
- The Soul Sand Valley accepts the Wither, instead of the Ghast.
- The GuideME manual exists in English, shown by default, and in French.

### Changed
- The machine stops when the harvest is full, and no longer uses energy.
- Pistons no longer move the blocks of an assembled terrarium, and blocks can no longer be placed inside a built biome.
- The miniature Ender Dragon and Wither are slightly larger, and their size follows that of the terrarium.

### Fixed
- **Minecraft `26.1.2` and `26.2`:** the game stopped while loading with the mod. It now starts, the recipes work, and blocks and items have their image back.
- **Servers:** in a protected area, a visitor can no longer empty or control the machine.
- **Lost contents:** a controller destroyed by anything other than a player returns its contents, bosses included. A block or chest left inside the enclosure comes out in front of the controller.
- **Lost contents, Minecraft `26.1.2` and `26.2`:** breaking the controller of a dismantled or not yet assembled machine now drops its contents.
- **Lost contents, Minecraft `1.21.1`:** pouring a tank taken from a stack no longer erases the rest of the stack.
- **Duplication:** capturing a ridden creature no longer duplicates its rider and equipment. In `26.1.2` and `26.2`, the screen no longer duplicates submitted blocks or the creature of a Bio-Capsule.
- An enclosed Warden no longer digs into the ground. It used to disappear within seconds.
- The controller no longer turns darker once the terrarium is assembled: it gets the same light as the blocks around it.
- **Minecraft 26.x:** the miniature Ender Dragon and Wither use the game's real model, with its animations. They used to be plain colored boxes.
- **Minecraft `1.21.1`:** the miniature Ender Dragon flaps its wings.
- **Minecraft `26.1.2` and `26.2`:** the biome's light effects show their proper colors. They used to be magenta and black.
- A machine built across two chunks no longer stays stuck when you come back to it or reopen the world.
- When the harvest is nearly full, a cycle's loot is drawn only once and waits for room.
- Changing the biome returns the engaged catalyst, and a catalyst made of two items is returned in full.
- A creature with a cosmic mutation keeps it when released and captured again.
- A Bio-Capsule also works by right-clicking the glass and the controller.
- The `/kill` command kills an enclosed creature, and a creature freed by the destruction of the machine goes back to normal.
- **Minecraft `26.1.2` and `26.2`:** the machine closes immediately if an explosion destroys a Catalyst Input or a Harvest Bus.
- **Manual, JEI and EMI:** the 63 biomes are presented, the 3D scenes display correctly, and amounts and texts are no longer hidden.

### For modpacks
- A biome or hybrid file with an invalid name (capital letter, space) is ignored, with a message in the log. It used to prevent the world's data from loading.

## [gastronomy 0.4.0] - 2026-12-30

### Added
- The mod is available for Minecraft `26.3`.
- The GuideME manual exists in English, shown by default, and in French.

### Changed
- The machine stops when the meal's acid no longer fits in the tank, and the screen shows "Tank full". Excess acid used to be lost.
- A stew's bowl and a honey bottle are returned by the Crystallizer Gland. They used to be lost.
- With the Netherite Teeth, a piece with no recognized material (wooden sword, bow, fishing rod) now gives acid only. It used to return iron nuggets.

### Fixed
- **Minecraft `26.1.2` and `26.2`:** the game stopped while loading with the mod, then crashed when a pipe or the stomach was displayed. The recipes work, and blocks, items and acid have their image back.
- **Servers:** in a protected area, a visitor can no longer empty the machine.
- **Lost contents, Minecraft `26.1.2` and `26.2`:** breaking the controller of a dismantled or not yet assembled machine now drops its contents.
- **Duplication:** recycling a tool with the Netherite Teeth no longer returns more material than it cost. In `1.21.1`, emptying the gland with a nearly full inventory no longer duplicates items.
- A machine built across two chunks no longer stays stuck when you come back to it or reopen the world.
- Breaking a Stomach Core that is not assembled yet no longer blocks the neighboring machine.
- When the outputs are nearly full, a meal's ores are drawn only once and wait for room.
- The last Undigested Nugget of a stack now gives its reward.
- Pumpkin pie now gives a diamond, and the machine accepts the fermented spider eye.
- A Space Ration no longer causes indigestion after reopening the world.
- The Netherite Teeth can also be installed by right-clicking the Stomach Core. The click used to open the screen.
- **Minecraft `26.1.2` and `26.2`:** the machine closes immediately if an explosion destroys a pipe, a gland or a hopper.
- **Screen, manual, JEI and EMI:** texts no longer overlap, the pages are translated into French and show the server's recipes, and the 3D scenes display correctly.

### For modpacks
- The `gourmet_foods` tag is enough for a food to count as a luxury meal: the recipe no longer requires a minimum saturation.

## [orbital 0.4.0] - 2026-12-30

### Added
- The mod is available for Minecraft `26.3`.
- The GuideME manual exists in English, shown by default, and in French.

### Changed
- Lost Parcels are delivered by **Comet Express**.

### Fixed
- **Minecraft `26.1.2` and `26.2`:** the game stopped while loading with the mod. It now starts, the recipes work, and blocks and items have their image back.
- High Orbit, Nether Corona and End Void can finally be launched. They required more energy than the machine could spend.
- Loot from flights, waste disposal and fishing reaches the Cargo Hatch. It used to drop on the ground, out of reach of hoppers and pipes.
- In Low Orbit, food or a filled Bio-Capsule replaces the copper ingot and comes back as a Space Ration or a Cosmic Bio-Capsule. It was impossible to obtain.
- **Servers:** in a protected area, a visitor can no longer stop a flight, empty the machine or reverse the beam.
- **Lost contents, Minecraft `26.1.2` and `26.2`:** breaking the controller of a dismantled or not yet assembled machine now drops its contents.
- **Lost contents, Minecraft `1.21.1`:** energy above 50,000 FE is kept when leaving the world, and pouring a tank taken from a stack no longer erases the rest of the stack.
- A machine built across two chunks no longer stays stuck when you come back to it or reopen the world.
- A machine hit by an explosion closes its inputs and outputs immediately.
- The last Bottled Lightning of a stack gives its bottle back, and the last Lost Parcel gives all of its contents.
- The idle beam shows its indigo color in High Orbit. Between several tiers without a catalyst, the machine launches the highest one.
- **Manual, JEI and EMI:** left and right are no longer swapped, the 3D scenes display correctly, amounts are no longer hidden, and the rolls are translated into French.

### For modpacks
- New tier field `accepts_synergy_cargo`: it allows food or a filled Bio-Capsule in place of the catalyst.

## [core 0.4.0] - 2026-12-30

### Added
- The mod is available for Minecraft `26.3`.
- The GuideME manual exists in English, shown by default, and in French.

### Changed
- Assisted placement no longer works in Adventure mode.

### Fixed
- **Minecraft `26.1.2` and `26.2`:** the game stopped while loading with the mod. It now starts, the recipes work, and blocks and items have their image back.
- **Minecraft `26.2`:** the game no longer crashes when you hold the Architect's Wrench or wear the Holo-Visor Goggles.
- **Servers:** in a protected area, a visitor can no longer dismantle a machine or make its contents drop.
- **Lost contents, Minecraft `26.1.2` and `26.2`:** breaking the controller of a dismantled or not yet assembled machine now drops its contents.
- A machine built across two chunks no longer stays stuck when you come back to it or reopen the world.
- The blocks of a dismantled machine no longer stay invisible after reopening the world.
- With the goggles or the wrench, clicking a block or a creature no longer places a ghost block hidden behind it.
- Shift + right-click with the Architect's Wrench now rotates the projection.
- With Curios, players have a Head slot for the Holo-Visor Goggles, without any other mod or datapack.
- **Minecraft `1.21.1`:** the Calibration Frame keeps all its energy when the world is reopened.
- **Minecraft `26.1.2` and `26.2`:** the machine closes immediately if an explosion destroys an I/O Port.
- **Manual:** the Calibration Frame needs a single I/O Port, in the center of the base, and the 3D scenes display correctly.

### For mod developers
- **Minecraft 26.x:** the transfers in `AntiDupeTransactionGuard` also accept `ResourceHandler` and `EnergyHandler`, the only interfaces left in 26.3.

## [orbital 0.3.3] - 2026-12-25

### Changed
- The launch bay is animated: rings around the laser, energy waves and electric arcs. Their speed and color change during a flight, fishing or a Kessler alert.

## [orbital 0.3.2] - 2026-12-25

### Changed
- The assembled space elevator has new textures, and its four sides are finally symmetrical.

### Fixed
- There are no more gaps on the sides of the machine, and no more flickering faces.

## [terrarium 0.4.1] - 2026-12-25

### Changed
- The assembled terrarium has a new solid frame, flush with its glass.
- The frame, glass, controller, inputs and outputs have animated, glowing textures.
- The inside comes alive as soon as the machine is assembled: a ceiling projector, energy filaments in the corners, and a hologram until a biome is chosen.

## [gastronomy 0.3.1] - 2026-12-25

### Changed
- The assembled machine is a real stomach that breathes and contracts. A window shows the acid and the current meal.
- An animated mouth sits on top. It chews during digestion, hangs open during a Sugar Crash, gags during an Indigestion, and shows fangs once the Netherite Teeth are installed.

## [terrarium 0.4.0] - 2026-12-25

### Added
- **Tapping the glass:** right-clicking with an empty hand makes the creature react. A Creeper sets off a false alarm, an Enderman comes to stare at you, a Warden sends a small sonic wave.
- **Glitched biomes:** three hybrid biomes, and a new item, the Reality Shard.
- **With Orbital:** a creature from a Cosmic Bio-Capsule floats in the terrarium and gives extra loot.
- **With Gastronomy:** Gastric Acid, by bucket or by pipe, makes the machine 50% faster and adds chances of loot.

### For modpacks
- Glitched biomes are set by datapack (`data/<ns>/terrarium_hybrids/`), in `config/matterworks_terrarium/hybrids/` or with KubeJS. The `/matterworks_terrarium export_hybrids` command copies the mod's own.
- The acid tank holds 4,000 mB and accepts the `#c:gastric_acid` tag.

## [gastronomy 0.3.0] - 2026-12-25

### Added
- **Spicy meals:** a Fire Burp cooks the items on the ground.
- **Sweet meals:** a Sugar Rush triples the speed for 20 seconds, followed by 10 seconds of Sugar Crash.
- **Spoiled meals:** an Explosive Indigestion gives more acid and Undigested Nuggets to open. Some hide a diamond.
- **Michelin stars:** varied, nourishing meals earn 1 to 3 stars, a chef's hat on the machine, up to 30% more yield and Gastronomic Crystals.
- **Netherite Teeth:** the machine recycles tools and armor, and even chews TNT.
- **With Orbital:** a Space Ration never causes indigestion and improves speed and yield.

### For modpacks
- Three tags decide the reactions: `spicy_foods`, `sugary_foods` and `spoiled_foods`.

## [orbital 0.3.0] - 2026-12-25

### Added
- **Orbital waste disposal:** send your waste into space in exchange for energy, a yield bonus or items. Too much pollution triggers Kessler Syndrome: the beam turns red and burning meteors fall around the base. An Orbital Debris Cleanup Net sent into orbit reduces the pollution.
- **Lost Parcels:** open them for unusual loot, such as Lunar Cheese or the Vintage Villager Satellite. Sometimes a pod also crashes near the base.
- **Atmospheric Fishing:** reverse the beam, with a button or a redstone signal, to catch bottled lightning during storms, pull in Phantoms at night and form Solidified Cloud Blocks, which cancel fall damage.
- **With Terrarium:** a filled Bio-Capsule comes back from orbit in a Cosmic version.
- **With Gastronomy:** food comes back from orbit as a Space Ration, with triple saturation.

### For modpacks
- Waste disposal and parcels are set by datapack (`data/<ns>/orbital_disposal/` and `data/<ns>/lost_parcels/`). The pollution threshold is in the configuration (`kesslerThreshold`, 100 by default). KubeJS is supported.

## [terrarium 0.3.0] - 2026-12-25

### Added
- **63 biomes** to build: 53 from the Overworld, 5 from the Nether and 5 from the End.
- **Biome catalog** in the machine's screen, with search, filters and the list of blocks to provide.
- **Animated construction:** once all the blocks are provided, the biome builds itself layer by layer. The blocks are returned when you remove it.
- **Bio-Capsule:** it captures any creature, bosses included, places it in the terrarium and takes it back. Inside, creatures are miniature, peaceful and invincible.
- **Discovery mode**, optional: a biome must first be scanned with the Biome Scanner.

### Changed
- The terrarium's blocks can no longer be broken while a creature is inside.

### For modpacks
- Biomes can be changed, added or disabled in `config/matterworks_terrarium/biomes/`. The `/matterworks_terrarium export_biomes` command copies the mod's own.
- Discovery mode is enabled with `requireBiomeDiscovery`. The health threshold to capture a boss and the forbidden creatures are also set in the configuration.

## [core 0.3.0] - 2026-12-25

### Added
- **Interactive 3D tutorials**, step by step, opened with the `[?]` button of the machines. You can turn around the scene and zoom. No other mod is needed.
- The screens of the three machines share the same style.

## [orbital 0.2.1] - 2026-12-25

### Added
- **Minecraft `26.1.2` and `26.2`:** the machine's screen and its 3D tutorial are available, as in `1.21.1`.

### Fixed
- **Minecraft `1.21.1`:** the texts of the screen no longer overlap.

## [gastronomy 0.2.1] - 2026-12-25

### Added
- **Minecraft `26.1.2` and `26.2`:** the machine's screen and its 3D tutorial are available, as in `1.21.1`.

### Fixed
- The assembled machine no longer shows up in purple and black.

## [terrarium 0.2.1] - 2026-12-25

### Added
- **Minecraft `26.1.2` and `26.2`:** the machine's screen, its 3D tutorial, the Bio-Capsule and the terrarium's new look are available, as in `1.21.1`.

### Fixed
- **Minecraft `1.21.1`:** the assembled controller has its real texture back.

## [orbital 0.2.0] - 2026-12-25

### Added
- **Minecraft `1.21.1`:** the machine has a screen, with energy, fuel, the state of the buoy and the progress of the flight. The `[?]` button opens a 3D tutorial.

## [gastronomy 0.2.0] - 2026-12-25

### Added
- **Minecraft `1.21.1`:** the machine has a screen, with the acid tank, the current digestion and the last five meals. The `[?]` button opens a 3D tutorial.

## [terrarium 0.2.0] - 2026-12-25

### Added
- **Minecraft `1.21.1`:** the reusable **Bio-Capsule** captures a creature and places it in an assembled terrarium.
- **Minecraft `1.21.1`:** the machine has a screen, with the catalysts, the harvest, the energy and the number of creatures. The `[?]` button opens a 3D tutorial.

### Changed
- **Minecraft `1.21.1`:** the assembled terrarium has a solid floor, continuous beams and a built-in controller.

## [core 0.2.0] - 2026-12-25

### Added
- **JEI:** machines can be viewed layer by layer, with the ▲/▼ arrows or the mouse wheel.

### Fixed
- **JEI:** long titles no longer run under the icon, and dimensions are in the right order.

## [orbital 0.1.4] - 2026-12-25

### Fixed
- **JEI:** the texts, the 3D preview and the output items no longer overlap.

## [gastronomy 0.1.5] - 2026-12-25

### Fixed
- The faces of the assembled machine no longer flicker, and the acid no longer goes through the glass.

## [core 0.1.2] - 2026-12-25

### Added
- **GuideME:** the mod has its manual, with a 3D scene. The book is in the creative tab.

## [orbital 0.1.3] - 2026-12-25

### Added
- **GuideME:** the manual's book is in the creative tab. Holding `G` on an item of the mod opens its page.

## [gastronomy 0.1.4] - 2026-12-25

### Added
- **GuideME:** the manual's book is in the creative tab. Holding `G` on an item of the mod opens its page.

## [terrarium 0.1.3] - 2026-12-25

### Added
- **GuideME:** the manual's book is in the creative tab. Holding `G` on an item of the mod opens its page.

## [orbital 0.1.2] - 2026-12-25

### Changed
- Starlight Dust and Orbital Alloy Scrap have their own textures.

## [gastronomy 0.1.2] - 2026-12-25

### Changed
- The Crystallizer Gland and the Gastric Acid Bucket have new, more detailed textures.

## [terrarium 0.1.2] - 2026-12-25

### Changed
- The Catalyst Input and the Harvest Bus have new, more detailed textures.

## [core 0.1.1] - 2026-12-25

### Fixed
- The mod's blocks and items show their own textures, instead of Minecraft's.

## [orbital 0.1.1] - 2026-12-25

### Fixed
- The mod's blocks and items show their own textures.
- **GuideME:** the space elevator page opens without an error.

## [gastronomy 0.1.1] - 2026-12-25

### Fixed
- The Stomach Core and the Mouth Hopper show their own textures.

## [terrarium 0.1.1] - 2026-12-25

### Fixed
- The Biosphere Controller shows its own textures.

## [terrarium 0.1.0] - 2026-12-25

First version, for Minecraft `1.21.1`, `26.1.2` and `26.2`.

### Added
- **The terrarium:** a glass enclosure from 5×5×5 to 13×13×13 that simulates an ecosystem and produces its resources. The larger it is, the faster it runs, up to 4 times.
- Three ecosystems: lush Overworld, Nether fortress and End void.
- Enclosed creatures do not despawn, escape or damage anything.
- Compatible with JEI, EMI (`1.21.1` only), GuideME, AE2 and Refined Storage.

### For modpacks
- Ecosystems are set by datapack (`data/matterworks_terrarium/ecosystems/`) or with KubeJS.

## [gastronomy 0.1.0] - 2026-12-25

First version, for Minecraft `1.21.1`, `26.1.2` and `26.2`.

### Added
- **The Digestive Plant:** a 3×3×3 machine that turns food into ores and Gastric Acid.
- The machine remembers the last five meals. Always the same one: Indigestion, 80% less speed. At least three different ones: Balanced Diet, 50% more yield.
- The pipes swell as food passes through and change color with the meal.
- Food from other mods is accepted.
- Compatible with JEI, EMI (`1.21.1` only), GuideME, AE2 and Refined Storage.

### For modpacks
- Conversions are set by datapack (`data/matterworks_gastronomy/nutrient_recipes/`) or with KubeJS.

## [orbital 0.1.0] - 2026-12-25

First version, for Minecraft `1.21.1`, `26.1.2` and `26.2`.

### Added
- **The space elevator:** a 5×5×3 base, linked by laser to a buoy placed at Y 200 or higher. A pod climbs into orbit and brings back resources.
- Four destinations: Low Orbit, High Orbit, Nether Corona and End Void.
- If the base or the buoy is broken during a flight, the mission stops without duplicating anything.
- Compatible with JEI, EMI (`1.21.1` only), GuideME, AE2 and Refined Storage.

### For modpacks
- Destinations are set by datapack (`data/matterworks_orbital/orbital_tiers/`), including for dimensions from other mods, or with KubeJS.

## [core 0.1.0] - 2026-12-25

First version, for Minecraft `1.21.1`, `26.1.2` and `26.2`. This mod is required by the other MatterWorks mods.

### Added
- **The Architect's Wrench and the Holo-Visor Goggles:** they show the missing blocks of a machine as ghosts, and help you place them.
- Machines assemble with an animation, then become a single large 3D model.
- **The Calibration Frame:** a 3×3×3 demonstration machine.
- Inputs and outputs are protected against duplication, with hoppers, pipes, AE2 and Refined Storage.
- Compatible with JEI, EMI (`1.21.1` only), GuideME, KubeJS and Curios.
