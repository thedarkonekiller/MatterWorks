# MatterWorks Orbital — Guide Modpack Devs & Intégrations

**Mod ID :** `matterworks_orbital`  
**Cibles :** NeoForge `1.21.1` (`21.1.268`), `26.1.2` (`26.1.2.130`), `26.2` (`26.2.0.95`), `26.3` (`26.3.0.119`) — Dépendance requise : `matterworks_core >= 0.4.0`

---

## 1. Configuration des Paliers Orbitaux (Datapack JSON)

Les paliers sont chargés depuis **`data/<namespace>/orbital_tiers/<id>.json`** via `OrbitalTierManager` (`SimpleJsonResourceReloadListener`) et synchronisés automatiquement vers tous les clients (`SyncOrbitalTiersPayload`) à la connexion et sur `/reload` (mettant à jour JEI et EMI).

Toute dimension vanilla (`minecraft:overworld`, `minecraft:the_nether`, `minecraft:the_end`) **ou moddée** (ex. `ad_astra:moon`, `twilightforest:twilight_forest`, `aether:the_aether`) est supportée nativement via son `ResourceLocation`.

### Exemple JSON pour une dimension moddée (`data/modpack/orbital_tiers/moon_orbit.json`)
```json
{
  "display_name": "orbital_tier.modpack.moon_orbit",
  "dimension": "ad_astra:moon",
  "min_y": 220,
  "energy_cost": 250000,
  "fuel_fluid": "#matterworks_orbital:orbital_fuels",
  "fuel_amount_mb": 500,
  "ascent_ticks": 80,
  "orbit_ticks": 100,
  "descent_ticks": 80,
  "beam_color": "#E2E8F0",
  "rolls": 4,
  "catalyst": {
    "tag": "c:ingots/desh",
    "count": 1
  },
  "loot_table": [
    { "item": "minecraft:iron_ore", "weight": 40, "min_count": 4, "max_count": 8 },
    { "item": "matterworks_orbital:orbital_alloy_scrap", "weight": 25, "min_count": 2, "max_count": 5 },
    { "item": "minecraft:diamond", "weight": 10, "min_count": 1, "max_count": 3 }
  ]
}
```

### Référence des champs (schéma dans `data/matterworks_orbital/kubejs_schema/orbital_tier.json`)
| Champ | Type | Défaut | Description |
| --- | --- | --- | --- |
| `display_name` | `string` | clé auto | Clé de traduction ou texte affiché dans JEI/EMI. |
| `dimension` | `ResourceLocation` | `minecraft:overworld` | ID de dimension cible (vanilla ou moddée). |
| `min_y` | `int` | `200` | Altitude minimale de la `OrbitalBuoyBlock` (forcée `>= 200`). |
| `energy_cost` | `int` | `50000` | Énergie Forge Energy (FE) consommée par lancement. |
| `fuel_fluid` | `string` | `#matterworks_orbital:orbital_fuels` | ID de fluide ou `#tag` de fluide. |
| `fuel_amount_mb` | `int` | `250` | Volume de carburant requis (`0` pour désactiver le besoin en fluide). |
| `ascent_ticks` / `orbit_ticks` / `descent_ticks` | `int` | `80 / 100 / 80` | Durées des 3 phases de vol en ticks. |
| `beam_color` | `string \| int` | `#38BDF8` | Couleur RGB du faisceau laser et de l'encadré JEI/EMI. |
| `rolls` | `int` | `3` | Nombre de tirages pondérés effectués à l'atterrissage. |
| `catalyst` | `object` | optionnel | `{ "item": "..." }` ou `{ "tag": "..." }` + `"count"`. |
| `accepts_synergy_cargo` | `bool` | `false` | Si `true`, un aliment ou une Bio-Capsule pleine peut remplacer le catalyseur et revient en Ration Spatiale ou en Bio-Capsule Cosmique. Activé pour l'Orbite Basse. Sur un palier avec `catalyst`, sans effet sur un objet déjà utilisé comme catalyseur ou comme déchet. Un palier sans `catalyst` accepte toujours un aliment ou une Bio-Capsule pleine. |
| `loot_table` | `array` | `[]` | Entrées `{ "item", "weight", "min_count", "max_count" }`. À renseigner : sans entrée, le vol ne rapporte aucun butin de palier. |

---

## 2. Tags Exposés (Datapack)

| Type | Tag | Valeurs par défaut | Usage |
| --- | --- | --- | --- |
| Bloc | `#matterworks_orbital:tether_casings` | `matterworks_orbital:tether_casing` | Blocs valides pour le socle 5×5×3. |
| Item | `#matterworks_orbital:orbital_capsules` | `matterworks_orbital:orbital_capsule` | Capsules acceptées en slot 0 de la Trappe Cargo. |
| Fluide | `#matterworks_orbital:orbital_fuels` | `minecraft:lava` | Carburants liquides acceptés dans le réservoir (`16 000 mB`) de la Trappe Cargo. |

---

## 3. Recettes de Craft JSON (`data/matterworks_orbital/recipe/`)
- `tether_controller.json`
- `tether_casing.json`
- `energy_port.json`
- `cargo_hatch.json`
- `orbital_buoy.json`
- `orbital_capsule.json`
- `debris_net.json`
- `salvage_vintage_satellite.json`

---

## 4. Intégration KubeJS (`OrbitalKubeJsCompat`)

Lorsque **KubeJS** est installé, `OrbitalCompatManager` expose `OrbitalKubeJsCompat` (`@OptionalCompat(modId = "kubejs")`) permettant d'ajouter ou retirer des paliers dynamiquement côté serveur :

