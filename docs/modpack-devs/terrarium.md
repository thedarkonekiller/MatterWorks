# MatterWorks Terrarium — Documentation Modpack Devs (`0.5.0`)

Ce document détaille le système **100 % JSON + Config** des biomes du Terrarium (`1.21.1`, `26.1.2`, `26.2` et `26.3`), le générateur de terrain procédural (`palette` & `custom_layers`), les options `common.toml`, les commandes admin et l'API **KubeJS**.

---

## 1. Double Couche de Chargement JSON (Datapack + `config/`)

Les biomes simulables sont chargés selon la priorité suivante (du plus faible au plus fort) :
1. **Datapack JSON :** `data/<namespace>/terrarium_biomes/*.json` (embarque par défaut les **63 biomes vanilla jouables** : 53 Overworld, 5 Nether, 5 End).
2. **Dossier Config direct (sans Datapack !) :** `config/matterworks_terrarium/biomes/*.json`.
   - `<nom>.json` → ID `matterworks_terrarium:<nom>`
   - `<namespace>__<nom>.json` → ID `<namespace>:<nom>`
   - Le nom du fichier n'accepte que les lettres sans accent, les chiffres, `_`, `-` et `.`. Un fichier mal nommé (`plains - Copie.json`) est ignoré, avec une erreur dans le journal. Même règle pour les hybrides.
   - Pour **désactiver un biome vanilla**, créez `config/matterworks_terrarium/biomes/<nom>.json` contenant simplement :
     ```json
     { "enabled": false }
     ```
3. **Surcharges KubeJS** (`TerrariumKubeJsCompat`).

### Exporter les 63 JSON par défaut pour édition directe
- En jeu (OP niveau 2) : `/matterworks_terrarium export_biomes` (ou `/matterworks_terrarium export_biomes true` pour écraser).
- Ou via `config/matterworks_terrarium-common.toml` : `exportDefaultBiomesToConfig = true`.

---

## 2. Schéma JSON Complet d'un Biome

```json
{
  "enabled": true,
  "biome": "minecraft:lush_caves",
  "dimension": "overworld",
  "translation_key": "biome.minecraft.lush_caves",
  "icon": "minecraft:moss_block",
  "min_size": 5,
  "cycle_ticks": 200,
  "ambient_color": "#4ADE80",
  "palette": {
    "subsoil": "minecraft:clay",
    "surface": "minecraft:moss_block",
    "fluid": "minecraft:water",
    "fluid_mode": "pool",
    "accents": ["minecraft:azalea", "minecraft:flowering_azalea", "minecraft:moss_carpet"],
    "feature": "azalea",
    "feature_primary": "minecraft:oak_log",
    "feature_secondary": "minecraft:flowering_azalea_leaves"
  },
  "required_blocks": [
    { "block": "minecraft:moss_block", "count": 8 },
    { "block": "minecraft:clay", "count": 6 },
    { "block": "minecraft:azalea_leaves", "count": 4 }
  ],
  "required_entities": [
    { "entity": "minecraft:axolotl", "count": 1, "scale": 0.75 }
  ],
  "catalyst_item": {
    "item": "minecraft:bone_meal",
    "count": 1
  },
  "fe_per_tick": 45,
  "rolls": 2,
  "outputs": [
    { "item": "minecraft:moss_block", "weight": 30, "min_count": 2, "max_count": 5 },
    { "item": "minecraft:glow_berries", "weight": 25, "min_count": 2, "max_count": 5 }
  ]
}
```

### Référence des champs

