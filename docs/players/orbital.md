# MatterWorks Orbital — Guide Joueur (L'Ascenseur Spatial)

**Mod ID :** `matterworks_orbital` (NeoForge `1.21.1` / `26.1.2` / `26.2`, requiert `matterworks_core`)  
L'**Ascenseur Spatial** extrait automatiquement des ressources spatiales, planétaires et dimensionnelles en reliant un socle industriel 5×5×3 au sol à une **Bouée Relais Orbitale** placée en haute altitude (`Y >= 200`).

---

## 1. Construction du Socle Multibloc (5×5×3)

### Matériaux requis
- `1×` **Contrôleur d'Ascenseur Spatial** (`matterworks_orbital:tether_controller`)
- `54×` **Blindage d'Ascenseur Spatial** (`matterworks_orbital:tether_casing`, ou tout bloc `#matterworks_orbital:tether_casings`)
- `1×` **Port Énergétique FE** (`matterworks_orbital:energy_port`)
- `1×` **Trappe Cargo** (`matterworks_orbital:cargo_hatch`)
- `1×` **Bouée Relais Orbitale** (`matterworks_orbital:orbital_buoy`)

### Structure couche par couche
1. **Couche Y=0 (Base 5×5) :** dalle pleine 5×5 en Blindage avec le **Port Énergétique FE** sur le milieu du flanc gauche (ouest) et la **Trappe Cargo** sur le milieu du flanc droit (est).
2. **Couche Y=1 (Baie de lancement) :** anneau périphérique 5×5 entourant un puits central vide 3×3, avec le **Contrôleur** centré sur la façade avant.
3. **Couche Y=2 (Anneau émetteur) :** anneau périphérique 5×5 autour du puits central vide 3×3.

> **Astuce :** faites un clic droit sur le Contrôleur avec la **Clé d'Architecte** (`matterworks_core:architect_wrench`) ou portez les **Lunettes Holo-Visor** pour projeter les blocs fantômes et utiliser la pose assistée (rotation Y `0°/90°/180°/270°` avec *Maj + Clic droit*).

Une fois complet, le socle lance son animation d'assemblage **50 ticks** puis adopte son **modèle 3D unifié**.

---

## 2. Placement de la Bouée Orbitale et Faisceau Laser

1. Repérez la colonne verticale au **centre exact** du socle 5×5×3 (2 blocs derrière le Contrôleur).
2. Dégagez intégralement cette colonne : **aucun bloc intermédiaire** ne doit obstruer le passage du faisceau.
3. Placez la **Bouée Relais Orbitale** (`matterworks_orbital:orbital_buoy`) sur cette colonne à une altitude **`Y >= 200`** (plus l'altitude est élevée, plus vous débloquez de paliers riches, ex. `Y >= 280` dans l'Overworld).
4. Dès la liaison établie, la bouée s'illumine (`linked=true`) et un **faisceau laser vertical** relie le socle à la bouée.

---

## 3. Lancement des Capsules et Récupération des Ressources

