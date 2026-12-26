# MatterWorks Gastronomy — Guide Modpack Devs

Ce document détaille la personnalisation des recettes nutritives par **Datapack JSON**, les **tags**, l'API **KubeJS**, ainsi que l'intégration **JEI / EMI / GuideME / AE2 / Refined Storage** pour `matterworks_gastronomy` (`1.21.1`, `26.1.2`, `26.2`).

---

## 1. Recettes Datapack JSON (`nutrient_recipes`)

Chemin : `data/<namespace>/nutrient_recipes/<id>.json`
Synchronisé automatiquement du serveur vers tous les clients (`SyncNutrientRecipesPayload`) à la connexion et lors de `/reload` afin que **JEI** et **EMI** reflètent immédiatement vos modifications.

### Schéma JSON complet

```json
{
  "display_name": "Gourmet Diamond Crystallization",
  "priority": 100,
  "min_nutrition": 4,
  "max_nutrition": -1,
  "min_saturation": 9.5,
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

### Champs & Règles d'évaluation

| Champ | Type | Défaut | Description |
| --- | --- | --- | --- |
| `display_name` | `string` | `id.path` | Nom affiché dans JEI / EMI. |
| `priority` | `int` | `10` | Priorité décroissante : la première recette correspondante est retenue. |
| `min_nutrition` / `max_nutrition` | `int` | `1` / `-1` | Bornes sur `FoodProperties.nutrition()` (`-1` = illimité). |
| `min_saturation` / `max_saturation` | `float` | `0.0` / `-1.0` | Bornes sur `FoodProperties.saturation()` (`-1.0` = illimité). |
| `food_tags` | `string[]` | `[]` | Tags d'items acceptés (ex. `#c:foods/cooked_meat`, `#minecraft:fishes`). Vide = tout aliment respectant les seuils. |
| `explicit_items` | `string[]` | `[]` | Identifiants d'items explicitement éligibles (combinés en OU avec `food_tags`). |
| `digestion_ticks` | `int` | `100` | Durée de base (≥ 20 ticks). En **Indigestion**, la vitesse est multipliée par `0.20` (5× plus long). |
| `nutrient_color` | `string\|int` | `#65C84B` | Couleur RGB affichée dans les `PeristalticPipeBlock` et le noyau digestif. |
| `gastric_acid_mb` | `int` | `200` | Volume de `matterworks_gastronomy:gastric_acid` produit par cycle (`×1.50` en Régime Équilibré). |
| `outputs` | `array` | `[]` | Liste `{ item, count, chance }`. En Régime Équilibré : `count × 1.50` (fraction probabiliste) et `chance × 1.25` (plafonnée à `1.0`). |

### Recettes intégrées par défaut

1. `gourmet_diamond_crystallization` (priorité `100`) — `#matterworks_gastronomy:gourmet_foods` / pommes & carottes dorées → Diamant + Émeraude + `500 mB`.
2. `haute_cuisine_gold_crystallization` (priorité `80`) — Nutrition ≥ 10, Saturation ≥ 10.0 → Or brut + Diamant (35 %) + `400 mB`.
3. `seafood_lapis_crystallization` (priorité `65`) — `#minecraft:fishes` → Lapis-lazuli + Éclat de prismarine + `200 mB`.
4. `protein_iron_crystallization` (priorité `60`) — Nutrition ≥ 6, Saturation ≥ 6.0 → Fer brut + Redstone + `250 mB`.
5. `bakery_gold_crystallization` (priorité `40`) — Nutrition ≥ 5, Saturation ≥ 3.5 → Or brut + Quartz + `250 mB`.
6. `botanical_copper_crystallization` (priorité `20`) — Nutrition ≥ 3, Saturation ≥ 1.5 → Cuivre brut + Fer brut + `150 mB`.
7. `basic_coal_fallback` (priorité `0`) — Tout aliment (Nutrition ≥ 1) → Charbon + Cuivre brut + `100 mB`.

