# MatterWorks Orbital — Modpack Dev & Integration Guide

**Mod ID:** `matterworks_orbital`  
**Targets:** NeoForge `1.21.1` (`21.1.268`), `26.1.2` (`26.1.2.130`), `26.2` (`26.2.0.95`), `26.3` (`26.3.0.119`) — Required dependency: `matterworks_core >= 0.4.0`

---

## 1. Configuring Orbital Tiers (JSON Datapack)

Tiers are loaded from **`data/<namespace>/orbital_tiers/<id>.json`** by `OrbitalTierManager` (`SimpleJsonResourceReloadListener`) and automatically synchronized to all clients (`SyncOrbitalTiersPayload`) on login and on `/reload` (which updates JEI and EMI).

Any vanilla dimension (`minecraft:overworld`, `minecraft:the_nether`, `minecraft:the_end`) **or modded dimension** (e.g. `ad_astra:moon`, `twilightforest:twilight_forest`, `aether:the_aether`) is supported natively through its `ResourceLocation`.

### JSON example for a modded dimension (`data/modpack/orbital_tiers/moon_orbit.json`)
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

### Field reference (schema in `data/matterworks_orbital/kubejs_schema/orbital_tier.json`)
| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `display_name` | `string` | auto key | Translation key or text shown in JEI/EMI. |
| `dimension` | `ResourceLocation` | `minecraft:overworld` | Target dimension ID (vanilla or modded). |
| `min_y` | `int` | `200` | Minimum altitude of the `OrbitalBuoyBlock` (forced to `>= 200`). |
| `energy_cost` | `int` | `50000` | Forge Energy (FE) consumed per launch. |
| `fuel_fluid` | `string` | `#matterworks_orbital:orbital_fuels` | Fluid ID or fluid `#tag`. |
| `fuel_amount_mb` | `int` | `250` | Required fuel volume (`0` to disable the fluid requirement). |
| `ascent_ticks` / `orbit_ticks` / `descent_ticks` | `int` | `80 / 100 / 80` | Durations of the 3 flight phases in ticks. |
| `beam_color` | `string \| int` | `#38BDF8` | RGB color of the laser beam and of the JEI/EMI frame. |
| `rolls` | `int` | `3` | Number of weighted rolls performed on landing. |
| `catalyst` | `object` | optional | `{ "item": "..." }` or `{ "tag": "..." }` + `"count"`. |
| `accepts_synergy_cargo` | `bool` | `false` | If `true`, food or a filled Bio-Capsule can replace the catalyst and comes back as a Space Ration or a Cosmic Bio-Capsule. Enabled for Low Orbit. On a tier with a `catalyst`, no effect on an item already used as a catalyst or as waste. A tier without a `catalyst` always accepts food or a filled Bio-Capsule. |
| `loot_table` | `array` | `[]` | `{ "item", "weight", "min_count", "max_count" }` entries. Fill it in: with no entry the flight brings back no tier loot. |

---

## 2. Exposed Tags (Datapack)

| Type | Tag | Default values | Usage |
| --- | --- | --- | --- |
| Block | `#matterworks_orbital:tether_casings` | `matterworks_orbital:tether_casing` | Valid blocks for the 5×5×3 base. |
| Item | `#matterworks_orbital:orbital_capsules` | `matterworks_orbital:orbital_capsule` | Capsules accepted in slot 0 of the Cargo Hatch. |
| Fluid | `#matterworks_orbital:orbital_fuels` | `minecraft:lava` | Liquid fuels accepted in the Cargo Hatch tank (`16,000 mB`). |

---

## 3. JSON Crafting Recipes (`data/matterworks_orbital/recipe/`)
- `tether_controller.json`
- `tether_casing.json`
- `energy_port.json`
- `cargo_hatch.json`
- `orbital_buoy.json`
- `orbital_capsule.json`
- `debris_net.json`
- `salvage_vintage_satellite.json`

---

## 4. KubeJS Integration (`OrbitalKubeJsCompat`)

