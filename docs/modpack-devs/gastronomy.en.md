# MatterWorks Gastronomy — Modpack Dev Guide

This document covers the customization of nutrient recipes through **JSON Datapacks**, the **tags**, the **KubeJS** API, and the **JEI / EMI / GuideME / AE2 / Refined Storage** integration for `matterworks_gastronomy` (`1.21.1`, `26.1.2`, `26.2`, `26.3`).

---

## 1. JSON Datapack Recipes (`nutrient_recipes`)

Path: `data/<namespace>/nutrient_recipes/<id>.json`
Automatically synchronized from the server to all clients (`SyncNutrientRecipesPayload`) on login and on `/reload`, so that **JEI** and **EMI** immediately reflect your changes.

### Complete JSON schema

```json
{
  "display_name": "Gourmet Diamond Crystallization",
  "priority": 100,
  "min_nutrition": 1,
  "max_nutrition": -1,
  "min_saturation": 0.0,
  "max_saturation": -1.0,
  "food_tags": [
    "#matterworks_gastronomy:gourmet_foods"
  ],
  "explicit_items": [
    "minecraft:golden_apple",
    "minecraft:golden_carrot"
  ],
  "digestion_ticks": 140,
  "nutrient_color": "#38BDF8",
  "gastric_acid_mb": 500,
  "outputs": [
    { "item": "minecraft:diamond", "count": 1, "chance": 1.0 },
    { "item": "minecraft:emerald", "count": 1, "chance": 0.45 }
  ]
}
```

### Fields & Evaluation Rules

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `display_name` | `string` | `id.path` | Name shown in JEI / EMI: plain text or a translation key. |
| `priority` | `int` | `10` | Descending priority: the first matching recipe is used. |
| `min_nutrition` / `max_nutrition` | `int` | `1` / `-1` | Bounds on `FoodProperties.nutrition()` (`-1` = unlimited). |
| `min_saturation` / `max_saturation` | `float` | `0.0` / `-1.0` | Bounds on `FoodProperties.saturation()` (`-1.0` = unlimited). |
| `food_tags` | `string[]` | `[]` | Accepted item tags (e.g. `#c:foods/cooked_meat`, `#minecraft:fishes`). If both `food_tags` and `explicit_items` are empty, any food within the thresholds matches. |
| `explicit_items` | `string[]` | `[]` | Identifiers of explicitly eligible items (combined with `food_tags` using OR). |
| `digestion_ticks` | `int` | `100` | Base duration (≥ 20 ticks). During **Indigestion**, speed is multiplied by `0.20` (5× longer). |
| `nutrient_color` | `string\|int` | `#65C84B` | RGB color shown in the `PeristalticPipeBlock` and the digestive core. |
| `gastric_acid_mb` | `int` | `200` | Volume of `matterworks_gastronomy:gastric_acid` produced per cycle (`×1.50` on a Balanced Diet). The cycle waits until this whole volume fits in the tank (16,000 mB). Above 16,000 mB, it waits for an empty tank and the excess is lost. |
| `outputs` | `array` | `[]` | `{ item, count, chance }` list. Whenever the yield multiplier exceeds 1 (Balanced Diet ×1.5, +0.15 at 2 ★, +0.30 at 3 ★, +0.25 Space Ration), `count` and acid are multiplied by it and `chance` by `1.25` (capped at `1.0`). |

> **Container:** if there is one, the item the food leaves once eaten (`using_converts_to` in `1.21.1`, `minecraft:use_remainder` in `26.x`), otherwise its crafting remainder, is added to the outputs. Multipliers do not apply to it.

### Built-in default recipes

1. `gourmet_diamond_crystallization` (priority `100`) — `#matterworks_gastronomy:gourmet_foods` / golden apples & carrots → Diamond + Emerald (45 %) + `500 mB`.
2. `haute_cuisine_gold_crystallization` (priority `80`) — Nutrition ≥ 10, Saturation ≥ 10.0 → Raw Gold + Diamond (35 %) + `400 mB`.
3. `seafood_lapis_crystallization` (priority `65`) — `#minecraft:fishes`, Nutrition ≥ 2, Saturation ≥ 0.4 → Lapis Lazuli + Prismarine Shard (50 %) + `200 mB`.
4. `protein_iron_crystallization` (priority `60`) — Nutrition ≥ 6, Saturation ≥ 6.0 → Raw Iron + Redstone (50 %) + `250 mB`.
5. `bakery_gold_crystallization` (priority `40`) — Nutrition ≥ 5, Saturation ≥ 3.5 → Raw Gold + Quartz (60 %) + `250 mB`.
6. `botanical_copper_crystallization` (priority `20`) — Nutrition ≥ 3, Saturation ≥ 1.5 → Raw Copper + Raw Iron (35 %) + `150 mB`.
7. `basic_coal_fallback` (priority `0`) — Any food (Nutrition ≥ 1) → Coal + Raw Copper (25 %) + `100 mB`.

