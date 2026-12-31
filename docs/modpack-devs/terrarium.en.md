# MatterWorks Terrarium — Modpack Dev Documentation (`0.5.0`)

This document covers the **100 % JSON + Config** system of the Terrarium biomes (`1.21.1`, `26.1.2`, `26.2` and `26.3`), the procedural terrain generator (`palette` & `custom_layers`), the `common.toml` options, the admin commands and the **KubeJS** API.

---

## 1. Two JSON Loading Layers (Datapack + `config/`)

The biomes that can be simulated are loaded in the following priority order (from lowest to highest):
1. **JSON Datapack:** `data/<namespace>/terrarium_biomes/*.json` (includes the **63 playable vanilla biomes** by default: 53 Overworld, 5 Nether, 5 End).
2. **Direct config folder (no Datapack needed!):** `config/matterworks_terrarium/biomes/*.json`.
   - `<name>.json` → ID `matterworks_terrarium:<name>`
   - `<namespace>__<name>.json` → ID `<namespace>:<name>`
   - The file name may only contain letters without accents, digits, `_`, `-` and `.`. A badly named file (`plains - Copy.json`) is ignored, with an error in the log. The same rule applies to hybrids.
   - To **disable a vanilla biome**, create `config/matterworks_terrarium/biomes/<name>.json` containing just:
     ```json
     { "enabled": false }
     ```
3. **KubeJS overrides** (`TerrariumKubeJsCompat`).

### Exporting the 63 default JSON files for direct editing
- In game (OP level 2): `/matterworks_terrarium export_biomes` (or `/matterworks_terrarium export_biomes true` to overwrite).
- Or through `config/matterworks_terrarium-common.toml`: `exportDefaultBiomesToConfig = true`.

---

## 2. Complete JSON Schema of a Biome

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

### Field reference

| Field | Type | Description |
| --- | --- | --- |
| `enabled` | `boolean` | Default `true`. Set to `false` to hide/disable a biome. |
| `biome` | `string` | ID of the associated Minecraft biome (used by the **Biome Scanner** for discovery). |
| `dimension` | `string` | GUI catalog tab: `"overworld"`, `"nether"` or `"end"`. Any other value (e.g. `"modded"`) only shows under **All**. |
| `translation_key` | `string` | Translation key (default: `biome.<ns>.<path>`, which benefits from the vanilla translations). |
| `icon` | `string` | Item shown in the GUI catalog (optional, default: `surface` block). |
| `palette` | `object` | Procedural auto-construction blueprint (`subsoil`, `surface`, `fluid`, `fluid_mode`: `none`/`pool`/`river`/`submerged`, `accents`, `feature`: `none`/`tree`/`giant_mushroom`/`cactus`/`bamboo`/`pillar`/`ice_spike`/`coral`/`dripstone`/`sculk`/`chorus`/`obsidian_pillar`/`mangrove`/`azalea`, `feature_primary`, `feature_secondary`, + optional `custom_layers` field). |
| `required_blocks` | `array` | Requirements to submit: `{ "block": "..." }`, `{ "tag": "..." }` or `{ "item": "minecraft:water_bucket" }`. If a bucket is configured, the empty bucket is automatically given back to the player/bus without duplication. |
| `required_entities` | `array` | Can be empty `[]` (biome without a required mob). Every line is required. To accept one creature **or** another, use a `tag` (built-in example: `matterworks_terrarium:soul_sand_valley_mobs`, Ghast or Wither). Its displayed name is translated with the key `tag.entity_type.<namespace>.<name>`. Accepts `entity` or `tag`, `count` and an optional `scale` (`0.10..1.0`, `0` = automatic dynamic calculation). |
| `catalyst_item` | `object` | Optional. Item or tag consumed per cycle (held in atomic escrow). |
| `fe_per_tick`, `cycle_ticks`, `rolls`, `outputs` | — | Energy cost, base duration at `5³` (`×1.0` up to `×4.0` at `13³`), rolls and weighted loot table. Harvest full: no energy used. |

### Exact override with `palette.custom_layers` (optional)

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

## 3. `config/matterworks_terrarium-common.toml` configuration

| Key | Default | Description |
| --- | --- | --- |
| `biomes.requireBiomeDiscovery` | `false` | If `true`, players must scan a biome with the **Biome Scanner** before they can select it. |
| `biomes.exportDefaultBiomesToConfig` | `false` | If `true`, automatically exports the 63 vanilla JSON files to `config/matterworks_terrarium/biomes/`. |
| `biomes.autoBuildBlocksPerTick` | `2` (`1..32`) | Pace of the layer-by-layer auto-construction animation. |
| `bio_capsule.bossCaptureMaxHealthPercent` | `1.0` (`0.01..1.0`) | Maximum HP ratio allowed to capture a Boss (`EnderDragon`, `Wither`, `Warden`, `ElderGuardian`). `1.0` = direct capture at 100 % HP. |
| `bio_capsule.bioCapsuleBlacklist` | `[]` | List of entity IDs that the Bio-Capsule may not capture. |

### Server Commands (`/matterworks_terrarium`)
- `/matterworks_terrarium export_biomes [overwrite]`
- `/matterworks_terrarium export_hybrids [overwrite]`
- `/matterworks_terrarium unlock <player> all`
- `/matterworks_terrarium unlock <player> <biome_id>`
- `/matterworks_terrarium reset_discovery <player>`

On 26.x, quote the biome ID (`"minecraft:plains"`); on 1.21.1, no quotes.

---

## 3 bis. Glitched Biomes / Hybridization (100 % Configurable by Modpack Devs, `0.4.0`)

Same two layers as the biomes:
1. **Datapacks:** `data/<namespace>/terrarium_hybrids/<id>.json`
2. **Direct overrides:** `config/matterworks_terrarium/hybrids/<id>.json` (can be exported with `/matterworks_terrarium export_hybrids`, can be disabled with `"enabled": false`)
3. **KubeJS:** `TerrariumKubeJsCompat.registerHybridJson(id, rawJson)` and `TerrariumKubeJsCompat.removeHybrid(id)`.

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
> Setting `"source_biomes": []` lets the catalyst hybridize **any biome**. `CatalystInput` also exposes a fluid capability (`4,000 mB`) accepting `#c:gastric_acid` (Gastronomy × Terrarium synergy).

---

## 4. KubeJS Integration & Anti-Duplication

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

### Safety & Anti-Duplication Guarantees
- Auto-built blocks are protected against mining and removed with `Block.UPDATE_SUPPRESS_DROPS` (zero drops generated).
- Submitted blocks are recorded in `SubmittedRefunds` and refunded **1:1 exactly once** on reset or dismantling (buckets that returned an empty bucket on submission are never refunded again).
- While a mob or boss diorama is inside the Terrarium, breaking by a player is refused (`BreakEvent` on 1.21.1, `BreakBlockEvent` on 26.x), except `Sneak + Creative`, which then destroys a stored boss. A block removed any other way (command, another mod) dismantles the machine: a living mob returns to normal, a boss stays in the controller.