| Champ | Type | Description |
| --- | --- | --- |
| `enabled` | `boolean` | Défaut `true`. Mettre `false` pour masquer/désactiver un biome. |
| `biome` | `string` | ID du biome Minecraft associé (utilisé par le **Biome Scanner** pour la découverte). |
| `dimension` | `string` | Onglet du catalogue : `"overworld"`, `"nether"` ou `"end"`. Toute autre valeur (ex. `"modded"`) n'apparaît que sous **All**. |
| `translation_key` | `string` | Clé de traduction (défaut : `biome.<ns>.<path>`, bénéficiant des traductions vanilla). |
| `icon` | `string` | Item affiché dans le catalogue GUI (optionnel, défaut : bloc `surface`). |
| `palette` | `object` | Blueprint procédural d'auto-construction (`subsoil`, `surface`, `fluid`, `fluid_mode`: `none`/`pool`/`river`/`submerged`, `accents`, `feature`: `none`/`tree`/`giant_mushroom`/`cactus`/`bamboo`/`pillar`/`ice_spike`/`coral`/`dripstone`/`sculk`/`chorus`/`obsidian_pillar`/`mangrove`/`azalea`, `feature_primary`, `feature_secondary`, + champ optionnel `custom_layers`). |
| `required_blocks` | `array` | Prérequis à soumettre : `{ "block": "..." }`, `{ "tag": "..." }` ou `{ "item": "minecraft:water_bucket" }`. Si un seau est configuré, le seau vide est rendu au joueur/bus automatiquement sans duplication. |
| `required_entities` | `array` | Peut être vide `[]` (biome sans mob requis). Toutes les lignes sont exigées. Pour accepter une créature **ou** une autre, utilisez un `tag` (exemple fourni : `matterworks_terrarium:soul_sand_valley_mobs`, Ghast ou Wither). Son nom affiché se traduit avec la clé `tag.entity_type.<namespace>.<nom>`. Accepte `entity` ou `tag`, `count` et un `scale` optionnel (`0.10..1.0`, `0` = calcul dynamique auto). |
| `catalyst_item` | `object` | Optionnel. Item ou tag consommé par cycle (mis sous escrow atomique). |
| `fe_per_tick`, `cycle_ticks`, `rolls`, `outputs` | — | Coût énergétique, durée de base à `5³` (`×1.0` jusqu'à `×4.0` à `13³`), tirages et table de loots pondérés. Récolte pleine : aucune énergie consommée. |

### Surcharge exacte `palette.custom_layers` (optionnel)

```json
"palette": {
  "subsoil": "minecraft:stone",
  "surface": "minecraft:stone",
  "custom_layers": [
    {
      "y": 0,
      "pattern": ["AAA", "ABA", "AAA"],
      "key": { "A": "minecraft:obsidian", "B": "minecraft:crying_obsidian" }
    }
  ]
}
```

---

## 3. Configuration `config/matterworks_terrarium-common.toml`

| Clé | Défaut | Description |
| --- | --- | --- |
| `biomes.requireBiomeDiscovery` | `false` | Si `true`, les joueurs doivent scanner un biome au **Biome Scanner** avant de pouvoir le sélectionner. |
| `biomes.exportDefaultBiomesToConfig` | `false` | Si `true`, exporte automatiquement les 63 JSON vanilla dans `config/matterworks_terrarium/biomes/`. |
| `biomes.autoBuildBlocksPerTick` | `2` (`1..32`) | Cadence de l'animation d'auto-construction couche par couche. |
| `bio_capsule.bossCaptureMaxHealthPercent` | `1.0` (`0.01..1.0`) | Ratio de PV maximum autorisé pour capturer un Boss (`EnderDragon`, `Wither`, `Warden`, `ElderGuardian`). `1.0` = capture directe à 100 % PV. |
| `bio_capsule.bioCapsuleBlacklist` | `[]` | Liste d'IDs d'entités interdites de capture par la Bio-Capsule. |

### Commandes Serveur (`/matterworks_terrarium`)
- `/matterworks_terrarium export_biomes [overwrite]`
- `/matterworks_terrarium export_hybrids [overwrite]`
- `/matterworks_terrarium unlock <player> all`
- `/matterworks_terrarium unlock <player> <biome_id>`
- `/matterworks_terrarium reset_discovery <player>`

En 26.x, mettez l'ID du biome entre guillemets (`"minecraft:plains"`) ; en 1.21.1, sans guillemets.

---

## 3 bis. Biomes Glitchés / Hybridation (100 % Configurable Modpack Devs, `0.4.0`)

Double couche identique aux biomes :
1. **Datapacks :** `data/<namespace>/terrarium_hybrids/<id>.json`
2. **Surcharges directes :** `config/matterworks_terrarium/hybrids/<id>.json` (exportables via `/matterworks_terrarium export_hybrids`, désactivables via `"enabled": false`)
3. **KubeJS :** `TerrariumKubeJsCompat.registerHybridJson(id, rawJson)` et `TerrariumKubeJsCompat.removeHybrid(id)`.

```json
{
  "enabled": true,
  "display_name": "hybrid.matterworks_terrarium.nether_ocean_glitch",
  "catalyst": "minecraft:chorus_fruit",
  "catalyst_count": 1,
  "source_biomes": ["minecraft:ocean", "minecraft:nether_wastes"],
  "glitch_color": "#F97316",
  "speed_multiplier": 1.35,
  "surface_override": "minecraft:crying_obsidian",
  "accent_override": "minecraft:magma_block",
  "anomaly_drops": [
    { "item": "minecraft:crying_obsidian", "chance": 0.45, "min_count": 1, "max_count": 3 },
    { "item": "matterworks_terrarium:reality_shard", "chance": 0.30, "min_count": 1, "max_count": 2 }
  ]
}
```
> Mettre `"source_biomes": []` permet au catalyseur d'hybrider **n'importe quel biome**. `CatalystInput` expose également une capability fluide (`4 000 mB`) acceptant `#c:gastric_acid` (synergie Gastronomy × Terrarium).

---

## 4. Intégration KubeJS & Anti-Duplication

```js
const TerrariumKubeJs = Java.loadClass(
  'com.thedarkonekiller.matterworks.terrarium.compat.kubejs.TerrariumKubeJsCompat'
);

ServerEvents.loaded(() => {
  TerrariumKubeJs.registerEcosystemJson('mypack:aether_meadow', JSON.stringify({
    biome: 'mypack:aether_meadow',
    dimension: 'modded',
    translation_key: 'biome.mypack.aether_meadow',
    ambient_color: '#38BDF8',
    palette: {
      subsoil: 'minecraft:calcite',
      surface: 'minecraft:grass_block',
      accents: ['minecraft:cornflower'],
      feature: 'tree',
      feature_primary: 'minecraft:birch_log',
      feature_secondary: 'minecraft:cherry_leaves'
    },
    required_blocks: [{ block: 'minecraft:calcite', count: 8 }],
    required_entities: [{ entity: 'minecraft:allay', count: 1 }],
    fe_per_tick: 60,
    rolls: 2,
    outputs: [{ item: 'minecraft:glowstone_dust', weight: 40, min_count: 2, max_count: 5 }]
  }));
});
```

### Garanties Sécurité & Anti-Duplication
- Les blocs auto-construits sont protégés contre le minage et nettoyés via `Block.UPDATE_SUPPRESS_DROPS` (zéro drop généré).
- Les blocs soumis sont enregistrés dans `SubmittedRefunds` et remboursés **1:1 exactement une fois** au reset ou au démontage (les seaux retournant un seau vide à la soumission ne sont jamais re-remboursés).
- Tant qu'un mob ou un diorama de boss est dans le Terrarium, la casse par un joueur est refusée (`BreakEvent` en 1.21.1, `BreakBlockEvent` en 26.x), sauf `Sneak + Créatif`, qui détruit alors un boss stocké. Un bloc retiré autrement (commande, autre mod) défait la machine : le mob vivant redevient normal, le boss reste dans le contrôleur.