1. **Énergie (FE) :** connectez vos câbles FE sur le **Port Énergétique FE** (`energy_port`).
2. **Entrées (Trappe Cargo `cargo_hatch`) :**
   - **Capsules Cargo Orbitales** (`matterworks_orbital:orbital_capsule`) — consommées à chaque vol réussi.
   - **Catalyseur du palier** (ex. Lingot de cuivre en Orbite Basse, Éclat d'améthyste en Orbite Haute, Bâton de Blaze dans le Nether, Œil de l'End dans l'End).
   - **Carburant liquide** (`#matterworks_orbital:orbital_fuels`, par défaut **Lave**, injectable par tuyau, AE2/RS ou clic droit au seau sur la Trappe Cargo).
3. **Cycle de vol :** dès que les ressources requises sont réunies, une nacelle visuelle **`SpacePodEntity`** décolle le long du faisceau laser, disparaît en orbite pendant l'extraction, puis redescend se poser dans la baie et dépose les ressources extraites dans les **9 slots de sortie** de la Trappe Cargo.
4. **Automatisation :** connectez directement des **Hoppers**, **tuyaux**, **AE2** (Storage Bus / Import-Export Bus) ou **Refined Storage** (External Storage / Importer / Exporter) sur la Trappe Cargo.
   - Les bus d'exportation poussent automatiquement capsules, catalyseurs et carburant dans les entrées.
   - Les bus d'importation / hoppers extraient uniquement les ressources produites dans les sorties.

---

## 4. Paliers par Défaut & Intégrations

| Palier | Dimension | Altitude min. | Énergie FE | Carburant | Catalyseur |
| --- | --- | --- | --- | --- | --- |
| **Orbite Basse** | `minecraft:overworld` | `Y >= 200` | `50 000 FE` | `250 mB` | `1×` Lingot de cuivre |
| **Orbite Haute** | `minecraft:overworld` | `Y >= 280` | `180 000 FE` | `500 mB` | `2×` Éclat d'améthyste |
| **Couronne du Nether** | `minecraft:the_nether` | `Y >= 200` | `140 000 FE` | `500 mB` | `1×` Bâton de Blaze |
| **Vide Orbital de l'End** | `minecraft:the_end` | `Y >= 200` | `320 000 FE` | `1 000 mB` | `1×` Œil de l'End |

- **Interface graphique (GUI) & Ponder 3D :** faites un clic droit sur le **Contrôleur d'Ascenseur Spatial** pour ouvrir le GUI industriel (slots Capsule / Catalyseur, grille de sorties 3×3, jauges FE & Carburant, statut de la bouée et progression du vol). Cliquez sur le bouton **`[?]`** en haut à droite pour ouvrir le **tutoriel 3D interactif (Ponder)** (rotation libre à la souris, zoom à la molette, étape par étape).
- **JEI / EMI :** consultez l'onglet **Extraction Orbitale** pour visualiser la structure 3D, les coûts (cartouche haute lisibilité ajusté aux noms longs), et les pourcentages exacts de chaque drop par palier et dimension. L'onglet **Assemblage Multibloc** (JEI) permet d'inspecter le socle 5×5×3 couche par couche avec les flèches **▲/▼** et la molette.
- **GuideME :** un manuel interactif 3D (`matterworks_orbital:orbital_guide`) est disponible lorsque GuideME est installé.
- **Sécurité anti-duplication :** si la bouée ou un bloc du socle est cassé en plein vol, la mission s'interrompt instantanément, la nacelle visuelle est supprimée et la capsule/catalyseur en transit est restituée une seule fois sans générer de loot fantôme.

---

## 5. Nouveautés Orbital `0.3.0` : Pollution, Colis Perdus, Pêche Atmosphérique & Synergies

- **Pollution Orbitale & Syndrome de Kessler :** insérez des déchets (`#c:cobblestones`, `#minecraft:dirt`, `netherrack`, ou tout item configuré par le modpack) dans le slot **Catalyseur** pour les éjecter en orbite contre un **bonus FE**, un **bonus de rendement** sur le prochain vol et des récompenses aléatoires. Au-delà du seuil de pollution (défaut `100`), le faisceau passe au rouge et déclenche une **pluie de météorites de cobble enflammées** autour du socle ! Envoyez un **Filet de Nettoyage Orbital** (`matterworks_orbital:debris_net`) pour dépolluer (`-60`) et récolter des débris rares.
- **Colis Perdus (*Amazon Prime Orbital*) :** chaque vol réussi a une chance de ramener un **Colis Spatial Perdu** (`matterworks_orbital:lost_parcel`) — clic droit pour déballer des récompenses improbables (**Fromage Lunaire** anti-gravité, **Vieux Satellite de Villageois** sonar/démontable, débris rares). Un **Drop Pod** parasite peut aussi s'écraser près de votre base !
- **Pêche Atmosphérique (Faisceau Inversé) :** cliquez sur le bouton **`[↑/↓]`** dans le GUI (ou appliquez un signal Redstone sur le Contrôleur) pour inverser la polarité du faisceau en violet :
  - **Par temps d'orage :** capture des **Éclairs en Bouteille** (`matterworks_orbital:bottled_lightning`, invocables au clic droit).
  - **La nuit :** attire et broie automatiquement les **Phantoms** à portée en membranes + poussière stellaire.
  - **Ciel clair / pluie :** condense des **Blocs de Nuage Solide** (`matterworks_orbital:solid_cloud`, amortissent 100 % des chutes et font rebondir).
- **Synergies Inter-Mods :**
  - **Orbital × Terrarium :** placez une **Bio-Capsule** pleine (`matterworks_terrarium:bio_capsule`) dans le slot Catalyseur lors d'un vol standard sans catalyseur requis → elle revient **Mutée / Cosmique** (`CosmicMutated`) avec aura stellaire et effets cosmiques dans le Terrarium !
  - **Orbital × Gastronomy :** envoyez n'importe quel plat comestible en orbite → il revient en **Ration Spatiale Lyophilisée** (`matterworks_orbital:space_ration`, saturation ×3 et immunisée contre l'indigestion dans `DietMemory`).