---

## 2. Tags configurables

| Tag | Type | Rôle |
| --- | --- | --- |
| `#matterworks_gastronomy:gourmet_foods` | Item | Aliments de luxe éligibles à la cristallisation diamant. |
| `#matterworks_gastronomy:digestion_blacklist` | Item | Aliments explicitement refusés par la Trémie Buccale (vide par défaut en `0.3.0` afin que les aliments avariés déclenchent l'Indigestion Explosive). |
| `#matterworks_gastronomy:spicy_foods` | Item | Déclenche le **Rot de Feu** (cuisson instantanée des items au sol). Défaut : `blaze_powder`, `magma_cream`, `fire_charge` + détection de nom (`chili`, `pepper`, `spicy`, `curry`). |
| `#matterworks_gastronomy:sugary_foods` | Item | Charge la jauge de **Sugar Rush** (×3 vitesse 20 s → Crash Glycémique 10 s). Défaut : `cake`, `cookie`, `honey_bottle`, `pumpkin_pie`, `sweet_berries`, `sugar`, `golden_apple`, `melon_slice`. |
| `#matterworks_gastronomy:spoiled_foods` | Item | Déclenche l'**Indigestion Explosive** (+150 mB acide + `undigested_nugget`). Défaut : `pufferfish`, `rotten_flesh`, `spider_eye`, `poisonous_potato`, `fermented_spider_eye`. |
| `#matterworks_gastronomy:digestive_plant_components` | Block | Liste des 4 blocs composant la Centrale Digestive. |
| `#c:gastric_acid` | Fluid | Fluide `matterworks_gastronomy:gastric_acid` / `flowing_gastric_acid` (également reconnu par `MatterWorks: Terrarium` pour le mode Bioluminescent/Toxique). |

---

## 3. Intégration KubeJS

Schéma fourni : `data/matterworks_gastronomy/kubejs_schemas/nutrient_recipe.json`.
Classe exposée lorsque KubeJS est présent : `com.thedarkonekiller.matterworks.gastronomy.compat.kubejs.GastronomyKubeJsCompat`.

```js
// server_scripts/gastronomy_custom.js
const GastronomyCompat = Java.loadClass(
  'com.thedarkonekiller.matterworks.gastronomy.compat.kubejs.GastronomyKubeJsCompat'
);
const gastro = new GastronomyCompat();

// Ajout via JSON conforme au schéma nutrient_recipe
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

// Suppression d'une recette par défaut
// gastro.removeRecipe('matterworks_gastronomy:basic_coal_fallback');
```

---

## 4. Intégrations Optionnelles (`@OptionalCompat`)

- **JEI :** Catégorie `matterworks_gastronomy:nutrient_digestion` (aliments dynamiquement résolus via `DataComponents.FOOD` → minerais + fluide `GastricAcid`) — `1.21.1`, `26.1.2` (`29.54.0.123`), `26.2` (`30.48.0.244`).
- **EMI :** Catégorie `matterworks_gastronomy:nutrient_digestion` avec probabilités natives et slot fluide `GastricAcid` (`1.21.1` ; non publié pour `26.x`).
- **GuideME :** Manuel `matterworks_gastronomy:gastronomy_guide` (`assets/matterworks_gastronomy/guides/gastronomy/index.md` avec `<GameScene>` 3D ; chargement par réflexion sur `26.x`).
- **AE2 & Refined Storage :** Capabilities NeoForge natives (`IItemHandler`/`IFluidHandler` en `1.21.1`, `ResourceHandler<ItemResource>`/`ResourceHandler<FluidResource>` en `26.x`) protégées par `AntiDupeTransactionGuard` sur `MouthHopper` (insert-only nourriture) et `CrystallizerGland` (extract-only minerais + drain-only `GastricAcid`), avec invalidation proactive des voisins via `GastronomyStorageCompat`.
