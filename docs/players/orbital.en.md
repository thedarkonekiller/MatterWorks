# MatterWorks Orbital — Player Guide (The Space Elevator)

**Mod ID:** `matterworks_orbital` (NeoForge `1.21.1` / `26.1.2` / `26.2` / `26.3`, requires `matterworks_core`)  
The **Space Elevator** automatically extracts space, planetary and dimensional resources by linking a 5×5×3 industrial base on the ground to an **Orbital Relay Buoy** placed at high altitude (`Y >= 200`).

---

## 1. Building the Multiblock Base (5×5×3)

### Required materials
- `1×` **Space Tether Controller** (`matterworks_orbital:tether_controller`)
- `54×` **Tether Reinforced Casing** (`matterworks_orbital:tether_casing`, or any `#matterworks_orbital:tether_casings` block)
- `1×` **Tether Energy Port (FE)** (`matterworks_orbital:energy_port`)
- `1×` **Tether Cargo Hatch** (`matterworks_orbital:cargo_hatch`)
- `1×` **Orbital Relay Buoy** (`matterworks_orbital:orbital_buoy`)

### Layer-by-layer structure
1. **Layer Y=0 (5×5 Base):** full 5×5 slab of Casing with the **Tether Energy Port (FE)** in the middle of one side and the **Tether Cargo Hatch** in the middle of the opposite side: facing the Controller, the Port is on your right and the Hatch on your left.
2. **Layer Y=1 (Launch bay):** 5×5 outer ring around an empty 3×3 central shaft, with the **Controller** centered on the front side.
3. **Layer Y=2 (Emitter ring):** 5×5 outer ring around the empty 3×3 central shaft.

> **Tip:** right-click the Controller with the **Architect's Wrench** (`matterworks_core:architect_wrench`) or wear the **Holo-Visor Goggles** to project the ghost blocks and use assisted placement (Y rotation `0°/90°/180°/270°` with *Shift + Right-click*).

Once complete, the base starts its **50-tick** assembly animation, then takes on its **unified 3D model**.

---

## 2. Placing the Orbital Buoy and the Laser Beam

1. Find the vertical column at the **exact center** of the 5×5×3 base (2 blocks behind the Controller).
2. Clear this column completely: **no block in between** may obstruct the beam. In the Nether, build the base **above the bedrock ceiling**: the beam cannot pass through it.
3. Place the **Orbital Relay Buoy** (`matterworks_orbital:orbital_buoy`) on this column at an altitude of **`Y >= 200`** (the higher it is, the richer the tiers you unlock, e.g. `Y >= 280` in the Overworld).
4. As soon as the link is established, the buoy lights up (`linked=true`) and a **vertical laser beam** connects the base to the buoy.

---

## 3. Launching Capsules and Collecting Resources

1. **Energy (FE):** connect your FE cables to the **Tether Energy Port (FE)** (`energy_port`).
2. **Inputs (Cargo Hatch `cargo_hatch`):**
   - **Orbital Cargo Capsules** (`matterworks_orbital:orbital_capsule`) — consumed on every successful flight.
   - **Tier catalyst** (e.g. Copper Ingot in Low Orbit, Amethyst Shard in High Orbit, Blaze Rod in the Nether, Eye of Ender in the End).
   - **Liquid fuel** (`#matterworks_orbital:orbital_fuels`, **Lava** by default, inserted by pipe, AE2/RS or by right-clicking the Cargo Hatch with a bucket).
3. **Flight cycle:** as soon as the resources are gathered, the buoy is linked and at least one output slot is empty, a visual **`SpacePodEntity`** pod takes off along the laser beam, disappears into orbit during the extraction, then comes back down to land in the bay and drops the extracted resources into the **9 output slots** of the Cargo Hatch.
4. **Automation:** connect **Hoppers**, **pipes**, **AE2** (Storage Bus / Import-Export Bus) or **Refined Storage** (External Storage / Importer / Exporter) directly to the Cargo Hatch.
   - Export buses automatically push capsules, catalysts and fuel into the inputs.
   - Import buses / hoppers only extract the resources produced in the outputs.

---

## 4. Default Tiers & Integrations

