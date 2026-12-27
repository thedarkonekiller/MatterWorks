# Changelog

Toutes les modifications notables de **MatterWorks** sont documentées dans ce fichier.

## [orbital 0.3.3] - 2026-12-25

### Changed
- **`Orbital` (`0.3.3` — `1.21.1`, `26.1.2`, `26.2`) — Animations HD & effets 3D dynamiques de la baie de lancement :**
  - **Textures HD 64×64 animées (16 frames, `interpolate: true`) :** flux plasma cyan ascendant + pulsation du cœur et des runes sur `tether_core.png`, onde inductive ambre/cuivre montant le long des 4 bobines supraconductrices + vague cyan dans les grilles sur `thruster_vent.png`, et respiration lumineuse cyan des 4 runes d'angle sur `tether_plinth.png`.
  - **Animations 3D dans `TetherControllerBER` :** double anneau gyroscopique contre-rotatif incliné autour du laser, 3 ondes électromagnétiques glissant de la lentille au foyer supérieur et 4 arcs plasma reliant les bobines cuivre au foyer central (vitesse, couleur et sens réactifs aux états *Bouée liée*, *Vol actif*, *Pêche Atmosphérique* et *Alerte Kessler*).
  - Export vérifié des 3 `.jar` `0.3.3` dans `RELEASE_JARS/`.

## [orbital 0.3.2] - 2026-12-25

### Changed
- **`Orbital` (`0.3.2` — `1.21.1`, `26.1.2`, `26.2`) — Correctif visuel, symétrie 4 angles & calage UV du multibloc `orbital_tether_formed` :**
  - **Nouvelles textures HD 64×64 dédiées (même style acier riveté / cuivre patiné vert-de-gris / rune cyan) :** `tether_beam.png` (poutre horizontale *tileable* complète haut+bas formant un cadre fermé tout autour, supprimant l'effet « U inversé » coupé), `tether_beam_cap.png` (embout d'angle miroir à onglet 45° continu avec `tether_beam`, zéro rivet tranché) et `tether_plinth.png` (socle d'angle encadré à rune orbitale cyan miroir, supprimant la bande laser blanche et l'anneau cuivre coupés sur les bords).
  - **Symétrie miroir complète des 4 angles & géométrie `orbital_tether_formed.json` :** orientation miroir des 4 embouts d'angle, des 4 socles de pied et des 4 bras stabilisateurs obliques à 45° (faces acier/cuivre symétriques sur les 4 côtés N/S/E/O), segmentation 3×16 px (densité texel 1:1) des 4 poutres supérieures et 4 ponts de base, fermeture du vide de 1 bloc sur les flancs est/ouest (`upper_gantry_west` / `upper_gantry_east` + rails cuivre) et élimination des 2 *z-fightings* (`energy_port` / `cargo_hatch`).
  - Export vérifié des 3 `.jar` `0.3.2` dans `RELEASE_JARS/` (correctif du script d'export qui avait repris l'archive `0.3.0` précédente).

## [terrarium 0.4.1] - 2026-12-25

### Changed
- **`Terrarium` (`0.4.1` — `1.21.1`, `26.1.2`, `26.2`) — Refonte visuelle complète du Terrarium assemblé & textures HD 64×64 animées :**
  - **Exosquelette affleurant (`TerrariumFrameBlock` + `ChronoGlassBlock`) :** suppression de l'ancien décalage entre poutres fines (`4.5..11.5`) et vitres pleines (`0..16`) ; `TerrariumFrame` devient un châssis solide plein 16×16 avec culling natif propre (zéro vitre flottante ni double-bordure parasites) et pont de confinement supérieur unifié (`terrarium_frame_deck.png`).
  - **Textures HD 64×64 animées (`.png` + `.png.mcmeta`) & surcouches émissives lumineuses :**
    - `BiosphereController` assemblé : **globe holographique émeraude 3D en rotation continue (16 frames)**, double anneau chrono-violet en orbite, ligne de scan verticale et LEDs de télémétrie animées dans les ouïes latérales.
    - `TerrariumFrame` : conduits d'énergie émeraude pulsants à onde progressive + nœuds de pont supérieur lumineux (`terrarium_frame_emissive` / `terrarium_frame_deck_emissive`).
    - `ChronoGlass` : verre cristallin teinté émeraude à **reflet holographique diagonal glissant** (`chrono_glass_center`) et joint de confinement émeraude/cuivre pulsant (`chrono_glass_edge`).
    - `CatalystInput` & `HarvestBus` : faces supérieures unifiées en pont industriel + **anneaux d'admission dorés pulsant vers l'intérieur** et **chevrons d'extraction cyan défilant vers le haut** (émissifs).
  - **Rendu 3D vivant dès l'assemblage (`BiosphereControllerBER`) :** projecteur climatique plafonnier à double anneau holographique contrarotatif + léger faisceau volumétrique, filaments de stase aux 4 angles intérieurs à paquets d'énergie ascendants, balayage bio-scanner horizontal discret et **hologramme de Biosphère en veille (`IDLE`)** (octaèdre émeraude + anneaux orbitaux) au centre tant qu'aucun biome n'est sélectionné.
  - Export des 3 `.jar` `0.4.1` dans `RELEASE_JARS/` et mise à jour de `docs/players/terrarium.md`.

## [gastronomy 0.3.1] - 2026-12-25