```js
// Exemple dans server_scripts/orbital_tiers.js
const OrbitalCompatManager = Java.loadClass('com.thedarkonekiller.matterworks.orbital.compat.OrbitalCompatManager');
const OrbitalKubeJsCompat = Java.loadClass('com.thedarkonekiller.matterworks.orbital.compat.kubejs.OrbitalKubeJsCompat');

OrbitalCompatManager.getModule('kubejs', OrbitalKubeJsCompat).ifPresent(orbital => {
    orbital.registerTierFromJson('modpack:twilight_canopy_orbit', JSON.stringify({
        display_name: 'Twilight Canopy Orbit',
        dimension: 'twilightforest:twilight_forest',
        min_y: 200,
        energy_cost: 120000,
        fuel_fluid: '#matterworks_orbital:orbital_fuels',
        fuel_amount_mb: 250,
        beam_color: '#22C55E',
        rolls: 3,
        catalyst: { item: 'minecraft:ender_pearl', count: 1 },
        loot_table: [
            { item: 'minecraft:gold_ingot', weight: 40, min_count: 4, max_count: 8 },
            { item: 'matterworks_orbital:starlight_dust', weight: 30, min_count: 2, max_count: 5 }
        ]
    }));
});
```

---

## 5. Intégrations JEI, EMI, GuideME, AE2 & Refined Storage

- **JEI (`OrbitalJeiPlugin`) :** catégorie dédiée `matterworks_orbital:orbital_extraction` affichant le rendu 3D du socle 5×5×3, le palier `Y >= min_y`, la dimension, les entrées (capsule, catalyseur, fluide) et les drops pondérés avec pourcentage par tirage.
- **EMI (`OrbitalEmiPlugin`) :** catégorie `matterworks_orbital:orbital_extraction` avec widget 3D interactif (`Multiblock3DEmiWidget` — rotation + Y-slice), entrées fluides (`NeoForgeEmiStack`) et sorties avec probabilités (`setChance`). Le socle 5×5×3 apparaît aussi automatiquement dans l'onglet 3D de `matterworks_core`.
- **GuideME (`OrbitalGuideMeCompat`) :** manuel `matterworks_orbital:orbital_guide` (`assets/matterworks_orbital/guides/orbital/space_tether.md`) incluant une scène 3D `<GameScene>` interactive du socle et de la bouée.
- **AE2 & Refined Storage :** `CargoHatchBE` expose les capabilities items (insertion slots `0..1`, extraction slots `2..10`) et fluides via `AntiDupeTransactionGuard` (`IItemHandler` / `IFluidHandler` sur `1.21.1` ; `ResourceHandler<ItemResource>` / `ResourceHandler<FluidResource>` sur `26.1.2` / `26.2` / `26.3`). Toute formation, livraison, interruption de vol ou démontage invalide immédiatement les capabilities de la trappe et de ses 6 voisins (`OrbitalStorageCompat.invalidateHatchAndNeighbors`).
- **Note NeoForge 26.x (`26.1.2` / `26.2` / `26.3`) :** JEI (`29.54.0.123` / `30.48.0.244` / `31.25.0.136`) est compilé en `compileOnly` ; `OrbitalGuideMeCompat` passe par `IGuideMeCompat` de Core, sans dépendance de compilation à GuideME ; le module EMI n'est pas inclus sur 26.x.

---

## 6. Pollution Orbitale, Colis Perdus & Configuration (`0.3.0`)

### A. Règles de Décharge Orbitale & Nettoyage (`data/<ns>/orbital_disposal/<id>.json`)
Permet de définir librement le **bonus FE**, le **bonus de rendement** sur le prochain vol (`next_mission_yield_bonus`), la variation de pollution (`pollution_delta`, négatif = nettoyage) et **plusieurs items de récompense chacun avec son propre `%` de chance** (`0.0` à `1.0`) :

```json
{
  "input": { "tag": "c:cobblestones", "count": 16 },
  "pollution_delta": 12,
  "fe_bonus": 15000,
  "next_mission_yield_bonus": 0.15,
  "require_capsule": false,
  "is_cleanup": false,
  "rewards": [
    { "item": "minecraft:iron_nugget", "chance": 0.60, "min_count": 2, "max_count": 6 },
    { "item": "matterworks_orbital:orbital_alloy_scrap", "chance": 0.20, "min_count": 1, "max_count": 2 },
    { "item": "matterworks_orbital:lunar_cheese", "chance": 0.04, "min_count": 1, "max_count": 1 }
  ]
}
```
> **KubeJS :** `orbital.registerDisposalRuleFromJson('modpack:stone_dump', json)` et `orbital.removeDisposalRule(id)`.

### B. Tables de Colis Perdus (`data/<ns>/lost_parcels/<id>.json`)
```json
{
  "entries": [
    { "item": "matterworks_orbital:lunar_cheese", "weight": 30, "min_count": 2, "max_count": 5 },
    { "item": "matterworks_orbital:vintage_satellite", "weight": 12, "min_count": 1, "max_count": 1 }
  ]
}
```
> **KubeJS :** `orbital.registerLostParcelTableFromJson('modpack:custom_parcels', json)`.

### C. Configuration (`config/matterworks_orbital-common.toml`)
- `kessler_syndrome`: `kesslerThreshold` (`100`), `kesslerMeteorIntervalTicks` (`120`), `kesslerDestroyBlocks` (`false`), `disposalBaseFeCost` (`2000`), `disposalCooldownTicks` (`40`).
- `lost_parcels`: `lostParcelChance` (`0.15`), `dropPodEventChance` (`0.08`).
- `atmospheric_fishing`: `atmosphericFishingIntervalTicks` (`100`), `atmosphericFishingFeCost` (`4000`), `atmosphericPhantomRadius` (`48.0`).
