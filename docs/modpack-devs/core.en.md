# MatterWorks Core — Modpack Dev & Integration Guide

**Mod ID:** `matterworks_core`  
**Target:** NeoForge `1.21.1` (`21.1.268`), `26.1.2` (`26.1.2.130`), `26.2` (`26.2.0.95`), `26.3` (`26.3.0.119`) — Root package `com.thedarkonekiller.matterworks.core`

---

## 1. Exposed Tags (Datapack)

### Block Tags (`data/matterworks_core/tags/block/`)
| Tag | Default values | Usage |
| --- | --- | --- |
| `#matterworks_core:multiblock_casings` | `matterworks_core:industrial_casing` | Valid structure blocks in patterns using `CoreTags.Blocks.MULTIBLOCK_CASINGS` (also accepted for assisted placement and shown in rotation in JEI/EMI). |
| `#matterworks_core:multiblock_io_ports` | `matterworks_core:multiblock_io_port` | Declared, but not used by the current patterns. |

### Item Tags (`data/matterworks_core/tags/item/` & `data/curios/tags/item/`)
| Tag | Default values | Usage |
| --- | --- | --- |
| `#matterworks_core:architect_wrenches` | `matterworks_core:architect_wrench` | Tools recognised for already-enabled ghosts and assisted placement (turning a projection on still requires the Architect's Wrench). |
| `#matterworks_core:holo_visors` | `matterworks_core:holo_visor` | Headgear (helmet or Curios) enabling hands-free vision. |
| `#curios:head` | `matterworks_core:holo_visor` | Automatic compatibility with the Curios Head slot. |

`data/matterworks_core/curios/entities/holo_visor.json` gives the Curios `head` slot to players. To remove it, override this file in a datapack with `"slots": []`.

---

## 2. JSON Datapack Recipes (Minecraft 1.21.1)

The native recipes are located in `data/matterworks_core/recipe/`:
- `architect_wrench.json`
- `holo_visor.json`
- `industrial_casing.json`
- `multiblock_io_port.json`
- `calibration_controller.json`

Example Datapack override in the 1.21.1 format (`data/matterworks_core/recipe/industrial_casing.json`). On 26.x, an ingredient is written `"#c:ingots/steel"` or `"minecraft:polished_deepslate"`, without a `tag` / `item` object:
```json
{
  "type": "minecraft:crafting_shaped",
  "pattern": ["ISI", "S S", "ISI"],
  "key": {
    "I": { "tag": "c:ingots/steel" },
    "S": { "item": "minecraft:polished_deepslate" }
  },
  "result": {
    "id": "matterworks_core:industrial_casing",
    "count": 4
  }
}
```

---

## 3. KubeJS Integration (`IKubeJsCompat`)

When **KubeJS** is loaded, `CompatManager` enables `KubeJsCompatModule` (`@OptionalCompat(modId = "kubejs")`).  
Scripts can add, replace or remove an entry in `MultiblockPatternRegistry` (the list shown by JEI and EMI) through the `IKubeJsCompat` facade. This does not change the structure required by existing machines and does not create a new machine:

```js
// Conceptual example in server_scripts/matterworks_patterns.js
const CompatManager = Java.loadClass('com.thedarkonekiller.matterworks.core.compat.CompatManager');
const IKubeJsCompat = Java.loadClass('com.thedarkonekiller.matterworks.core.compat.IKubeJsCompat');

CompatManager.getModule('kubejs', IKubeJsCompat).ifPresent(kube => {
    kube.registerScriptPattern(
        'modpack:custom_calibration_frame',
        'Custom Calibration Frame',
        [
            ['###', '#P#', '###'], // Y=0
            ['#C#', '# #', '###'], // Y=1
            ['###', '###', '###']  // Y=2
        ],
        {
            '#': '#matterworks_core:multiblock_casings',
            'P': 'matterworks_core:multiblock_io_port',
            'C': 'matterworks_core:calibration_controller'
        },
        ['P']
    );
});
```

---

## 4. Java API for Satellite Modules & Addons

### Defining a Multiblock
- Build a `MultiblockPattern` with `MultiblockPattern.builder(id)` (ASCII layers with increasing Y, `BlockMatcher.ofBlock(...)` / `ofTag(...)`, `.ioPort(char)`, `.formedModel(id)`). The identifier is a `ResourceLocation` on 1.21.1, an `Identifier` on 26.x.
- Register it with `MultiblockPatternRegistry.register(pattern)`: it then appears in **JEI** and, on 1.21.1, in **EMI**. GuideME pages are written by hand.
- Extend `AbstractMultiblockControllerBlock` and `AbstractMultiblockControllerBE`:
  - Automatic server validation every **40 ticks** (`VALIDATION_INTERVAL_TICKS`).
  - Y rotation (`0/90/180/270°`) handled natively by `MultiblockRotation`.
  - **50-tick** assembly animation (`ASSEMBLY_DURATION_TICKS`) + unified 3D model through `MultiblockControllerBER`.

### Anti-Duplication Safety (`AntiDupeTransactionGuard`)
- Never expose a raw `ItemStackHandler` / `FluidTank` / `EnergyStorage` directly to NeoForge capabilities.
- Always go through `getGuardedItemHandler`, `getGuardedFluidHandler`, `getGuardedEnergyStorage` or the atomic helpers:
  - `AntiDupeTransactionGuard.atomicItemTransfer(...)`
  - `AntiDupeTransactionGuard.atomicFluidTransfer(...)`
  - `AntiDupeTransactionGuard.atomicEnergyTransfer(...)`
  - Parameters: `IItemHandler`, `IFluidHandler`, `IEnergyStorage` from 1.21.1 to 26.2; `ResourceHandler<ItemResource>`, `ResourceHandler<FluidResource>`, `EnergyHandler` on every 26.x. NeoForge removed the former in 26.3.
- On 26.x, for a block with a `BlockEntity`, extend `PlatformEntityBlock` (`core.platform`) instead of `BaseEntityBlock` to share the same code with 26.3, where `codec()` no longer exists.
- When a member block or the controller is actually removed from the world (player, explosion, command), `disassembleSafely()` locks I/O with `beginDismantle()`, invalidates capabilities (AE2 / Refined Storage neighbors included) and drops the contents only once (`DismantleToken.claimDropsOnce()`, when the controller is broken). A break refused by a protection mod therefore leaves the machine untouched.
- A member block extends `MultiblockPartBlock`, or calls `MultiblockStructureTracker.onMemberRemoved(level, pos)` when removed (`onRemove` on 1.21.1, `affectNeighborsAfterRemoval` or `preRemoveSideEffects` on 26.x). Otherwise the machine only closes at the next validation.
- A packet that controls a machine goes through `MachineAccess.mayControl(player, pos, screenOpen)`: distance, loaded chunk, spectator mode and protected areas.

---

## 5. Optional Compatibility Modules (`@OptionalCompat`)

| Target mod | Mod ID | SPI interface | Conditional behavior |
| --- | --- | --- | --- |
| **JEI** | `jei` | `IJeiMultiblockCompat` | `@JeiPlugin` with a 3D `multiblock_assembly` category + BOM. |
| **EMI** | `emi` | `IEmiMultiblockCompat` | `@EmiEntrypoint` with an interactive 3D multiblock tab (rotation + Y-slice). |
| **GuideME** | `guideme` | `IGuideMeCompat` | In-game manual; `buildSceneDescriptor` method available (not used by the suite's mods). |
| **KubeJS** | `kubejs` | `IKubeJsCompat` | Registration/removal of patterns by scripts. |
| **AE2** | `ae2` | `IAe2Compat` | Immediate invalidation of neighboring ME buses on dismantling. |
| **Refined Storage** | `refinedstorage` | `IRefinedStorageCompat` | Immediate invalidation of neighboring External Storage/Importers. |
| **Curios** | `curios` | `ICuriosCompat` | Detection of `holo_visor` through `CuriosApi.getCuriosInventory`. |
