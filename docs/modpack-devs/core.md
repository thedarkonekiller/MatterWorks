# MatterWorks Core — Guide Modpack Devs & Intégrations

**Mod ID :** `matterworks_core`  
**Cible :** NeoForge `1.21.1` (`21.1.268`), `26.1.2` (`26.1.2.130`), `26.2` (`26.2.0.95`) — Package racine `com.thedarkonekiller.matterworks.core`

---

## 1. Tags Exposés (Datapack)

### Tags de Blocs (`data/matterworks_core/tags/block/`)
| Tag | Valeurs par défaut | Usage |
| --- | --- | --- |
| `#matterworks_core:multiblock_casings` | `matterworks_core:industrial_casing` | Blocs de structure valides dans les motifs utilisant `CoreTags.Blocks.MULTIBLOCK_CASINGS` (acceptés aussi pour la pose assistée et affichés en rotation dans JEI/EMI). |
| `#matterworks_core:multiblock_io_ports` | `matterworks_core:multiblock_io_port` | Bus proxy I/O multiblocs. |

### Tags d'Items (`data/matterworks_core/tags/item/` & `data/curios/tags/item/`)
| Tag | Valeurs par défaut | Usage |
| --- | --- | --- |
| `#matterworks_core:architect_wrenches` | `matterworks_core:architect_wrench` | Outils activant la projection fantôme et la pose assistée. |
| `#matterworks_core:holo_visors` | `matterworks_core:holo_visor` | Équipements de tête (casque ou Curios) activant la vision mains libres. |
| `#curios:head` | `matterworks_core:holo_visor` | Compatibilité automatique avec l'emplacement Tête de Curios. |

---

## 2. Recettes Datapack JSON (Minecraft 1.21.1)

Les recettes natives se trouvent dans `data/matterworks_core/recipe/` :
- `architect_wrench.json`
- `holo_visor.json`
- `industrial_casing.json`
- `multiblock_io_port.json`
- `calibration_controller.json`

Exemple de surcharge Datapack (`data/matterworks_core/recipe/industrial_casing.json`) :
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

## 3. Intégration KubeJS (`IKubeJsCompat`)

Lorsque **KubeJS** est chargé, `CompatManager` active `KubeJsCompatModule` (`@OptionalCompat(modId = "kubejs")`).  
Les créateurs de modpacks peuvent enregistrer ou surcharger un motif multibloc dans `MultiblockPatternRegistry` via la façade `IKubeJsCompat` :

```js
// Exemple conceptuel dans server_scripts/matterworks_patterns.js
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

## 4. API Java pour Modules Satellites & Addons

### Définition d'un Multibloc
- Construisez un `MultiblockPattern` avec `MultiblockPattern.builder(ResourceLocation)` (couches ASCII Y croissant, `BlockMatcher.ofBlock(...)` / `ofTag(...)`, `.ioPort(char)`, `.formedModel(ResourceLocation)`).
- Enregistrez-le dans `MultiblockPatternRegistry.register(pattern)` : il apparaît alors automatiquement dans **JEI**, **EMI (onglet 3D)** et **GuideME**.
- Étendez `AbstractMultiblockControllerBlock` et `AbstractMultiblockControllerBE` :
  - Validation serveur automatique toutes les **40 ticks** (`VALIDATION_INTERVAL_TICKS`).
  - Rotation Y (`0/90/180/270°`) gérée nativement par `MultiblockRotation`.
  - Animation d'assemblage **50 ticks** (`ASSEMBLY_DURATION_TICKS`) + modèle 3D unifié via `MultiblockControllerBER`.

### Sécurité Anti-Duplication (`AntiDupeTransactionGuard`)
- Ne jamais exposer un `ItemStackHandler` / `FluidTank` / `EnergyStorage` brut directement aux capabilities NeoForge.
- Passez toujours par `getGuardedItemHandler`, `getGuardedFluidHandler`, `getGuardedEnergyStorage` ou les helpers atomiques :
  - `AntiDupeTransactionGuard.atomicItemTransfer(...)`
  - `AntiDupeTransactionGuard.atomicFluidTransfer(...)`
  - `AntiDupeTransactionGuard.atomicEnergyTransfer(...)`
- Lors de la casse de n'importe quel bloc membre (interceptée en `EventPriority.HIGHEST` par `MultiblockStructureTracker`) ou du contrôleur (`onRemove`), `beginDismantle()` verrouille le mutex non-réentrant, incrémente l'époque, appelle `level.invalidateCapabilities(...)` (y compris les voisins AE2/Refined Storage), et garantit un drop unique via `DismantleToken.claimDropsOnce()`.

---

## 5. Modules de Compatibilité Optionnels (`@OptionalCompat`)

| Mod cible | Mod ID | Interface SPI | Comportement conditionnel |
| --- | --- | --- | --- |
| **JEI** | `jei` | `IJeiMultiblockCompat` | `@JeiPlugin` avec catégorie `multiblock_assembly` 3D + BOM. |
| **EMI** | `emi` | `IEmiMultiblockCompat` | `@EmiEntrypoint` avec onglet multibloc 3D interactif (rotation + Y-slice). |
| **GuideME** | `guideme` | `IGuideMeCompat` | Export des `GuideSceneDescriptor` pour scènes 3D en jeu. |
| **KubeJS** | `kubejs` | `IKubeJsCompat` | Enregistrement/suppression de motifs par scripts. |
| **AE2** | `ae2` | `IAe2Compat` | Invalidation immédiate des bus ME voisins au démontage. |
| **Refined Storage** | `refinedstorage` | `IRefinedStorageCompat` | Invalidation immédiate des External Storage/Importers voisins. |
| **Curios** | `curios` | `ICuriosCompat` | Détection de `holo_visor` via `CuriosApi.getCuriosInventory`. |
