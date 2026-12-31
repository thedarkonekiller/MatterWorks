# MatterWorks Core — Player Guide

**Mod ID:** `matterworks_core` (NeoForge `1.21.1`, `26.1.2`, `26.2`, `26.3`)  
Common kernel of the **MatterWorks** suite (*Orbital*, *Gastronomy*, *Terrarium*). It provides the 3D multiblock assembly engine, assisted holographic projection and anti-duplication protection for input/output buses.

---

## 1. Guided Building Tools

### Architect's Wrench (`matterworks_core:architect_wrench`)
- **Hold in hand (main or off hand):** shows the ghost blocks of unformed controllers within 32 blocks whose projection you turned on with a right-click.
- **Right-click a controller:** turns the ghost projection on or off, or starts the assembly immediately if all blocks are already in place.
- **Shift + Right-click a controller:** rotates the projection around the **Y** axis (`0°`, `90°`, `180°`, `270°`).
- **Right-click while aiming at a ghost block:** triggers **secure assisted placement** (consumes the matching block from your inventory, server-side).

### Holo-Visor Goggles (`matterworks_core:holo_visor`)
- Can be worn in the vanilla **Helmet** slot **or** in the **Head (`head`) slot from Curios**, which `Core` gives to players when Curios is installed. **Shift-click** puts them in the helmet slot: drag them by hand into the Curios slot.
- Automatically enables **hands-free** ghost block vision within a 32-block radius.
- Allows assisted placement by right-clicking while holding your building blocks or other tools.

### Ghost Block Color Codes
- **Translucent cyan:** missing block to place.
- **Bright cyan/green outline:** ghost block currently targeted by the crosshair (ready for assisted placement).
- **Pulsing red box:** wrong block or obstruction preventing the assembly.

---

## 2. How Multiblocks Work

All MatterWorks multiblocks follow a three-stage life cycle:
1. **`UNFORMED`:** place the controller and follow the ghost projection. The server automatically checks the structure every **40 ticks** (2 seconds), whatever the horizontal Y rotation (`0°/90°/180°/270°`).
2. **`ASSEMBLING` (50 ticks / 2.5 s):** a wave of energy particles sweeps the structure from bottom to top with mechanical sound effects during the holographic materialization. The I/O buses stay locked during this phase.
3. **`FORMED`:** the machine enables its I/O ports (items, fluids or FE energy, depending on the machine) and takes on its **unified 3D model**. Exception: the Terrarium keeps its frame and glass visible.

> **Safety:** when a player breaks a block of the structure, the I/O ports are locked immediately. Contents only drop when the controller is broken, and only once. If a structure block is destroyed some other way (an explosion, for example), the machine disassembles within 2 seconds.

---

## 3. Reference Multiblock: Calibration Frame (3×3×3)

Required materials:
- `1×` **Calibration Frame Controller** (`matterworks_core:calibration_controller`)
- `1×` **Multiblock I/O Port** (`matterworks_core:multiblock_io_port`)
- `24×` **Industrial Casing** (`matterworks_core:industrial_casing`, or any block from the `#matterworks_core:multiblock_casings` tag)

Structure by layer (from bottom to top):
- **Layer Y=0 (Base):** 3×3 ring of Industrial Casings with the **I/O Port** in the center.
- **Layer Y=1 (Middle):** hollow ring (air in the center) with the **Controller** in the middle of the front side.
- **Layer Y=2 (Roof):** full 3×3 slab of Industrial Casings.

---

## 4. Optional Integrations (JEI, EMI, Curios, GuideME)

- **EMI (Minecraft 1.21.1 only):** dedicated **Multiblock 3D Assembly** tab (`matterworks_core:multiblock_assembly`) with an interactive 3D preview — *Left-click* to rotate (+45°), *Right-click* to inspect layer by layer (Y-slice).
- **JEI:** **Multiblock Assembly** category (`matterworks_core:multiblock_assembly`) with a rotating preview (on 26.x the preview is built from block icons), full assembled view by default, **▲/▼** arrows and mouse wheel to inspect each layer individually (`ALL` / `Layer X/Y`), clickable badge to return to the full view, adjusted title with a full tooltip and bill of materials (BOM).
- **Curios:** the `holo_visor` goggles are automatically recognized in the `head` slot, opened by `Core`.
- **AE2 & Refined Storage:** connect your Storage Bus / External Storage / Import-Export Bus directly to the `multiblock_io_port`.
