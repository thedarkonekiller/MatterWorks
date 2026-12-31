# MatterWorks Gastronomy — Player Guide (The Digestive Plant)

**MatterWorks Gastronomy** (`matterworks_gastronomy`) — available on **`1.21.1`**, **`26.1.2`**, **`26.2`** and **`26.3`** — introduces **The Digestive Plant**, a **3×3×3** bio-industrial multiblock built on the `matterworks_core` engine that digests any food into **crystallized ores** and **Gastric Acid (`GastricAcid`)** fluid.

---

## 1. Digestive Plant Blocks

| Block | ID | Role |
| --- | --- | --- |
| **Stomach Core** | `matterworks_gastronomy:stomach_core` | 3×3×3 controller (automatic validation every 40 ticks, 50-tick animation, opens the GUI on right-click). |
| **Mouth Hopper** | `matterworks_gastronomy:mouth_hopper` | Food input bus (right-click, items dropped on top, hoppers, pipes, AE2, Refined Storage). |
| **Peristaltic Pipe** | `matterworks_gastronomy:peristaltic_pipe` | Animated translucent duct that **swells in a peristaltic wave** and **changes color** with the nutrient in transit. |
| **Crystallizer Gland** | `matterworks_gastronomy:crystallizer_gland` | Output bus for crystallized ores (items) and the **Gastric Acid** fluid (`GastricAcid`, bucket / pipes / AE2 / RS). |

---

## 2. 3×3×3 Assembly

Required materials (**27 blocks**):
- **1×** `StomachCoreBlock` (`C`)
- **1×** `MouthHopperBlock` (`M`)
- **1×** `CrystallizerGlandBlock` (`G`)
- **24×** `PeristalticPipeBlock` (`P`)

### Layer plan (top view, front side facing up)

| Layer Y = -1 (Base) | Layer Y = 0 (Middle) | Layer Y = +1 (Top) |
| --- | --- | --- |
| `P G P` | `P C P` | `P P P` |
| `P P P` | `P P P` | `P M P` |
| `P P P` | `P P P` | `P P P` |

1. Place the **Stomach Core** (`C`), then right-click it with the **Architect's Wrench** (`matterworks_core:architect_wrench`) to show the **Ghost Blocks**.
2. Shift + Right-click with the wrench rotates the pattern (0° / 90° / 180° / 270°).
3. Once the 27 blocks are placed, the **50-tick** assembly animation starts automatically and merges the structure into a **J-shaped anatomical 3D stomach** (domed fundus, greater/lesser curvature, pyloric sphincter, duodenum connected to the gland, gastric acid glass window, pulsing esophagus and **articulated 3D mouth with animated jaws & tongue**).

---

## 3. Operation & Universal Compatibility

The Digestive Plant directly reads the **native Data Components (`minecraft:food`)** of each food:
- **Nutrition** (hunger points) and **Saturation** are read automatically for vanilla food and all cooking mods (**Farmer's Delight**, **Pam's HarvestCraft**, **Croptopia**, etc.) without manual configuration.
- Throw food onto the **Mouth Hopper** or connect a hopper / AE2 bus / Refined Storage.
- Collect the ores and the **Gastric Acid** (`GastricAcid`, 16,000 mB) from the **Crystallizer Gland** (empty-hand right-click for the ores, empty bucket for the acid, or automatic extraction by pipes / AE2 / RS).
- **Empty the acid regularly:** a meal only finishes if all of its acid fits in the tank. Otherwise the machine stops, the screen shows "Tank full" and the meal waits. It starts again as soon as there is enough room. Nothing is lost.
- **The meal's container is returned:** a stew's bowl or a honey bottle comes out of the gland with the ores.

---

## 4. Memory of the Last 5 Dishes: Balanced Diet vs Indigestion

The Stomach Core remembers the **last 5 dishes eaten**:

| Metabolic state | Condition | Effect | Visual cue |
| --- | --- | --- | --- |
| **Normal** | 1 to 2 distinct dishes without repetition | Speed `100 %` · Yield `100 %` | Standard digestive bubbles |
| **Balanced Diet** | Alternating at least **3 different dishes** without consecutive repetition | **+50 % yield** (ores + `GastricAcid`) | Emerald particles + bright peristaltic wave |
| **Indigestion** | Consecutive repetition of the same dish (or ≥ 3 times the same dish out of 5) | **-80 % speed** (5× slower) | **Green particles** + slow acid-green spasms in the pipes |

