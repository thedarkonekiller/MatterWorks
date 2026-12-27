# MatterWorks Core — Modpack Dev & Integration Guide

**Mod ID:** `matterworks_core`  
**Target:** NeoForge `1.21.1` (`21.1.268`), `26.1.2` (`26.1.2.130`), `26.2` (`26.2.0.95`) — Root package `com.thedarkonekiller.matterworks.core`

---

## 1. Exposed Tags (Datapack)

### Block Tags (`data/matterworks_core/tags/block/`)
| Tag | Default values | Usage |
| --- | --- | --- |
| `#matterworks_core:multiblock_casings` | `matterworks_core:industrial_casing` | Valid structure blocks in patterns using `CoreTags.Blocks.MULTIBLOCK_CASINGS` (also accepted for assisted placement and shown in rotation in JEI/EMI). |
| `#matterworks_core:multiblock_io_ports` | `matterworks_core:multiblock_io_port` | Multiblock I/O proxy buses. |

### Item Tags (`data/matterworks_core/tags/item/` & `data/curios/tags/item/`)
| Tag | Default values | Usage |
| --- | --- | --- |
| `#matterworks_core:architect_wrenches` | `matterworks_core:architect_wrench` | Tools enabling the ghost projection and assisted placement. |
| `#matterworks_core:holo_visors` | `matterworks_core:holo_visor` | Headgear (helmet or Curios) enabling hands-free vision. |
| `#curios:head` | `matterworks_core:holo_visor` | Automatic compatibility with the Curios Head slot. |

---

## 2. JSON Datapack Recipes (Minecraft 1.21.1)

The native recipes are located in `data/matterworks_core/recipe/`:
- `architect_wrench.json`
- `holo_visor.json`
- `industrial_casing.json`
- `multiblock_io_port.json`
- `calibration_controller.json`

Example Datapack override (`data/matterworks_core/recipe/industrial_casing.json`):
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
Modpack creators can register or override a multiblock pattern in `MultiblockPatternRegistry` through the `IKubeJsCompat` facade:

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
- Build a `MultiblockPattern` with `MultiblockPattern.builder(ResourceLocation)` (ASCII layers with increasing Y, `BlockMatcher.ofBlock(...)` / `ofTag(...)`, `.ioPort(char)`, `.formedModel(ResourceLocation)`).
- Register it with `MultiblockPatternRegistry.register(pattern)`: it then appears automatically in **JEI**, **EMI (3D tab)** and **GuideME**.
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
- When any member block (intercepted in `EventPriority.HIGHEST` by `MultiblockStructureTracker`) or the controller (`onRemove`) is broken, `beginDismantle()` locks the non-reentrant mutex, increments the epoch, calls `level.invalidateCapabilities(...)` (AE2/Refined Storage neighbors included), and guarantees a single drop through `DismantleToken.claimDropsOnce()`.

---

## 5. Optional Compatibility Modules (`@OptionalCompat`)

| Target mod | Mod ID | SPI interface | Conditional behavior |
| --- | --- | --- | --- |
| **JEI** | `jei` | `IJeiMultiblockCompat` | `@JeiPlugin` with a 3D `multiblock_assembly` category + BOM. |
| **EMI** | `emi` | `IEmiMultiblockCompat` | `@EmiEntrypoint` with an interactive 3D multiblock tab (rotation + Y-slice). |
| **GuideME** | `guideme` | `IGuideMeCompat` | Export of `GuideSceneDescriptor` for in-game 3D scenes. |
| **KubeJS** | `kubejs` | `IKubeJsCompat` | Registration/removal of patterns by scripts. |
| **AE2** | `ae2` | `IAe2Compat` | Immediate invalidation of neighboring ME buses on dismantling. |
| **Refined Storage** | `refinedstorage` | `IRefinedStorageCompat` | Immediate invalidation of neighboring External Storage/Importers. |
| **Curios** | `curios` | `ICuriosCompat` | Detection of `holo_visor` through `CuriosApi.getCuriosInventory`. |
