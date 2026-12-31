# MatterWorks Terrarium — Player Guide (Self-Building Biomes & Bio-Capsules)

**MatterWorks Terrarium** (`matterworks_terrarium` `0.5.0`) lets you simulate **any vanilla biome (63 Overworld, Nether and End biomes)** in a modular glass enclosure (`5×5×5` to `13×13×13`) that **automatically builds the mini-biome** as soon as you submit the required blocks!

---

## 1. Blocks & Items

| Element | Role |
| --- | --- |
| **Biosphere Controller** (`biosphere_controller`) | Heart of the Terrarium. Placed in the center of the lower front edge. Opens the biome catalog and the submission bench. |
| **Terrarium Frame** (`terrarium_frame`) | Forms the **full floor** and the **12 edges** of the hollow cube. |
| **Chrono Glass** (`chrono_glass`) | **Transparent connected** glass forming the **4 side walls** and the **ceiling**. |
| **Catalyst Input** (`catalyst_input`) | Placed to the **right** of the controller as you face the front (`-1, 0, 0`). Receives **FE energy**, the **blocks to submit** (through pipes/hoppers during the collection phase) and the **catalysts** during production. |
| **Harvest Bus** (`harvest_bus`) | Placed to the **left** of the controller as you face the front (`+1, 0, 0`). Exposes the harvested resources as **extraction only** (Hoppers, pipes, **AE2**, **Refined Storage**). |
| **Bio-Capsule** (`bio_capsule`) | Captures any living mob **or Boss** (Warden, Wither, Ender Dragon), inserts it into a built Terrarium and lets you **take it out again at any time** with an empty capsule. |
| **Biome Scanner** (`biome_scanner`) | Analyzes the biome you are in and unlocks it on your player profile (required if `requireBiomeDiscovery = true` in the config). |

> Additional `Catalyst Input` or `Harvest Bus` blocks can also be built into the floor (`y = 0`).

---

## 2. Modular Assembly (`5×5×5` to `13×13×13`)

1. Place the **Biosphere Controller** facing you.
2. *(Optional)* Use **Shift + Right-click (empty hand)** on the unformed controller to cycle through the target size (`5×5×5` to `13×13×13`).
3. **Right-click with the Architect's Wrench** (`matterworks_core:architect_wrench`) to project the ghost blocks (`Holo Visor` compatible).
4. **Leave the inside empty!** A block or chest left inside comes out in front of the controller when the biome starts building. Complete the frame, the floor and the buses, then close the sides + the roof with `Chrono Glass`. The controller detects the size and assembles the Terrarium (50 ticks).

### Speed Multiplier by Size

| Cube Size | Inner Volume | Speed Multiplier |
| --- | --- | --- |
| `5×5×5` | `3×3×3` (27 blocks) | **×1.00** |
| `7×7×7` | `5×5×5` (125 blocks) | **×1.75** |
| `9×9×9` | `7×7×7` (343 blocks) | **×2.50** |
| `11×11×11` | `9×9×9` (729 blocks) | **×3.25** |
| `13×13×13` | `11×11×11` (1331 blocks) | **×4.00** |

---

## 3. Choosing a Biome, Submitting Blocks & Auto-Construction

1. Open the **Biosphere Controller** GUI (right-click).
2. In the **Biome Catalog (left panel)**, filter by search or by dimension (`All / OW / N / End`) among the **63 vanilla biomes** (and modpack biomes). Hover over a biome to see its FE/t cost, required blocks and mob (harvests are listed in JEI, or EMI on 1.21.1), then click to select it. Every built-in biome requires its mob and one catalyst per cycle: without the mob, nothing is harvested.
3. **Submit the required blocks**:
   - Put the blocks in the **Submission slot** of the GUI,
   - OR click the **`[+]`** button to automatically submit the matching blocks from your inventory,
   - OR automate the delivery through pipes / hoppers into the **Catalyst Input**.
4. At **100 % submitted**, the Terrarium **automatically builds the mini-biome** layer by layer inside (real blocks adapted to the cube size, protected against mining).
5. **Changing or resetting (`Reset`):** cleanly removes the mini-biome (water/lava included, without flooding) and **refunds you exactly the submitted blocks**, along with the catalyst engaged in the current cycle.
6. **Harvest full:** when all 18 slots are full, or when the harvest of a finished cycle does not fit, the machine stops and **no longer uses energy**. It resumes as soon as there is room.

---

## 4. Inserting & Extracting Mobs and Bosses (`Bio-Capsule`)