When **KubeJS** is installed, `OrbitalCompatManager` exposes `OrbitalKubeJsCompat` (`@OptionalCompat(modId = "kubejs")`), which lets you add or remove tiers dynamically on the server side:

```js
// Example in server_scripts/orbital_tiers.js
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

## 5. JEI, EMI, GuideME, AE2 & Refined Storage Integrations

- **JEI (`OrbitalJeiPlugin`):** dedicated category `matterworks_orbital:orbital_extraction` showing the 3D rendering of the 5×5×3 base, the `Y >= min_y` tier, the dimension, the inputs (capsule, catalyst, fluid) and the weighted drops with their percentage per roll.
- **EMI (`OrbitalEmiPlugin`):** category `matterworks_orbital:orbital_extraction` with an interactive 3D widget (`Multiblock3DEmiWidget` — rotation + Y-slice), fluid inputs (`NeoForgeEmiStack`) and outputs with probabilities (`setChance`). The 5×5×3 base also appears automatically in the 3D tab of `matterworks_core`.
- **GuideME (`OrbitalGuideMeCompat`):** `matterworks_orbital:orbital_guide` manual (`assets/matterworks_orbital/guides/orbital/space_tether.md`) including an interactive 3D `<GameScene>` of the base and the buoy.
- **AE2 & Refined Storage:** `CargoHatchBE` exposes the item capabilities (insertion slots `0..1`, extraction slots `2..10`) and fluid capabilities through `AntiDupeTransactionGuard` (`IItemHandler` / `IFluidHandler` on `1.21.1`; `ResourceHandler<ItemResource>` / `ResourceHandler<FluidResource>` on `26.1.2` / `26.2` / `26.3`). Any forming, delivery, flight abort or dismantling immediately invalidates the capabilities of the hatch and its 6 neighbors (`OrbitalStorageCompat.invalidateHatchAndNeighbors`).
- **NeoForge 26.x note (`26.1.2` / `26.2` / `26.3`):** JEI (`29.54.0.123` / `30.48.0.244` / `31.25.0.136`) is compiled as `compileOnly`; `OrbitalGuideMeCompat` goes through Core's `IGuideMeCompat`, with no compile-time dependency on GuideME; the EMI module is not included on 26.x.

---

## 6. Orbital Pollution, Lost Parcels & Configuration (`0.3.0`)

### A. Orbital Disposal & Cleanup Rules (`data/<ns>/orbital_disposal/<id>.json`)
Lets you freely define the **FE bonus**, the **yield bonus** on the next flight (`next_mission_yield_bonus`), the pollution change (`pollution_delta`, negative = cleanup) and **several reward items, each with its own `%` chance** (`0.0` to `1.0`):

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
> **KubeJS:** `orbital.registerDisposalRuleFromJson('modpack:stone_dump', json)` and `orbital.removeDisposalRule(id)`.

### B. Lost Parcel Tables (`data/<ns>/lost_parcels/<id>.json`)
```json
{
  "entries": [
    { "item": "matterworks_orbital:lunar_cheese", "weight": 30, "min_count": 2, "max_count": 5 },
    { "item": "matterworks_orbital:vintage_satellite", "weight": 12, "min_count": 1, "max_count": 1 }
  ]
}
```
> **KubeJS:** `orbital.registerLostParcelTableFromJson('modpack:custom_parcels', json)`.

### C. Configuration (`config/matterworks_orbital-common.toml`)
- `kessler_syndrome`: `kesslerThreshold` (`100`), `kesslerMeteorIntervalTicks` (`120`), `kesslerDestroyBlocks` (`false`), `disposalBaseFeCost` (`2000`), `disposalCooldownTicks` (`40`).
- `lost_parcels`: `lostParcelChance` (`0.15`), `dropPodEventChance` (`0.08`).
- `atmospheric_fishing`: `atmosphericFishingIntervalTicks` (`100`), `atmosphericFishingFeCost` (`4000`), `atmosphericPhantomRadius` (`48.0`).