### Changed
- **`Gastronomy` (`0.3.1` — `1.21.1`, `26.1.2`, `26.2`) — Refonte complète du modèle 3D anatomique en Estomac & Bouche 3D animée :**
  - **Estomac anatomique 3D en forme de J (`gastronomic_reactor_formed.json` + texture HD 64×64 `stomach_organ.png`) :** remplacement de la cuve carrée/octogonale par un véritable organe digestif biomécanique asymétrique suspendu dans un harnais léger : **Fundus** bombé surélevé, **Grande Courbure** musculeuse à plis (*rugae*), **Petite Courbure** concave ouverte, **Antre & Sphincter Pylorique** cerclé de cuivre, **Duodénum** annelé relié à la `CrystallizerGland`, hublot de contrôle encastré et fenêtre bio-vitrée translucide révélant l'Acide Gastrique bouillonnant + bulles montantes + bolus nutritif en rotation.
  - **Respiration organique continue (`StomachCoreBER`) :** l'estomac entier respire et se contracte par ondes péristaltiques (ancré au sol à `Y = -1`), s'accélérant en digestion/Sugar Rush, ronflant en Crash Glycémique et spasmodique en Indigestion.
  - **Bouche 3D articulée animée (`gastronomic_peristaltic_pump.json`, `gastronomic_mouth_jaw_upper/lower.json`, `gastronomic_mouth_jaw_upper/lower_netherite.json` + texture HD 64×64 `stomach_mouth.png`) :** œsophage annelé pulsatile surmonté de deux mâchoires 3D articulées à dents 3D (ivoire par défaut, **crocs en Netherite forgée incandescents** dès l'installation de `netherite_teeth`) et d'une langue rose animée qui mâche activement en digestion, respire/claque au repos, pendouille en Crash Glycémique (`Zzz`) et a des haut-le-cœur en Indigestion.
  - **Toque de Chef Michelin 3D repositionnée :** perchée sur le dôme du Fundus pour laisser la bouche animée totalement dégagée.
  - Export des 3 `.jar` `0.3.1` dans `RELEASE_JARS/` et mise à jour de `docs/players/gastronomy.md`.

## [terrarium 0.4.0] - 2026-12-25

### Added
- **`Terrarium` (`0.4.0` — `1.21.1`, `26.1.2`, `26.2`) — Tapoter la Vitre, Biomes Glitchés Configurables & Synergies Orbital / Gastronomy :**
  - **Tapoter la Vitre (`ChronoGlassBlock` + `BiosphereControllerBE#handleGlassTap`) :** clic droit main vide sur n'importe quelle vitre `Chrono Glass` (cooldown 40 ticks) déclenchant une réaction par espèce : **Creeper** (fausse alerte feu d'artifice inoffensif), **Enderman** (se téléporte face à la vitre et fixe le joueur), **Warden** (mini onde sonique bloquée par la vitre), **Ender Dragon / Wither** (rugissement/grognement miniature + particules), autres mobs (sautillement + cœurs/notes).
  - **Biomes Glitchés / Hybridation 100 % Modpack-Dev (`BiomeHybridManager` / `BiomeHybridDefinition`) :** double couche Datapack (`data/<ns>/terrarium_hybrids/*.json`) + dossier config direct (`config/matterworks_terrarium/hybrids/*.json`) + commande `/matterworks_terrarium export_hybrids [overwrite]` + API KubeJS (`TerrariumKubeJsCompat.registerHybridJson` / `removeHybrid`). 3 hybrides par défaut (`nether_ocean_glitch`, `end_cherry_glitch`, `deep_lush_glitch`), remplacement esthétique partiel du plancher (sans altérer le remboursement exact 1:1), teinte d'aura glitchée et nouvel item **`Éclat de Réalité`** (`matterworks_terrarium:reality_shard`).
  - **Synergie Orbital × Terrarium (`Bio-Capsule` Cosmique) :** prise en charge native du tag `CosmicMutated` / `CosmicTier` sur `BioCapsuleItem` et `BiosphereControllerBE` (conservé à l'insertion et à l'extraction), mob flottant en faible gravité avec particules d'étoiles, anneau stellaire rotatif dans `BiosphereControllerBER` pour les boss cosmiques et loots bonus cosmiques (Poussière d'Étoile / Éclat de Réalité / Étoile du Nether).
  - **Synergie Gastronomy × Terrarium (Acide Gastrique → Mode Bioluminescent/Toxique) :** réservoir fluide interne `4 000 mB` acceptant `#c:gastric_acid` via pipes ou seau sur `CatalystInput` / `BiosphereController` → vitesse `+50 %`, aura vert néon dans `BiosphereControllerBER`, particules toxiques et chances de drops bonus (`gastronomic_crystal` / `slime_ball` / `glow_ink_sac`).
  - Texture HD 64×64 `reality_shard.png`, modèles `1.21.1` & `items/reality_shard.json` (`26.x`), traductions EN/FR, `docs/players/terrarium.md`, `docs/modpack-devs/terrarium.md`, `neuralbridge_tests/terrarium_ecosystem_cycle.json` et export des 3 `.jar` `0.4.0` dans `RELEASE_JARS/`.

## [gastronomy 0.3.0] - 2026-12-25

### Added
- **`Gastronomy` (`0.3.0` — `1.21.1`, `26.1.2`, `26.2`) — Réactions Digestives, Étoiles Michelin (1–3 ★), Upgrade « Dents en Netherite » & Synergie Orbital :**
  - **3 Réactions Digestives :** **Épicé** (`#matterworks_gastronomy:spicy_foods`) → **Rot de Feu** cuisant instantanément les items au sol (`RecipeType.SMELTING`) ; **Sucré** (`#matterworks_gastronomy:sugary_foods`) → **Sugar Rush** (vibration 3D BER + vitesse ×3 pendant 20 s) suivi d'un **Crash Glycémique** (`Zzz` 10 s) ; **Avarié** (`#matterworks_gastronomy:spoiled_foods`) → **Indigestion Explosive** (+150 mB acide + **Pépites Mal Digérées** `undigested_nugget` ouvrables avec rare diamant caché).
  - **Système d'Étoiles Michelin (1 à 3 ★) :** calculé depuis `DietMemory` (diversité + nutrition moyenne) → rendu 3D d'une **Toque de Chef** + 1 à 3 **étoiles dorées en orbite** dans `StomachCoreBER`, aura de Saturation (et Régénération à 3 ★), bonus rendement jusqu'à `+30 %` et production de **Cristaux Gastronomiques** (`gastronomic_crystal`).
  - **Upgrade « Dents en Netherite » (*Pica Industriel*) :** item `netherite_teeth` applicable au clic droit sur le `StomachCore` ou `MouthHopper` (remboursé atomiquement à la casse) permettant de mâcher outils/armures en lingots/pépites et de la **TNT** en `+1 000 mB` d'acide + cristaux + **Rot Cinétique** non-destructif (projection ≤ 12 blocs).
  - **Synergie Orbital × Gastronomy :** détection native des **Rations Spatiales Lyophilisées** (`FreezeDriedRation` / `matterworks_orbital:space_ration`) → immunité totale à l'indigestion dans `DietMemory`, comptage gastronomique unique vers 3 ★ Michelin, vitesse ×1,4 et rendement +25 %.
  - Textures HD 64×64, tags, recette, traductions EN/FR, `docs/players/gastronomy.md`, `docs/modpack-devs/gastronomy.md`, `neuralbridge_tests/gastronomy_digestion_cycle.json` et export des 3 `.jar` `0.3.0` dans `RELEASE_JARS/`.

## [orbital 0.3.0] - 2026-12-25

### Added
- **`Orbital` (`0.3.0` — `1.21.1`, `26.1.2`, `26.2`) — Pollution Orbitale / Syndrome de Kessler, Colis Perdus, Pêche Atmosphérique & Synergies Inter-Mods :**
  - **Décharge Orbitale & Syndrome de Kessler (`data/<ns>/orbital_disposal/*.json` + `OrbitalConfig`) :** règles JSON 100 % configurables définissant l'item/tag consommé, `pollution_delta`, le **bonus FE** (`fe_bonus`), le **bonus de rendement** cumulable (`next_mission_yield_bonus`) et une liste de **plusieurs items de récompense avec `%` de chance indépendant** (`rewards[]`). Au-delà du seuil (`kesslerThreshold`, défaut `100`), faisceau rouge alerte + pluie de météorites de cobble enflammées jusqu'à une mission de nettoyage (`matterworks_orbital:debris_net`).
  - **Colis Perdus (*Amazon Prime Orbital*, `data/<ns>/lost_parcels/*.json`) :** nouvel item `lost_parcel` ouvrable (tables JSON + KubeJS), loots WTF (`lunar_cheese` anti-gravité, `vintage_satellite` sonar radio/démontable) et événement rare de **Drop Pod** s'écrasant près de la base.
  - **Pêche Atmosphérique (Faisceau Inversé) :** bascule via bouton `[↑/↓]` du GUI (`ToggleTetherPolarityPayload`) ou signal Redstone → faisceau violet inversé capturant des **Éclairs en Bouteille** (`bottled_lightning`) par temps d'orage, aspirant les **Phantoms** la nuit et condensant des **Blocs de Nuage Solide** (`solid_cloud`, amortissent 100 % des chutes).
  - **Hooks Synergies Inter-Mods (zéro dépendance dure) :** **Orbital × Terrarium** (mutation de toute `matterworks_terrarium:bio_capsule` pleine en version **Cosmique** `CosmicMutated` dans l'escrow anti-duplication) et **Orbital × Gastronomy** (transformation d'aliments en **Ration Spatiale Lyophilisée** `space_ration` à saturation ×3 et marqueur `FreezeDriedRation`).
  - Textures HD 64×64, recettes, traductions EN/FR, `OrbitalKubeJsCompat`, `docs/players/orbital.md`, `docs/modpack-devs/orbital.md`, `neuralbridge_tests/orbital_tether_cycle.json` et export des 3 `.jar` `0.3.0` dans `RELEASE_JARS/`.

## [terrarium 0.3.0] - 2026-12-25