> **Automation tip:** Cycle through at least 3 varied dishes (e.g. Steak, Bread, Cooked Salmon) with a sequential dispenser, AE2 or Refined Storage to keep **+50 % yield** at all times.

---

## 5. Graphical Interface (GUI) & 3D Ponder

- Right-click (empty hand) the **Stomach Core** to open the **industrial GUI**: 3 food input slots, 3×3 ore output grid, **Gastric Acid** gauge, digestion bar colored by nutrient and visual indicator of the **last 5 meals** (`Normal` / `Balanced +50%` / `Indigestion -80%`).
- Click the **`[?]`** button in the top right corner of the GUI to start the **interactive 3D tutorial (Ponder)**, which shows the 3×3×3 structure layer by layer, the peristaltic flow and the food variety mechanic.

---

## 6. Anti-Duplication Safety

If a block of the structure is broken during digestion, `AntiDupeTransactionGuard` immediately locks all I/O buses (`MouthHopper` and `CrystallizerGland`) and invalidates the hopper / AE2 / Refined Storage caches before any drop.

> **Warning:** breaking the **Stomach Core** returns all items, but **the acid in the tank is lost**. Empty it first.

---

## 7. What's New in Gastronomy `0.3.0`: Digestive Reactions, Michelin Stars, Netherite Teeth & Orbital Synergy

- **3 Digestive Reactions:**
  - **Spicy / Hot (`#matterworks_gastronomy:spicy_foods`: Blaze Powder, Magma Cream, Fire Charge, modded chili peppers) → *Fire Burp*:** spits flames that **instantly cook the items on the ground** (`RecipeType.SMELTING`) and set every living being around the reactor on fire for 3 s, players included (sneak to avoid it).
  - **Sugar Overdose (`#matterworks_gastronomy:sugary_foods`: Cake, Honey, Cookie, Pie, Sugar) → *Sugar Rush + Sugar Crash*:** after 3 sweet doses (or 1 Cake / Honey), the reactor vibrates in 3D and runs at **×3 speed** for 20 s, then suffers a **Sugar Crash** for 10 s (pause + `Zzz` snoring).
  - **Spoiled Food (`#matterworks_gastronomy:spoiled_foods`: Pufferfish, Rotten Flesh, Spider Eye, Fermented Spider Eye, Poisonous Potato) → *Explosive Indigestion*:** green geyser of gastric acid (`+150 mB`) and regurgitation of **Undigested Nuggets** (`matterworks_gastronomy:undigested_nugget`, right-click to break them and try to find a diamond swallowed by mistake!).
- **Michelin Star System (1 to 3 ★):** keeping 3 to 5 varied, highly nutritious dishes in `DietMemory` makes a **3D chef's hat** + **1 to 3 golden orbiting stars** appear above the reactor, granting a **Saturation aura** (and Regeneration at 3 ★) to nearby players. Yield +15 points at 2 ★ and +30 points at 3 ★, with a chance of a **Gastronomic Crystal** (`matterworks_gastronomy:gastronomic_crystal`, 15 % at 2 ★, 45 % at 3 ★).
- **“Netherite Teeth” Upgrade (*Industrial Pica*):** apply `matterworks_gastronomy:netherite_teeth` (right-click on the Stomach Core or the Mouth Hopper) to chew:
  - **Tools & armor** → recycled into materials (ingots, nuggets, diamonds, netherite scrap, cobblestone or leather, depending on the piece and its durability) + `200 mB` of Gastric Acid. A piece with no recognised material (wood, bow, fishing rod, a tool from another mod with an unknown name) only gives the acid.
  - **TNT** → `+1,000 mB` of Gastric Acid + 1 to 2 **Gastronomic Crystals** + 2 to 4 gunpowder + a non-destructive **Kinetic Burp** that launches living beings up to 12 blocks away! (The upgrade is atomically returned if you break the Stomach Core.)
- **Orbital × Gastronomy Synergy:** **Freeze-Dried Space Rations** (`matterworks_orbital:space_ration`) are **immune to indigestion** in `DietMemory`, always count as a distinct gastronomic dish toward the 3 ★ Michelin and give **×1.4 speed** + **+25 % yield**.
