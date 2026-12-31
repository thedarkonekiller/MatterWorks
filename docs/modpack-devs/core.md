# MatterWorks Core — Guide Modpack Devs & Intégrations

**Mod ID :** `matterworks_core`  
**Cible :** NeoForge `1.21.1` (`21.1.268`), `26.1.2` (`26.1.2.130`), `26.2` (`26.2.0.95`), `26.3` (`26.3.0.119`) — Package racine `com.thedarkonekiller.matterworks.core`

---

## 1. Tags Exposés (Datapack)

### Tags de Blocs (`data/matterworks_core/tags/block/`)
| Tag | Valeurs par défaut | Usage |
| --- | --- | --- |
| `#matterworks_core:multiblock_casings` | `matterworks_core:industrial_casing` | Blocs de structure valides dans les motifs utilisant `CoreTags.Blocks.MULTIBLOCK_CASINGS` (acceptés aussi pour la pose assistée et affichés en rotation dans JEI/EMI). |
| `#matterworks_core:multiblock_io_ports` | `matterworks_core:multiblock_io_port` | Déclaré, mais non utilisé par les motifs actuels. |

### Tags d'Items (`data/matterworks_core/tags/item/` & `data/curios/tags/item/`)
| Tag | Valeurs par défaut | Usage |
| --- | --- | --- |
| `#matterworks_core:architect_wrenches` | `matterworks_core:architect_wrench` | Outils reconnus pour les fantômes déjà activés et la pose assistée (l'activation reste réservée à la Clé d'Architecte). |
| `#matterworks_core:holo_visors` | `matterworks_core:holo_visor` | Équipements de tête (casque ou Curios) activant la vision mains libres. |
| `#curios:head` | `matterworks_core:holo_visor` | Compatibilité automatique avec l'emplacement Tête de Curios. |

`data/matterworks_core/curios/entities/holo_visor.json` donne l'emplacement `head` de Curios au joueur. Pour le retirer, remplacez ce fichier dans un datapack avec `"slots": []`.

---

## 2. Recettes Datapack JSON (Minecraft 1.21.1)

Les recettes natives se trouvent dans `data/matterworks_core/recipe/` :
- `architect_wrench.json`
- `holo_visor.json`
- `industrial_casing.json`
- `multiblock_io_port.json`
- `calibration_controller.json`

Exemple de surcharge Datapack au format 1.21.1 (`data/matterworks_core/recipe/industrial_casing.json`). En 26.x, un ingrédient s'écrit `"#c:ingots/steel"` ou `"minecraft:polished_deepslate"`, sans objet `tag` / `item` :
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
Les scripts peuvent ajouter, remplacer ou retirer une entrée de `MultiblockPatternRegistry` (la liste affichée par JEI et EMI) via la façade `IKubeJsCompat`. Cela ne change pas la structure exigée par les machines existantes et ne crée pas de nouvelle machine :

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
- Construisez un `MultiblockPattern` avec `MultiblockPattern.builder(id)` (couches ASCII Y croissant, `BlockMatcher.ofBlock(...)` / `ofTag(...)`, `.ioPort(char)`, `.formedModel(id)`). L'identifiant est un `ResourceLocation` en 1.21.1, un `Identifier` en 26.x.
- Enregistrez-le dans `MultiblockPatternRegistry.register(pattern)` : il apparaît alors dans **JEI** et, en 1.21.1, dans **EMI**. Les pages GuideME s'écrivent à la main.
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
  - Paramètres : `IItemHandler`, `IFluidHandler`, `IEnergyStorage` de 1.21.1 à 26.2 ; `ResourceHandler<ItemResource>`, `ResourceHandler<FluidResource>`, `EnergyHandler` sur toutes les 26.x. NeoForge a supprimé les premiers en 26.3.
- En 26.x, dans un bloc à `BlockEntity`, étendez `PlatformEntityBlock` (`core.platform`) au lieu de `BaseEntityBlock` pour partager le même code avec la 26.3, où `codec()` n'existe plus.
- Quand un bloc membre ou le contrôleur est vraiment retiré du monde (joueur, explosion, commande), `disassembleSafely()` verrouille les entrées/sorties avec `beginDismantle()`, invalide les capabilities (voisins AE2 / Refined Storage compris) et ne laisse tomber le contenu qu'une fois (`DismantleToken.claimDropsOnce()`, à la casse du contrôleur). Une casse refusée par un mod de protection ne touche donc pas la machine.
- Un bloc membre hérite de `MultiblockPartBlock`, ou appelle `MultiblockStructureTracker.onMemberRemoved(level, pos)` à son retrait (`onRemove` en 1.21.1, `affectNeighborsAfterRemoval` ou `preRemoveSideEffects` en 26.x). Sinon, la machine ne se ferme qu'à la validation suivante.
- Un paquet qui commande une machine passe par `MachineAccess.mayControl(player, pos, screenOpen)` : distance, chunk chargé, mode spectateur et zones protégées.

---

## 5. Modules de Compatibilité Optionnels (`@OptionalCompat`)

| Mod cible | Mod ID | Interface SPI | Comportement conditionnel |
| --- | --- | --- | --- |
| **JEI** | `jei` | `IJeiMultiblockCompat` | `@JeiPlugin` avec catégorie `multiblock_assembly` 3D + BOM. |
| **EMI** | `emi` | `IEmiMultiblockCompat` | `@EmiEntrypoint` avec onglet multibloc 3D interactif (rotation + Y-slice). |
| **GuideME** | `guideme` | `IGuideMeCompat` | Manuel en jeu ; méthode `buildSceneDescriptor` disponible (non utilisée par les mods de la suite). |
| **KubeJS** | `kubejs` | `IKubeJsCompat` | Enregistrement/suppression de motifs par scripts. |
| **AE2** | `ae2` | `IAe2Compat` | Invalidation immédiate des bus ME voisins au démontage. |
| **Refined Storage** | `refinedstorage` | `IRefinedStorageCompat` | Invalidation immédiate des External Storage/Importers voisins. |
| **Curios** | `curios` | `ICuriosCompat` | Détection de `holo_visor` via `CuriosApi.getCuriosInventory`. |