### Added
- **`Terrarium` (`0.3.0` — `1.21.1`, `26.1.2`, `26.2`) — Refonte Biomes 100 % JSON, Auto-Construction, Bio-Capsule Bidirectionnelle & Boss Miniaturisés :**
  - **63 biomes vanilla par défaut** (`data/matterworks_terrarium/terrarium_biomes/*.json` : 53 Overworld, 5 Nether, 5 End) + **double couche Modpack Devs** via `config/matterworks_terrarium/biomes/*.json` (surcharges, ajouts, `"enabled": false`, export via `/matterworks_terrarium export_biomes` ou `common.toml`).
  - **Nouveau GUI Catalogue (`BiosphereControllerScreen` 292×220) :** recherche, filtres par dimension (`All/OW/N/End`), icône/infobulle complète, checklist de soumission des blocs en temps réel, slot Soumission + bouton `[+]` (inventaire) + automatisation pipes (`CatalystInput`), slot Bio-Capsule + bouton `[↑]` (extraction), bouton `Reset` et Ponder `[?]`.
  - **Auto-construction animée couche par couche (`BiomeInteriorBuilder` / `BiomePalette`) :** dès 100 % des blocs soumis, construit de vrais blocs Minecraft (palette procédurale ou `custom_layers`) adaptés à la taille `5³..13³`, verrouillés anti-minage, avec nettoyage propre (y compris fluides) et remboursement exact 1:1 protégé anti-duplication.
  - **Bio-Capsule bidirectionnelle & Miniaturisation :** capture tous les mobs et boss (y compris `EnderDragonPart`, seuil PV & blacklist configurables dans `common.toml`), insertion (clic droit ou slot GUI) après construction du biome, extraction par Bio-Capsule vide (clic droit ou GUI) restaurant l'échelle d'origine. Mobs vivants miniaturisés via `Attributes.SCALE`, pacifiés et invincibles ; `EnderDragon` et `WitherBoss` rendus en diorama miniature animé BER (zéro Boss Bar).
  - **Verrouillage de casse si mob présent :** impossible de démonter un bloc du Terrarium tant qu'un mob est dedans (message clair ; bypass admin `Sneak + Créatif`).
  - **Mode Découverte optionnel & `Biome Scanner` :** nouvel item `matterworks_terrarium:biome_scanner` (recette + texture HD), option `requireBiomeDiscovery` (défaut `false`) et commandes `/matterworks_terrarium unlock|reset_discovery`.
  - Mise à jour JEI/EMI (`Ecosystem3DPreviewRenderer`), KubeJS, Ponder, localisation EN/FR, `docs/players/terrarium.md`, `docs/modpack-devs/terrarium.md`, `neuralbridge_tests/terrarium_ecosystem_cycle.json` et export des 3 `.jar` `0.3.0` dans `RELEASE_JARS/`.

## [core 0.3.0] - 2026-12-25

### Added
- **Portage complet `26.1.2` & `26.2` (Java 25) — parité totale avec `1.21.1` (`Core` `0.3.0`, `Orbital` `0.2.1`, `Gastronomy` `0.2.1`, `Terrarium` `0.2.1`) :**
  - **`Core` (`26.1.2` & `26.2`) :** portage du moteur Ponder 3D natif (`MatterWorksPonderScreen` via `GuiGraphicsExtractor` / `Matrix3x2fStack` / `MouseButtonEvent` + adaptation `Minecraft.getInstance().gui.setScreen(...)` sur `26.2`) et de `MatterWorksGuiTheme`, republié sur `mavenLocal`.
  - Synchronisation de tous les fichiers de langue EN/FR, recettes et export des **12 `.jar`** à jour dans `RELEASE_JARS/`.
- **`Core` (`0.3.0` — `1.21.1`) — Moteur Ponder 3D interactif natif & thème GUI partagé :**
  - Nouvelles classes `PonderStep`, `PonderScene`, `PonderRegistry` et `MatterWorksPonderScreen` (aucune dépendance externe) : caméra orbitale glisser-déposer + zoom molette, timeline multi-étapes cliquable (Lecture/Pause, Précédent/Suivant, Reset), apparition couche par couche, contours lumineux & labels 3D projetés et hook `EffectRenderer`.
  - Nouveau `MatterWorksGuiTheme` partagé pour les GUIs industriels des 3 multiblocs (jauges FE/fluide, barres de progression, badges et bouton `[?]` Ponder).
  - Republication `matterworks_core:0.3.0` dans `mavenLocal` et mise à jour de la dépendance dans `Orbital`, `Gastronomy` et `Terrarium` (`1.21.1`).

## [orbital 0.2.1] - 2026-12-25

### Added
- **Portage complet `26.1.2` & `26.2` (Java 25) — parité totale avec `1.21.1` (`Core` `0.3.0`, `Orbital` `0.2.1`, `Gastronomy` `0.2.1`, `Terrarium` `0.2.1`) :**
  - **`Orbital` / `Gastronomy` / `Terrarium` (`26.1.2` & `26.2`) :** portage des 3 GUIs (`ResourceHandlerSlot` + `IMenuTypeExtension` + `AbstractContainerScreen` 26.x), des 3 scènes Ponder interactives `[?]`, de la `Bio-Capsule` (`TagValueOutput` + `EntitySpawnRequest` sur `26.2` + sélecteur `items/bio_capsule.json`), de la refonte visuelle du Terrarium (`BiosphereControllerBER` avec `FULL_BRIGHT_LIGHT = 0x00F000F0`, plancher plein, poutres propres, contrôleur HD `biosphere_controller.png`) et du correctif modèle `gastronomic_reactor_formed.json` (`z=-15.95`).
  - Synchronisation de tous les fichiers de langue EN/FR, recettes et export des **12 `.jar`** à jour dans `RELEASE_JARS/`.

### Fixed
- **`Orbital` (`0.2.1` — `1.21.1`) — Chevauchement texte GUI (`TetherControllerScreen`) :** retrait des labels `Cap`/`Cat` qui empiétaient sur `Idle`/`0%`, remplacés par des infobulles au survol des slots vides (`Orbital Cargo Capsule` / `Catalyst` / `Catalyseur`).

## [gastronomy 0.2.1] - 2026-12-25

### Added
- **Portage complet `26.1.2` & `26.2` (Java 25) — parité totale avec `1.21.1` (`Core` `0.3.0`, `Orbital` `0.2.1`, `Gastronomy` `0.2.1`, `Terrarium` `0.2.1`) :**
  - **`Orbital` / `Gastronomy` / `Terrarium` (`26.1.2` & `26.2`) :** portage des 3 GUIs (`ResourceHandlerSlot` + `IMenuTypeExtension` + `AbstractContainerScreen` 26.x), des 3 scènes Ponder interactives `[?]`, de la `Bio-Capsule` (`TagValueOutput` + `EntitySpawnRequest` sur `26.2` + sélecteur `items/bio_capsule.json`), de la refonte visuelle du Terrarium (`BiosphereControllerBER` avec `FULL_BRIGHT_LIGHT = 0x00F000F0`, plancher plein, poutres propres, contrôleur HD `biosphere_controller.png`) et du correctif modèle `gastronomic_reactor_formed.json` (`z=-15.95`).
  - Synchronisation de tous les fichiers de langue EN/FR, recettes et export des **12 `.jar`** à jour dans `RELEASE_JARS/`.

### Fixed
- **`Gastronomy` (`0.2.1` — `1.21.1`) — Modèle manquant violet/noir (`gastronomic_reactor_formed.json`) :** `front_gland_acid_gauge_emissive` et `front_stomach_core_glow_lens` utilisaient `z=-16.08` (hors bornes Minecraft `[-16, 32]`), ce qui faisait échouer le baking du modèle composite. Ramenés à `z=-15.95` devant leurs supports reculés à `-15.8` (zéro Z-fighting, JSON validé `out-of-bounds=0`).

## [terrarium 0.2.1] - 2026-12-25