---

## 2. Configurable tags

| Tag | Type | Role |
| --- | --- | --- |
| `#matterworks_gastronomy:gourmet_foods` | Item | Luxury foods: the tag is enough for diamond crystallization, with no minimum saturation. Default: `golden_apple`, `enchanted_golden_apple`, `golden_carrot`, `rabbit_stew`, `pumpkin_pie`. |
| `#matterworks_gastronomy:digestion_blacklist` | Item | Foods explicitly refused by the Mouth Hopper (empty by default in `0.3.0` so that spoiled food triggers Explosive Indigestion). |
| `#matterworks_gastronomy:spicy_foods` | Item | Triggers the **Fire Burp** (instant cooking of items on the ground). Default: `blaze_powder`, `magma_cream`, `fire_charge` + name detection (`chili`, `chilli`, `jalapeno`, `pepper`, `spicy`, `curry`). |
| `#matterworks_gastronomy:sugary_foods` | Item | Fills the **Sugar Rush** gauge (×3 speed for 20 s → 10 s Sugar Crash). Default: `cake`, `cookie`, `honey_bottle`, `pumpkin_pie`, `sweet_berries`, `sugar`, `golden_apple`, `enchanted_golden_apple`, `melon_slice` + name detection (`cake`, `cookie`, `candy`, `donut`, `chocolate`, `sugar`, `pie`, `honey`). |
| `#matterworks_gastronomy:spoiled_foods` | Item | Triggers **Explosive Indigestion** (+150 mB acid + `undigested_nugget`). Default: `pufferfish`, `rotten_flesh`, `spider_eye`, `poisonous_potato`, `fermented_spider_eye`. A tagged item without `DataComponents.FOOD` counts as 2 nutrition and 3.2 saturation. |
| `#matterworks_gastronomy:digestive_plant_components` | Block | List of the 4 blocks that make up the Digestive Plant. |
| `#c:gastric_acid` | Fluid | `matterworks_gastronomy:gastric_acid` / `flowing_gastric_acid` fluid (also recognized by `MatterWorks: Terrarium` for the Bioluminescent/Toxic mode). |

---

## 3. KubeJS Integration

Provided schema: `data/matterworks_gastronomy/kubejs_schemas/nutrient_recipe.json`.
Class exposed when KubeJS is present: `com.thedarkonekiller.matterworks.gastronomy.compat.kubejs.GastronomyKubeJsCompat`.

```js
// server_scripts/gastronomy_custom.js
const GastronomyCompat = Java.loadClass(
  'com.thedarkonekiller.matterworks.gastronomy.compat.kubejs.GastronomyKubeJsCompat'
);
const gastro = new GastronomyCompat();

// Add from JSON matching the nutrient_recipe schema
gastro.registerRecipeFromJson(
  'modpack:farmers_delight_feast_netherite',
  JSON.stringify({
    display_name: "Feast Netherite Crystallization",
    priority: 120,
    min_nutrition: 12,
    min_saturation: 14.0,
    food_tags: ["#c:foods/meal"],
    digestion_ticks: 180,
    nutrient_color: "#F97316",
    gastric_acid_mb: 750,
    outputs: [
      { item: "minecraft:netherite_scrap", count: 1, chance: 0.35 },
      { item: "minecraft:raw_gold", count: 3, chance: 1.0 }
    ]
  })
);

// Remove a default recipe
// gastro.removeRecipe('matterworks_gastronomy:basic_coal_fallback');
```

---

## 4. Optional Integrations (`@OptionalCompat`)

- **JEI:** Category `matterworks_gastronomy:nutrient_digestion` (foods resolved dynamically through `DataComponents.FOOD` → ores + `GastricAcid` fluid) — `1.21.1`, `26.1.2` (`29.54.0.123`), `26.2` (`30.48.0.244`), `26.3` (`31.25.0.136`).
- **EMI:** Category `matterworks_gastronomy:nutrient_digestion` with native probabilities and `GastricAcid` fluid slot (`1.21.1`; not published for `26.x`).
- **GuideME:** Manual `matterworks_gastronomy:gastronomy_guide` (`assets/matterworks_gastronomy/guides/gastronomy/index.md` with 3D `<GameScene>`; registered through Core's `IGuideMeCompat` on `26.x`).
- **AE2 & Refined Storage:** Native NeoForge capabilities (`IItemHandler`/`IFluidHandler` on `1.21.1`, `ResourceHandler<ItemResource>`/`ResourceHandler<FluidResource>` on `26.x`) protected by `AntiDupeTransactionGuard` on `MouthHopper` (insert-only, food) and `CrystallizerGland` (extract-only ores + drain-only `GastricAcid`), with proactive invalidation of neighbors through `GastronomyStorageCompat`. The `StomachCore` exposes the same access combined (food insertion, ore extraction, `GastricAcid` draining).