- **Capture:** Right-click any mob or Boss with an **empty Bio-Capsule** (including the hitboxes of the Ender Dragon).
- **Insertion (once the biome is built):**
  - Right-click the `Chrono Glass`, the frame or the controller with the filled Bio-Capsule, **OR** put it in the **Bio-Capsule slot** of the GUI.
  - The Terrarium checks that the mob matches the selected biome.
  - Living mobs (Sheep, Enderman, Ghast, Warden, Axolotl, Guardian...) are **dynamically miniaturized** to fit in the cube, made **invincible** (zero drowning/suffocation/damage), **pacified** and prevented from griefing/teleporting.
  - The **Ender Dragon** (The End biome) switches to an **animated miniature diorama** (zero Boss Bar, zero collision bug) while keeping all of its NBT data. So does the **Wither**, in the **Soul Sand Valley**, instead of the Ghast: only one of them at a time. Both keep the game's real model, with its animations.
  - The **Warden** stays visible: it does not dig into the ground while enclosed. Once released, it behaves normally again.
- **Extraction:**
  - Right-click any Terrarium block with an **empty Bio-Capsule**, **OR** put an empty capsule in the Bio-Capsule slot of the GUI, **OR** click the **`[↑]`** button.
  - The mob immediately returns to its **real original size** in the capsule!
  - If the mob was carrying a rider, the rider stays in the world.
- **Loss prevention:** As long as a mob is inside, **no Terrarium block can be broken** (a message asks you to remove the mob with an empty Bio-Capsule; `Sneak + Creative` remains available for administration). Pistons cannot move the blocks of an assembled Terrarium either.
- **If the machine is dismantled anyway** (command, other mod): a living mob gets its size back and can be hurt again. A boss stays in the controller: right-click it with an empty Bio-Capsule to get it back.

---

## 5. Automation & Integrations

- **JEI** (EMI on 1.21.1 only): **Terrarium Biomes** tab with required blocks, mob, catalyst, FE/t and harvest chances. The 3D biome preview exists on 1.21.1 only; on 26.x it is an icon thumbnail.
- **Native 3D Ponder (`[?]`) & GuideME:** Interactive 5-step scene in the GUI and built-in 3D manual.
- **AE2 / Refined Storage:** Connect an **ME Import Bus / Storage Bus** (AE2) or **Importer / External Storage** (Refined Storage) to the **Harvest Bus** to extract the harvest, and an **ME Export Bus** + FE cable to the **Catalyst Input**.

---

## 6. What's New in Terrarium `0.4.0`: Tapping the Glass, Glitched Biomes & Inter-Mod Synergies

- **Tapping the Glass (`Chrono Glass`):** right-click (empty hand) a pane of an inhabited Terrarium to tease its occupant:
  - **Creeper** (only with a biome added by datapack, config or KubeJS): fuse hiss and a burst of firework particles, no explosion.
  - **Mini-Enderman:** teleports right up against the glass in front of you with a high-pitched scream.
  - **Mini-Warden:** fires a micro sonic boom that makes the glass vibrate.
  - **Ender Dragon:** growl and violet particles. **Wither**: cry and soul flames. **Other mobs:** small hop, hearts and notes.
- **Glitched Biomes (Hybridization):** inject an unstable catalyst (e.g. **Chorus Fruit** on Ocean / Nether / Cherry / End, or **Echo Shard** on Deep Dark / Lush Caves) by right-clicking the Controller / `Catalyst Input` or through the catalyst slots:
  - The mini-biome mutates visually (glitched surface/accents + colored aura) without ever affecting the 1:1 refund of your original blocks.
  - Speeds up the harvest (`×1.35` to `×1.50`) and adds exclusive anomaly drops, including the **Reality Shard** (`matterworks_terrarium:reality_shard`).
- **Orbital × Terrarium Synergy (Cosmic `Bio-Capsule`):** insert a **Bio-Capsule** back from orbit (`★ Cosmic Mutated`) → reduced gravity / stellar floating for living mobs, **rotating star halo** around Boss Dioramas, rare stellar drops (`starlight_dust` / `ender_pearl` / `reality_shard`), and the cosmic status is fully preserved if you take the mob out again!
- **Gastronomy × Terrarium Synergy (Gastric Acid → Bioluminescent / Toxic Mode):** pump **Gastric Acid** (`#c:gastric_acid`, by pipe, AE2/RS or bucket on `Catalyst Input`, `4,000 mB` tank) → neon green aura + bioluminescent particles, **+50 % harvest speed** and bonus bioluminescent/toxic drops (`50 mB`/cycle).
- **Animated Rendering & Textures (`0.4.1`):** from the moment of assembly, the flush exoskeleton comes to life (pulsing emerald energy conduits, rotating 3D holographic globe on the Controller, golden intake rings on `Catalyst Input`, scrolling cyan chevrons on `Harvest Bus`, sliding chrono reflections on `Chrono Glass`) and a **ceiling climate projector + standby biosphere hologram** light up the inside even before a biome is chosen.