### Added
- **Portage complet `26.1.2` & `26.2` (Java 25) — parité totale avec `1.21.1` (`Core` `0.3.0`, `Orbital` `0.2.1`, `Gastronomy` `0.2.1`, `Terrarium` `0.2.1`) :**
  - **`Orbital` / `Gastronomy` / `Terrarium` (`26.1.2` & `26.2`) :** portage des 3 GUIs (`ResourceHandlerSlot` + `IMenuTypeExtension` + `AbstractContainerScreen` 26.x), des 3 scènes Ponder interactives `[?]`, de la `Bio-Capsule` (`TagValueOutput` + `EntitySpawnRequest` sur `26.2` + sélecteur `items/bio_capsule.json`), de la refonte visuelle du Terrarium (`BiosphereControllerBER` avec `FULL_BRIGHT_LIGHT = 0x00F000F0`, plancher plein, poutres propres, contrôleur HD `biosphere_controller.png`) et du correctif modèle `gastronomic_reactor_formed.json` (`z=-15.95`).
  - Synchronisation de tous les fichiers de langue EN/FR, recettes et export des **12 `.jar`** à jour dans `RELEASE_JARS/`.

### Fixed
- **`Terrarium` (`0.2.1` — `1.21.1`) — Texture du `BiosphereController` assemblé :** remplacement du placeholder plat `biosphere_controller_formed_front.png` dans `biosphere_controller_formed.json` par la texture HD `biosphere_controller.png` + `terrarium_frame.png` avec globe holographique émissif centré `[4,4..12,12]`.

## [orbital 0.2.0] - 2026-12-25

### Added
- **`Orbital` (`0.2.0` — `1.21.1`) — GUI `TetherController` & Scène Ponder 3D :**
  - Nouveau menu/écran serveur-autoritaire (`TetherControllerMenu` / `TetherControllerScreen`) : slots Capsule + Catalyseur, grille de sortie 3×3, jauges FE & carburant, badge bouée `Y >= 200`, phase/progression de vol et bouton `[?]` vers `OrbitalPonderScenes` (5 étapes avec faisceau laser et nacelle animée).

## [gastronomy 0.2.0] - 2026-12-25

### Added
- **`Gastronomy` (`0.2.0` — `1.21.1`) — GUI `StomachCore` & Scène Ponder 3D :**
  - Nouveau menu/écran serveur-autoritaire (`StomachCoreMenu` / `StomachCoreScreen`) : 3 slots d'entrée nourriture, grille minérale 3×3, jauge d'Acide Gastrique, barre de digestion teintée par nutriment, indicateur visuel des 5 derniers repas et bouton `[?]` vers `GastronomyPonderScenes` (5 étapes avec acide animé et orbe nutritif).

## [terrarium 0.2.0] - 2026-12-25

### Added
- **`Terrarium` (`0.2.0` — `1.21.1`) — Refonte visuelle, `Bio-Capsule`, GUI `BiosphereController` & Scène Ponder 3D :**
  - Nouvel item réutilisable et craftable **`Bio-Capsule`** (`matterworks_terrarium:bio_capsule`, textures `bio_capsule.png` / `bio_capsule_filled.png`) pour capturer n'importe quelle créature non-boss et la téléporter directement dans un Terrarium formé (clic droit sur `Chrono Glass` ou le contrôleur) avec `PersistenceRequired` et rescan immédiat.
  - Nouveau menu/écran serveur-autoritaire (`BiosphereControllerMenu` / `BiosphereControllerScreen`) : 4 slots catalyseurs, 18 slots récolte, jauge FE, taille/multiplicateur, compteur de mobs, progression et bouton `[?]` vers `TerrariumPonderScenes` (5 étapes expliquant le mini-biome et la `Bio-Capsule`).
  - Refonte visuelle du multibloc assemblé : plancher industriel plein (`terrarium_frame_floor.json` 0..16), poutres architecturales continues sans boutons pivotés à 45° (`terrarium_frame_connected.json` / `terrarium_frame_arm.json`), contrôleur formé encastré sans plan flottant (`biosphere_controller_formed.json`) et halo d'angle atmosphérique remplaçant le contour filaire debug dans `BiosphereControllerBER`.
  - Nouveau test NeuralBridge `neuralbridge_tests/terrarium_gui_ponder_and_bio_capsule.json`, mise à jour des docs joueurs/modpack-devs et clés bilingues EN/FR.
  - Export des 4 `.jar` `1.21.1` dans `RELEASE_JARS/`.

## [core 0.2.0] - 2026-12-25