| Tier | Dimension | Min. altitude | FE energy | Fuel | Catalyst |
| --- | --- | --- | --- | --- | --- |
| **Low Orbit** | `minecraft:overworld` | `Y >= 200` | `50,000 FE` | `250 mB` | `1×` Copper Ingot |
| **High Orbit** | `minecraft:overworld` | `Y >= 280` | `180,000 FE` | `500 mB` | `2×` Amethyst Shard |
| **Nether Corona** | `minecraft:the_nether` | `Y >= 200` | `140,000 FE` | `500 mB` | `1×` Blaze Rod |
| **End Orbital Void** | `minecraft:the_end` | `Y >= 200` | `320,000 FE` | `1,000 mB` | `1×` Eye of Ender |

- **Graphical interface (GUI) & 3D Ponder:** right-click the **Space Tether Controller** to open the industrial GUI (Capsule / Catalyst slots, 3×3 output grid, FE & Fuel gauges, buoy status and flight progress). Click the **`[?]`** button in the top right corner to open the **interactive 3D tutorial (Ponder)** (free rotation with the mouse, zoom with the wheel, step by step).
- **JEI** (EMI on 1.21.1 only): open the **Orbital Tether Extraction** tab to see the structure, the costs (highly readable panel adjusted to long names) and the exact percentages of each drop by tier and dimension. The **Multiblock Assembly** tab (JEI) lets you inspect the 5×5×3 base layer by layer with the **▲/▼** arrows and the mouse wheel.
- **GuideME:** an interactive 3D manual (`matterworks_orbital:orbital_guide`) is available, in French and English, when GuideME is installed.
- **Anti-duplication safety:** if the buoy or a block of the base is broken mid-flight, the mission stops instantly, the visual pod is removed and the capsule/catalyst in transit is returned exactly once, without generating phantom loot.

---

## 5. What's New in Orbital `0.3.0`: Pollution, Lost Parcels, Atmospheric Fishing & Synergies

- **Orbital Pollution & Kessler Syndrome:** put at least 16 cobblestone (`#c:cobblestones`), 16 dirt (`#minecraft:dirt`) or 16 netherrack (or a waste item added by the modpack) in the **Catalyst** slot. Ejecting needs a linked Buoy and 2,000 FE, and brings back an **FE bonus**, a **yield bonus** on the next flight and random rewards. Once pollution reaches the threshold (default `100`), the beam turns red and triggers a **shower of flaming cobble meteorites** around the base! Send an **Orbital Debris Cleanup Net** (`matterworks_orbital:debris_net`) to clean up (`-60`) and collect rare debris.
- **Lost Parcels (*Comet Express*):** each successful flight has a chance to bring back a **Lost Space Parcel** (`matterworks_orbital:lost_parcel`) — right-click to unwrap unlikely rewards (anti-gravity **Lunar Cheese**, **Vintage Villager Satellite** with sonar/can be dismantled, rare debris). A stray **Drop Pod** can also crash near your base!
- **Atmospheric Fishing (Reversed Beam):** click the **`[↑/↓]`** button in the GUI (or apply a Redstone signal to the Controller) to reverse the beam polarity to violet. Fishing needs a linked Buoy, no flight in progress, a free output slot and 4,000 FE every 5 s (default).
  - **During thunderstorms:** captures **Bottled Lightning** (`matterworks_orbital:bottled_lightning`; right-click: lightning strikes where you aim, and you get the empty bottle back).
  - **Outside thunderstorms, when a Phantom is in range** (48 blocks horizontally by default): the beam captures one per cycle (2 to 4 membranes, 25 % chance of Starlight Dust).
  - **Otherwise (no thunder, no Phantom):** condenses 1 or 2 **Solidified Cloud Blocks** (`matterworks_orbital:solid_cloud`), with a 5 % chance of an extra Bottled Lightning. They make you bounce and cancel fall damage, unless you sneak (damage greatly reduced).
- **Inter-Mod Synergies:**
  - **Orbital × Terrarium:** in **Low Orbit**, place a filled **Bio-Capsule** (`matterworks_terrarium:bio_capsule`) in the Catalyst slot, instead of the Copper Ingot → it comes back **Mutated / Cosmic** (`CosmicMutated`) with a stellar aura and cosmic effects in the Terrarium!
  - **Orbital × Gastronomy:** in **Low Orbit**, place any edible dish in the Catalyst slot, instead of the Copper Ingot (one per flight) → it comes back as a **Freeze-Dried Space Ration** (`matterworks_orbital:space_ration`, ×3 saturation and immune to indigestion in `DietMemory`).