### Added
- **`Core` (`0.2.0` — `1.21.1`, `26.1.2`, `26.2`) — Vue couche par couche interactive dans JEI (`MultiblockJeiCategory`) :**
  - Ajout des flèches **▲/▼** (rendu pixel-art net avec surbrillance au survol) et d'un badge cliquable (`ALL`/`TOUT` ou `X/Y`) dans l'onglet **Assemblage Multibloc** pour tous les multiblocs MatterWorks (`Core`, `Orbital`, `Gastronomy`, `Terrarium`).
  - Vue **complète assemblée** par défaut, navigation couche par couche depuis la base (`1/N` → `N/N`) via clic ou molette de la souris, état indépendant par multibloc et infobulles bilingues EN/FR.
  - Élargissement de la fiche JEI (`176×136`), ajustement dynamique des titres longs (réduction d'échelle + troncature `...` + infobulle complète) pour éviter le chevauchement avec l'icône du contrôleur, correction de l'ordre d'affichage des dimensions (`X×Z×Y`) et passage de la grille BOM à `9×2` slots centrés.
  - Nouvelles clés de traduction bilingues (`en_us.json` / `fr_fr.json`).

## [orbital 0.1.4] - 2026-12-25

### Fixed
- **`Orbital` (`0.1.4` — `1.21.1`, `26.1.2`, `26.2`) — Mise en page & textes longs JEI (`OrbitalTetherJeiCategory`) :**
  - Élargissement de la fiche (`184×136`) et repositionnement de l'en-tête des drops (`y=81`, couleur `#334155` lisible sur fond JEI) et des slots de sortie (`x=11 + col*18`, `y=94 + row*18`) pour supprimer le chevauchement avec l'aperçu 3D et les slots.
  - Ajout d'un cartouche sombre lisible derrière les infos du palier (`x=72..180, y=4..45`) et ajustement automatique + infobulle sur le nom du palier et la dimension pour éviter tout débordement à droite (ex. `Overworld Low Orbit`).
  - Mise à jour de la dépendance `matterworksCore = "0.2.0"` et export des `.jar` `Core 0.2.0` / `Orbital 0.1.4` dans `RELEASE_JARS/`.

## [gastronomy 0.1.5] - 2026-12-25

### Fixed
- **`Gastronomy` (`0.1.5` — `1.21.1`, `26.1.2`, `26.2`) — Glitches visuels & Z-fighting du multibloc 3×3×3 (`gastronomic_reactor_formed.json` + `StomachCoreBER`) :**
  - Réduction des volumes pivotés à 45° qui dépassaient de la façade : `vat_glass_octagonal_bulge_45` (`[-10..26]` → `[-6.8..22.8]`, ne traverse plus le hublot frontal `front_stomach_core_porthole`) et `base_octagonal_copper_skirt` (`[-11..27]` → `[-6.0..22.0]`, ne dépasse plus à travers la glande de cristallisation inférieure `front_crystallizer_gland_bay`).
  - Suppression du Z-fighting coplanaire sur les hublots émissifs (`front_stomach_core_glow_lens` décalé à `z=-16.08` avec UV 1:1 `[3.5, 3.5, 12.5, 12.5]`, `front_gland_acid_gauge_emissive` décalé à `z=-16.08` et rebranché sur `#gland` au lieu de `#core`), et entre `copper_hoop_lower` (`[-12.5..28.5]`) et `vat_glass_main_belly` (`minY=-4`).
  - Ajustement du volume liquide dynamique dans `StomachCoreBER` (`innerW` `0.96` → `0.84`, `minY` `-0.30` → `-0.24`, `maxRange` `1.46` → `1.38`) pour qu'aucune arête d'acide ne traverse les parois vitrées.

## [core 0.1.2] - 2026-12-25

### Fixed
- **Intégration GuideME complète sur les 4 mods (`Core` `0.1.2`, `Orbital` `0.1.3`, `Gastronomy` `0.1.4`, `Terrarium` `0.1.3` — `1.21.1`, `26.1.2`, `26.2`) :**
  - **`Core` :** Ajout du manuel interactif 3D `matterworks_core:core_guide` (`assets/matterworks_core/guides/core/index.md` avec `<GameScene>` 3×3×3 et `item_ids`), helpers `IGuideMeCompat#createGuideItem` / `registerGuide` dans `GuideMeCompatModule` et ajout du livre GuideME dans l'onglet créatif.
  - Synchronisation sur `1.21.1`, `26.1.2` (`guideme 26.1.17-beta`) et `26.2` (`guideme 26.2.2-alpha`), republication `Core` `0.1.2` sur `mavenLocal` et export des 12 `.jar` dans `RELEASE_JARS/`.

## [orbital 0.1.3] - 2026-12-25

### Fixed
- **Intégration GuideME complète sur les 4 mods (`Core` `0.1.2`, `Orbital` `0.1.3`, `Gastronomy` `0.1.4`, `Terrarium` `0.1.3` — `1.21.1`, `26.1.2`, `26.2`) :**
  - **`Orbital` / `Gastronomy` / `Terrarium` :** Enregistrement client-only sécurisé (anti-crash serveur dédié) des guides avec `GuideItemSettings` bilingues EN/FR, ajout des livres `Guides.createGuideItem(...)` dans les 4 onglets créatifs, enregistrement effectif de `matterworks_terrarium:guide` dans `MatterWorksTerrarium`, et ajout des `item_ids:` dans toutes les pages Markdown pour la touche **Maintenir G** (`OpenGuideHotkey`).
  - Synchronisation sur `1.21.1`, `26.1.2` (`guideme 26.1.17-beta`) et `26.2` (`guideme 26.2.2-alpha`), republication `Core` `0.1.2` sur `mavenLocal` et export des 12 `.jar` dans `RELEASE_JARS/`.

## [gastronomy 0.1.4] - 2026-12-25

### Fixed
- **Intégration GuideME complète sur les 4 mods (`Core` `0.1.2`, `Orbital` `0.1.3`, `Gastronomy` `0.1.4`, `Terrarium` `0.1.3` — `1.21.1`, `26.1.2`, `26.2`) :**
  - **`Orbital` / `Gastronomy` / `Terrarium` :** Enregistrement client-only sécurisé (anti-crash serveur dédié) des guides avec `GuideItemSettings` bilingues EN/FR, ajout des livres `Guides.createGuideItem(...)` dans les 4 onglets créatifs, enregistrement effectif de `matterworks_terrarium:guide` dans `MatterWorksTerrarium`, et ajout des `item_ids:` dans toutes les pages Markdown pour la touche **Maintenir G** (`OpenGuideHotkey`).
  - Synchronisation sur `1.21.1`, `26.1.2` (`guideme 26.1.17-beta`) et `26.2` (`guideme 26.2.2-alpha`), republication `Core` `0.1.2` sur `mavenLocal` et export des 12 `.jar` dans `RELEASE_JARS/`.

## [terrarium 0.1.3] - 2026-12-25

### Fixed
- **Intégration GuideME complète sur les 4 mods (`Core` `0.1.2`, `Orbital` `0.1.3`, `Gastronomy` `0.1.4`, `Terrarium` `0.1.3` — `1.21.1`, `26.1.2`, `26.2`) :**
  - **`Orbital` / `Gastronomy` / `Terrarium` :** Enregistrement client-only sécurisé (anti-crash serveur dédié) des guides avec `GuideItemSettings` bilingues EN/FR, ajout des livres `Guides.createGuideItem(...)` dans les 4 onglets créatifs, enregistrement effectif de `matterworks_terrarium:guide` dans `MatterWorksTerrarium`, et ajout des `item_ids:` dans toutes les pages Markdown pour la touche **Maintenir G** (`OpenGuideHotkey`).
  - Synchronisation sur `1.21.1`, `26.1.2` (`guideme 26.1.17-beta`) et `26.2` (`guideme 26.2.2-alpha`), republication `Core` `0.1.2` sur `mavenLocal` et export des 12 `.jar` dans `RELEASE_JARS/`.

## [orbital 0.1.2] - 2026-12-25

### Added
- **Textures HD 64×64 complètes (`0.1.2` — `1.21.1`, `26.1.2`, `26.2`) :**
  - **`Orbital` :** Nouvelles textures 64×64 RGBA `item/starlight_dust.png` et `item/orbital_alloy_scrap.png` + branchement dans `models/item/`.
  - Incrémentation SemVer `0.1.1` -> `0.1.2` (`Orbital`, `Gastronomy`, `Terrarium`) et export dans `RELEASE_JARS/`.

## [gastronomy 0.1.2] - 2026-12-25

### Added
- **Textures HD 64×64 complètes (`0.1.2` — `1.21.1`, `26.1.2`, `26.2`) :**
  - **`Gastronomy` :** Remplacement des placeholders 16×16 par des textures HD 64×64 pour `block/crystallizer_gland.png` et `item/gastric_acid_bucket.png` (RGBA).
  - Incrémentation SemVer `0.1.1` -> `0.1.2` (`Orbital`, `Gastronomy`, `Terrarium`) et export dans `RELEASE_JARS/`.

## [terrarium 0.1.2] - 2026-12-25

### Added
- **Textures HD 64×64 complètes (`0.1.2` — `1.21.1`, `26.1.2`, `26.2`) :**
  - **`Terrarium` :** Remplacement des placeholders 16×16 par des textures HD 64×64 pour `block/catalyst_input.png` et `block/harvest_bus.png`.
  - Incrémentation SemVer `0.1.1` -> `0.1.2` (`Orbital`, `Gastronomy`, `Terrarium`) et export dans `RELEASE_JARS/`.

## [core 0.1.1] - 2026-12-25

### Fixed
- **Tous les mods (`0.1.1` — `1.21.1`, `26.1.2`, `26.2`) — Modèles JSON & Textures HD 64×64 :**
  - **`Core` :** Branchement des modèles `industrial_casing`, `multiblock_io_port`, `calibration_controller`, `architect_wrench` et `holo_visor` sur les textures HD `matterworks_core:*` (remplacement des placeholders vanilla `minecraft:*`).
  - Incrémentation SemVer `0.1.0` -> `0.1.1` sur les 12 sous-projets, republication `Core` dans `mavenLocal` et export des 12 `.jar` dans `RELEASE_JARS/`.

## [orbital 0.1.1] - 2026-12-25

### Fixed
- **Tous les mods (`0.1.1` — `1.21.1`, `26.1.2`, `26.2`) — Modèles JSON & Textures HD 64×64 :**
  - **`Orbital` :** Branchement des modèles `tether_controller`, `tether_casing`, `cargo_hatch`, `energy_port`, `orbital_buoy`, `orbital_buoy_linked` et `orbital_capsule` sur les textures HD `matterworks_orbital:*` / `matterworks_core:*`.
  - Incrémentation SemVer `0.1.0` -> `0.1.1` sur les 12 sous-projets, republication `Core` dans `mavenLocal` et export des 12 `.jar` dans `RELEASE_JARS/`.
- **`Orbital` (`1.21.1`, `26.1.2`, `26.2`) — GuideME MDX (`space_tether.md`) :** Remplacement des commentaires HTML (`<!-- ... -->`) par la syntaxe MDX (`{/* ... */}`) dans `assets/matterworks_orbital/guides/orbital/space_tether.md` pour corriger l'erreur de parsing `ParseException: Unexpected character '!'` au chargement des ressources.

## [gastronomy 0.1.1] - 2026-12-25

### Fixed
- **Tous les mods (`0.1.1` — `1.21.1`, `26.1.2`, `26.2`) — Modèles JSON & Textures HD 64×64 :**
  - **`Gastronomy` :** Branchement de `stomach_core`, `stomach_core_formed` et `mouth_hopper` sur les textures HD 64×64 (`stomach_core.png`, `mouth_hopper.png`).
  - Incrémentation SemVer `0.1.0` -> `0.1.1` sur les 12 sous-projets, republication `Core` dans `mavenLocal` et export des 12 `.jar` dans `RELEASE_JARS/`.

## [terrarium 0.1.1] - 2026-12-25

### Fixed
- **Tous les mods (`0.1.1` — `1.21.1`, `26.1.2`, `26.2`) — Modèles JSON & Textures HD 64×64 :**
  - **`Terrarium` :** Branchement de `biosphere_controller` sur les textures HD 64×64 (`biosphere_controller.png`, `terrarium_frame.png`).
  - Incrémentation SemVer `0.1.0` -> `0.1.1` sur les 12 sous-projets, republication `Core` dans `mavenLocal` et export des 12 `.jar` dans `RELEASE_JARS/`.

## [terrarium 0.1.0] - 2026-12-25

### Added
- **Portage complet `Terrarium-26.1.2` (`26.1.2.130`) et `Terrarium-26.2` (`26.2.0.95`) — Java 25 :**
  - Copie intégrale de `src/main/resources/` (`assets/matterworks_terrarium/` avec vitre connectée `chrono_glass`, `terrarium_frame` connecté, textures 64×64 et `data/matterworks_terrarium/ecosystems/`) en conservant `pack_format: 48`.
  - Migration des APIs NeoForge 26.x (`Identifier`, `isClientSide()`, `InteractionResult`, `sendOverlayMessage`, `propagatesSkylightDown(BlockState)`, `updateShape` avec `LevelReader`/`ScheduledTickAccess`, `affectNeighborsAfterRemoval`, `AddServerReloadListenersEvent`, `ValueInput`/`ValueOutput`, `ItemStacksResourceHandler`/`SimpleEnergyHandler` + `Transaction`, `SimpleJsonResourceReloadListener<JsonElement>` avec `ExtraCodecs.JSON`, `new BlockEntityType<>(...)`, `BuiltInRegistries.ENTITY_TYPE.wrapAsHolder(...).is(tag)`).
  - Portage de `BiosphereControllerBER` (`BlockEntityRenderer<T, S>` + `SubmitNodeCollector`, `ShapeRenderer.renderShape` en `26.1.2` et `collector.submitShapeOutline` en `26.2`), `Ecosystem3DPreviewRenderer` (`GuiGraphicsExtractor#item`) et `MatterWorksTerrariumClient` (`StandaloneModelKey`).
  - Compatibilité optionnelle `compileOnly` activée pour **JEI** (`29.54.0.123` / `30.48.0.244`) avec `GuiGraphicsExtractor` ; module EMI omis sur `26.x` (absent du cache local pour `26.1.2`/`26.2`).
  - Builds Gradle vérifiés (`BUILD SUCCESSFUL`) pour `Terrarium-26.1.2` (17 s) et `Terrarium-26.2` (15 s).
- **Modèles 3D JSON Blockbench / Immersive Engineering & Rendu de Transformation (`1.21.1`) :**
  - **`Terrarium-1.21.1` :** Connectivité 6-directions sur `TerrariumFrameBlock` avec modèles connectés fins acier/cuivre/émeraude (`models/block/terrarium_frame_connected.json`, `terrarium_frame_arm.json`, `terrarium_frame_floor.json`), vitres `chrono_glass` sans bordures internes calées sur la texture HD 64×64 (`chrono_glass.png`) et console 3D `biosphere_controller_formed.json`.
- **Textures HD 64×64 `Terrarium-1.21.1` (`assets/matterworks_terrarium/textures/`) :**
  - Blocs (`block/biosphere_controller.png` seamless avec sphère topographique holographique `#10D982`/`#A855F7`, `block/terrarium_frame.png` seamless à rainures émeraude et raccords cuivre biseautés, `block/chrono_glass.png` RGBA cadre acier 3 px + coins boulonnés + liseré `#10D982` 1 px + vitre transparente ~93 % à reflets diagonaux) et item (`item/biome_scanner.png` RGBA alpha binaire 0/255) en pixel art 64×64 net (style Botania + Thermal Series + Mekanism).
- **MatterWorks Terrarium (`Terrarium-1.21.1`) — Le Biome en Bouteille (`matterworks_terrarium` 0.1.0) :**
  - Multibloc creux modulable de **`5×5×5` jusqu'à `13×13×13`** (`BiosphereControllerBlock/BE`, `TerrariumFrameBlock`, `ChronoGlassBlock` vitre connectée transparente 6-directions, `CatalystInputBlock/BE`, `HarvestBusBlock/BE`) héritant de `AbstractMultiblockControllerBlock/BE` et protégé par `AntiDupeTransactionGuard`.
  - Simulation d'écosystème serveur optimisée : scan du volume intérieur `(N-2)³` (blocs + entités vivantes) uniquement à l'activation et toutes les **100 ticks**, attribution automatique de `PersistenceRequired`, protection intégrale anti-griefing/anti-explosion/anti-téléportation (`TerrariumHabitatTracker` + `TerrariumMobProtectionEvents` pour Enderman, Creeper, Ghast, Blaze, Wither), et accélération linéaire selon la taille (`5×5×5 = ×1.0` jusqu'à `13×13×13 = ×4.0`).
  - Écosystèmes configurables par Datapack JSON (`data/matterworks_terrarium/ecosystems/` : **Overworld Lush**, **Nether Fortress**, **End Void**) avec synchronisation client `SyncEcosystemsPayload` et escrow catalyseur anti-duplication.
  - Intégrations optionnelles : onglets dédiés **JEI** (`TerrariumJeiPlugin`) et **EMI** (`TerrariumEmiPlugin`) avec diorama 3D rotatif/interactif de l'écosystème requis + drops pondérés, manuel 3D **GuideME** (`<GameScene>`), API + schéma JSON **KubeJS** (`TerrariumKubeJsCompat`), et extraction automatique **AE2** / **Refined Storage** sur le `HarvestBus` (`TerrariumStorageCompat`).
  - Documentation (`docs/players/terrarium.md`, `docs/modpack-devs/terrarium.md`) et scénario NeuralBridge (`neuralbridge_tests/terrarium_ecosystem_cycle.json`, incluant le test de bris de vitre pendant la récolte).

## [gastronomy 0.1.0] - 2026-12-25

### Added
- **Portage complet `Gastronomy-26.1.2` (`26.1.2.130`) et `Gastronomy-26.2` (`26.2.0.95`) — Java 25 :**
  - Copie intégrale de `src/main/resources/` (`assets/matterworks_gastronomy/` avec textures 64×64, fluide animé `gastric_acid_still.png` + `.mcmeta`, modèles 3D et `data/matterworks_gastronomy/nutrient_recipes/`), dépendance `matterworks_core` dans `neoforge.mods.toml`.
  - Migration des APIs NeoForge 26.x (`Identifier`, `InteractionResult`, `propagatesSkylightDown(BlockState)`, `affectNeighborsAfterRemoval`, `AddServerReloadListenersEvent`, `ValueInput`/`ValueOutput`, `ItemStacksResourceHandler`/`FluidStacksResourceHandler` + `Transaction`, `SimpleJsonResourceReloadListener<JsonElement>` avec `ExtraCodecs.JSON`, `new BlockEntityType<>(...)`, `DataComponents.FOOD` seul dans `FoodNutritionUtil`).
  - Portage des renderers `StomachCoreBER` et `PeristalticPipeBER` (`BlockEntityRenderer<T, S>` + `SubmitNodeCollector` + `StandaloneModelKey`), et de `IClientFluidTypeExtensions.modifyFogColor(..., Vector4f)`.
  - Compatibilité optionnelle `compileOnly` activée pour **JEI** (`29.54.0.123` / `30.48.0.244`) avec `GuiGraphicsExtractor` ; `GastronomyGuideMeCompat` basculé en réflexion ; module EMI omis sur `26.x`.
  - Builds Gradle vérifiés (`BUILD SUCCESSFUL`) pour `Gastronomy-26.1.2` (31 s) et `Gastronomy-26.2` (38 s).
- **Modèles 3D JSON Blockbench / Immersive Engineering & Rendu de Transformation (`1.21.1`) :**
  - **`Gastronomy-1.21.1` :** Modèle composite 3D `models/block/gastronomic_reactor_formed.json` (cuve centrale 3×3×3 vitrée bombée translucide avec armature en cuivre rivetée à 22.5°/45°), pompe péristaltique supérieure animée (`models/block/gastronomic_peristaltic_pump.json`) pulsant par onde sinusoïdale dans `StomachCoreBER`, et niveau interne dynamique du fluide `gastric_acid` synchronisé en temps réel selon le remplissage.
- **Textures HD 64×64 `Gastronomy-1.21.1` (`assets/matterworks_gastronomy/textures/`) :**
  - Blocs (`block/stomach_core.png` seamless, `block/mouth_hopper.png`, `block/peristaltic_pipe.png` seamless RGBA translucide avec anneaux cuivre tous les 16 px) et fluide animé (`block/gastric_acid_still.png` 64×256 en 4 frames empilées + `block/gastric_acid_still.png.mcmeta` `interpolate: true, frametime: 3`) en pixel art 64×64 net (style biomécanique Create / Alex's Caves, acier sombre / cuivre / vert acide `#84FF2E`).
- **MatterWorks Gastronomy (`Gastronomy-1.21.1`) — La Centrale Digestive (`matterworks_gastronomy` 0.1.0) :**
  - Multibloc **3×3×3** (`StomachCoreBlock/BE`, `MouthHopperBlock/BE`, `PeristalticPipeBlock/BE`, `CrystallizerGlandBlock/BE`) héritant de `AbstractMultiblockControllerBlock/BE` et protégé par `AntiDupeTransactionGuard`.
  - Fluide **`GastricAcid`** (`GastricAcidFluidType`, source/flowing, bloc liquide, `gastric_acid_bucket`, tag `#c:gastric_acid`) + rendu animé translucide des tuyaux péristaltiques (`PeristalticPipeBER`) qui gonflent par onde sinusoïdale et changent de couleur selon le nutriment en transit, complété par `StomachCoreBER`.
  - Lecture native des Data Components alimentaires 1.21.1 (`DataComponents.FOOD` + fallback NeoForge `FoodNutritionUtil`, compatibilité automatique Farmer's Delight / Pam's) et mémoire anti-spam des **5 derniers plats** (`DietMemory`) : **Indigestion** (`-80 %` vitesse + particules vertes) si répétition, **Régime Équilibré** (`+50 %` rendement minerais & `GastricAcid`) si alternance ≥ 3 plats différents.
  - Recettes configurables par Datapack JSON (`data/matterworks_gastronomy/nutrient_recipes/`, 7 profils par défaut) avec synchronisation client `SyncNutrientRecipesPayload`.
  - Intégrations optionnelles : onglets dédiés **JEI** (`GastronomyJeiPlugin`) et **EMI** (`GastronomyEmiPlugin`) pour les conversions nutriments → minerais + `GastricAcid`, manuel 3D **GuideME** (`<GameScene>`), API + schéma JSON **KubeJS** (`GastronomyKubeJsCompat`), et bus I/O compatibles **AE2** / **Refined Storage** (`GastronomyStorageCompat`).
  - Documentation (`docs/players/gastronomy.md`, `docs/modpack-devs/gastronomy.md`) et scénario NeuralBridge (`neuralbridge_tests/gastronomy_digestion_cycle.json`).

## [orbital 0.1.0] - 2026-12-25

### Added
- **Portage complet `Orbital-26.1.2` (`26.1.2.130`) et `Orbital-26.2` (`26.2.0.95`) — Java 25 :**
  - Copie intégrale de `src/main/resources/` (`assets/matterworks_orbital/` modèles 3D, textures HD 64×64 et `data/matterworks_orbital/orbital_tiers/`), dépendance requise `matterworks_core` dans `neoforge.mods.toml`.
  - Migration des APIs NeoForge 26.x (`Identifier`, `InteractionResult`, `propagatesSkylightDown(BlockState)`, `affectNeighborsAfterRemoval`, `BreakBlockEvent`, `AddServerReloadListenersEvent`, `ValueInput`/`ValueOutput`, `ItemStacksResourceHandler`/`FluidStacksResourceHandler`/`SimpleEnergyHandler` + `Transaction`, `SimpleJsonResourceReloadListener<JsonElement>` avec `ExtraCodecs.JSON`, `BlockEntityType` avec `Set.of(...)`, `EntityType.Builder.build(ResourceKey)`).
  - Portage des renderers `TetherControllerBER` (faisceau laser `BeaconRenderer.submitBeaconBeam` + noyau contre-rotatif) et `SpacePodRenderer` (`EntityRenderState` + `SubmitNodeCollector` + `StandaloneModelKey`).
  - Compatibilité optionnelle `compileOnly` activée pour **JEI** (`29.54.0.123` / `30.48.0.244`) ; `OrbitalGuideMeCompat` basculé en réflexion ; module EMI non inclus sur 26.x (artefact absent pour 26.1.2/26.2).
  - Builds Gradle vérifiés (`BUILD SUCCESSFUL`) pour `Orbital-26.1.2` et `Orbital-26.2`.
- **Modèles 3D JSON Blockbench / Immersive Engineering & Rendu de Transformation (`1.21.1`) :**
  - **`Orbital-1.21.1` :** Modèle composite 3D `models/block/orbital_tether_formed.json` (socle 5×5×3 en acier biseauté, 4 bras stabilisateurs obliques 45°, bobines supraconductrices en cuivre, anneau focaliseur cyan émissif `"shade": false` + `block_light: 15`, UV calés sur les textures 64×64), faisceau laser vertical animé (`RenderType.beaconBeam` + noyau additif contre-rotatif) montant jusqu'à `Y=319` dans `TetherControllerBER`, et modèle 3D multi-éléments `models/block/space_pod.json` avec 4 propulseurs + panaches plasma dans `SpacePodRenderer`.
- **Textures HD 64×64 `Orbital-1.21.1` (`assets/matterworks_orbital/textures/`) :**
  - Blocs (`block/tether_core.png` seamless, `block/thruster_vent.png` seamless, `block/orbital_buoy.png`) et item alpha transparent (`item/space_pod_capsule.png`, RGBA binaire 0/255) en pixel art 64×64 net (style Mekanism + Ad Astra + Immersive Engineering, palette acier sombre / cuivre / cyan `#38BDF8`).
- **MatterWorks Orbital (`Orbital-1.21.1`) — L'Ascenseur Spatial (`matterworks_orbital` 0.1.0) :**
  - Multibloc **5×5×3** (`TetherControllerBlock/BE`, `TetherCasingBlock`, `EnergyPortBlock/BE` FE, `CargoHatchBlock/BE` items/fluides) étendant `AbstractMultiblockControllerBlock/BE` et protégé par `AntiDupeTransactionGuard`.
  - Liaison faisceau laser vertical sans blocs intermédiaires jusqu'à `OrbitalBuoyBlock/BE` (`Y >= 200`), rendu du faisceau et modèle 3D unifié dans `TetherControllerBER`, et entité visuelle pure `SpacePodEntity` (`SpacePodRenderer`) montant en orbite puis redescendant livrer les ressources.
  - Protection anti-duplication de vol (`OrbitalBuoyTracker` en `EventPriority.HIGHEST`, `missionFinalized`, `inFlightEscrow`) : interruption idempotente sans duplication ni loot fantôme si la bouée ou le socle est cassé en plein vol.
  - Paliers configurables par Datapack JSON (`data/matterworks_orbital/orbital_tiers/` : Overworld Basse/Haute, Nether, End + support natif des dimensions moddées) avec synchronisation client `SyncOrbitalTiersPayload`.
  - Intégrations optionnelles : onglets dédiés **JEI** (`OrbitalJeiPlugin`) et **EMI** (`OrbitalEmiPlugin`) avec structure 3D + drops pondérés, manuel 3D **GuideME** (`<GameScene>`), API + schéma JSON **KubeJS** (`OrbitalKubeJsCompat`), et accès natif **AE2** / **Refined Storage** sur le `CargoHatch`.
  - Documentation (`docs/players/orbital.md`, `docs/modpack-devs/orbital.md`) et scénario NeuralBridge (`neuralbridge_tests/orbital_tether_cycle.json`).

## [core 0.1.0] - 2026-12-25

### Added
- **Synchronisation & Portage complet `Core-26.1.2` (`26.1.2.130`) et `Core-26.2` (`26.2.0.95`) (`publishToMavenLocal`) :**
  - Copie des textures HD 64×64 (`assets/matterworks_core/textures/block/` & `item/`), des blockstates `formed=false/true` et du modèle 3D composite `calibration_frame_formed.json`.
  - Ajout de `MultiblockProperties` et `MultiblockPartBlock` (adaptés à `propagatesSkylightDown(BlockState)` sur MC 26.x).
  - Mise à jour de `CoreBlocks` (`industrial_casing` / `multiblock_io_port` `.noOcclusion()`), `MultiblockIOPortBlock` (`RenderShape.INVISIBLE` quand `FORMED`), `AbstractMultiblockControllerBE` (`hidesMemberBlocksWhenFormed()`, particules `ELECTRIC_SPARK`/`END_ROD` étendues, `getRenderBounds().inflate(1.25)`) et `MultiblockControllerBER` (animation mécanique `ASSEMBLING` 50 ticks avec double onde de balayage et échelle anisotrope, API `ShapeRenderer` en `26.1.2` et `submitShapeOutline` en `26.2`).
  - Publication locale vérifiée (`BUILD SUCCESSFUL` + `publishToMavenLocal`) pour `Core-26.1.2` et `Core-26.2`.
- **Modèles 3D JSON Blockbench / Immersive Engineering & Rendu de Transformation (`1.21.1`) :**
  - **`Core-1.21.1` :** Ajout de `MultiblockProperties.FORMED` + `MultiblockPartBlock` (masquage automatique `RenderShape.INVISIBLE` des blocs individuels du patron à l'état `FORMED` via `AbstractMultiblockControllerBE`, désactivable par `hidesMemberBlocksWhenFormed()`), support multi-couches `neoforge:composite` (`cutout` + `translucent`) dans `MultiblockControllerBER`, rotation Y dynamique `0/90/180/270°`, frustum culling étendu `getRenderBoundingBox()` et animation progressive `ASSEMBLING` 50 ticks (onde mécanique d'échelle/translation + double scan + particules `ELECTRIC_SPARK` / `END_ROD`).
- **Textures HD 64×64 `Core-1.21.1` (`assets/matterworks_core/textures/`) :**
  - Blocs (`block/machine_casing.png` seamless tileable et `block/io_bus.png`) et items alpha transparents (`item/architect_wrench.png` et `item/holo_visor.png`) en pixel art 64×64 net (Nearest-Neighbor, style Create + Immersive Engineering).
- **Portage `Core-26.1.2` (`26.1.2.130`) et `Core-26.2` (`26.2.0.95`) — Java 25 :**
  - Migration complète du noyau `matterworks_core` vers NeoForge 26.x (`Identifier`, `BreakBlockEvent`, `affectNeighborsAfterRemoval`, `ValueInput`/`ValueOutput`, `ResourceHandler`/`EnergyHandler`, `BlockEntityRenderer<T, S>` + `SubmitNodeCollector`, `StandaloneModelKey`, `GuiGraphicsExtractor`, `Equippable`).
  - Adaptation spécifique `Core-26.2` pour `GhostBlockRenderer` et `MultiblockControllerBER` (`SubmitNodeStorage`, `FeatureRenderDispatcher.renderAllFeatures`, `submitShapeOutline`).
  - Compatibilité optionnelle `compileOnly` activée pour **JEI** (`29.54.0.123` / `30.48.0.244`) et **Curios** (`15.0.1+26.1.2` / `16.0.1+26.2`) ; module EMI non inclus sur 26.x (absent du cache pour 26.1.2/26.2).
- **MatterWorks Core (`Core-1.21.1`) — Noyau multibloc complet (`matterworks_core` 0.1.0) :**
  - `AntiDupeTransactionGuard` + wrappers `GuardedItemHandler`, `GuardedFluidHandler`, `GuardedEnergyStorage` : verrou mutex non-réentrant, époques d'invalidation, transactions simulées atomiques et `DismantleToken` anti-duplication (hoppers, pipes, AE2, Refined Storage).
  - `MultiblockPattern`, `BlockMatcher`, `MultiblockRotation` (Y : 0°/90°/180°/270°), `MultiblockPatternRegistry`, `MultiblockStructureTracker` (`EventPriority.HIGHEST`) et `AbstractMultiblockControllerBE` (validation serveur toutes les 40 ticks, animation `ASSEMBLING` 50 ticks + particules/sons, modèle 3D unifié `FORMED` via `MultiblockControllerBER`).
  - Blocs & items de base : `architect_wrench`, `holo_visor` (casque vanilla + Curios `head`), `industrial_casing`, `multiblock_io_port`, `calibration_controller` (Châssis de Calibration 3×3×3).
  - `GhostBlockRenderer` + `GhostPlacementClientHandler` + `PlaceGhostBlockPayload` : rendu de blocs fantômes translucides et pose assistée sécurisée côté serveur.
  - Couche de compatibilité optionnelle (`@OptionalCompat` / `CompatManager`) pour **JEI** (`@JeiPlugin`), **EMI** (`@EmiEntrypoint`, onglet multibloc 3D interactif rotation + Y-slice), **GuideME**, **KubeJS**, **AE2**, **Refined Storage** et **Curios**.
  - Documentation (`docs/players/core.md`, `docs/modpack-devs/core.md`) et scénario NeuralBridge (`neuralbridge_tests/core_multiblock_assembly.json`).
- Initialisation des 12 sous-projets Gradle NeoForge (ModDevGradle `2.0.151`, Gradle `9.9.4`) :
  - `Core-1.21.1`, `Core-26.1.2`, `Core-26.2` (`matterworks_core`, publication `mavenLocal` incluse).
  - `Orbital-1.21.1`, `Orbital-26.1.2`, `Orbital-26.2` (`matterworks_orbital`).
  - `Gastronomy-1.21.1`, `Gastronomy-26.1.2`, `Gastronomy-26.2` (`matterworks_gastronomy`).
  - `Terrarium-1.21.1`, `Terrarium-26.1.2`, `Terrarium-26.2` (`matterworks_terrarium`).
- Configuration des dépendances locales (`mavenLocal()` + `flatDir` vers `../Core-<version>/build/libs`) et des blocs de dépendances optionnelles commentées (`jei`, `emi`, `guideme`, `kubejs`, `ae2`, `refinedstorage`, `curios`).
