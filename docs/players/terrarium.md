# MatterWorks Terrarium — Guide Joueur (Biomes Auto-Construits & Bio-Capsules)

**MatterWorks Terrarium** (`matterworks_terrarium` `0.5.0`) permet de simuler **n'importe quel biome vanilla (63 biomes Overworld, Nether et End)** dans une enceinte vitrée modulable (`5×5×5` à `13×13×13`) qui **construit automatiquement le mini-biome** dès que vous soumettez les blocs requis !

---

## 1. Blocs & Items

| Élément | Rôle |
| --- | --- |
| **Biosphere Controller** (`biosphere_controller`) | Cœur du Terrarium. Placé au centre de l'arête inférieure avant. Ouvre le catalogue de biomes et l'établi de soumission. |
| **Terrarium Frame** (`terrarium_frame`) | Forme le **plancher complet** et les **12 arêtes** du cube creux. |
| **Chrono Glass** (`chrono_glass`) | Vitre **connectée transparente** formant les **4 parois latérales** et le **plafond**. |
| **Catalyst Input** (`catalyst_input`) | Placé à **droite** du contrôleur quand vous regardez la façade (`-1, 0, 0`). Reçoit l'**énergie FE**, les **blocs à soumettre** (via tuyaux/hoppers en phase de collecte) et les **catalyseurs** en production. |
| **Harvest Bus** (`harvest_bus`) | Placé à **gauche** du contrôleur quand vous regardez la façade (`+1, 0, 0`). Expose les ressources récoltées en **extraction seule** (Hoppers, tuyaux, **AE2**, **Refined Storage**). |
| **Bio-Capsule** (`bio_capsule`) | Capture n'importe quel mob vivant **ou Boss** (Warden, Wither, Ender Dragon), l'insère dans un Terrarium construit et permet de **le ressortir à tout moment** avec une capsule vide. |
| **Biome Scanner** (`biome_scanner`) | Analyse le biome où vous vous trouvez et le débloque sur votre profil joueur (requis si `requireBiomeDiscovery = true` dans la config). |

> Des bus `Catalyst Input` ou `Harvest Bus` supplémentaires peuvent également être intégrés dans le plancher (`y = 0`).

---

## 2. Assemblage Modulable (`5×5×5` à `13×13×13`)

1. Posez le **Biosphere Controller** face à vous.
2. *(Optionnel)* Utilisez **Shift + Clic droit (main vide)** sur le contrôleur non formé pour faire défiler la taille cible (`5×5×5` à `13×13×13`).
3. Faites un **Clic droit avec la Clé d'Architecte** (`matterworks_core:architect_wrench`) pour projeter les blocs fantômes (`Holo Visor` compatible).
4. **Laissez l'intérieur vide !** Un bloc ou un coffre oublié à l'intérieur ressort devant le contrôleur au début de la construction du biome. Complétez le cadre, le plancher, les bus et fermez les faces + le toit en `Chrono Glass`. Le contrôleur détecte la taille et assemble le Terrarium (50 ticks).

### Multiplicateur de Vitesse selon la Taille

| Taille du Cube | Volume Intérieur | Multiplicateur de Vitesse |
| --- | --- | --- |
| `5×5×5` | `3×3×3` (27 blocs) | **×1.00** |
| `7×7×7` | `5×5×5` (125 blocs) | **×1.75** |
| `9×9×9` | `7×7×7` (343 blocs) | **×2.50** |
| `11×11×11` | `9×9×9` (729 blocs) | **×3.25** |
| `13×13×13` | `11×11×11` (1331 blocs) | **×4.00** |

---

## 3. Choisir un Biome, Soumettre les Blocs & Auto-Construction

1. Ouvrez le GUI du **Biosphere Controller** (clic droit).
2. Dans le **Catalogue de Biomes (panneau gauche)**, filtrez par recherche ou par dimension (`All / OW / N / End`) parmi les **63 biomes vanilla** (et biomes modpack). Survolez un biome pour voir son coût en FE/t, ses blocs requis et son mob (les récoltes sont listées dans JEI, ou EMI en 1.21.1), puis cliquez pour le sélectionner. Chaque biome fourni demande son mob et un catalyseur par cycle : sans le mob, rien n'est récolté.
3. **Soumettez les blocs requis** :
   - Déposez les blocs dans le **slot de Soumission** du GUI,
   - OU cliquez sur le bouton **`[+]`** pour soumettre automatiquement les blocs correspondants depuis votre inventaire,
   - OU automatisez l'envoi via tuyaux / hoppers dans le **Catalyst Input**.
4. À **100 % soumis**, le Terrarium **construit automatiquement le mini-biome** couche par couche à l'intérieur (vrais blocs adaptés à la taille du cube, protégés contre le minage).
5. **Changer ou réinitialiser (`Reset`) :** nettoie proprement le mini-biome (y compris eau/lave, sans inondation) et **vous rembourse exactement les blocs soumis**, ainsi que le catalyseur engagé dans le cycle en cours.
6. **Récolte pleine :** quand les 18 cases sont pleines, ou que la récolte d'un cycle fini n'y tient pas, la machine s'arrête et **ne consomme plus d'énergie**. Elle repart dès qu'il y a de la place.

---

## 4. Insérer & Sortir Mobs et Boss (`Bio-Capsule`)

- **Capture :** Clic droit avec une **Bio-Capsule vide** sur n'importe quel mob ou Boss (y compris les hitbox de l'Ender Dragon).
- **Insertion (une fois le biome construit) :**
  - Clic droit avec la Bio-Capsule pleine sur la vitre `Chrono Glass`, le cadre ou le contrôleur, **OU** déposez-la dans le **slot Bio-Capsule** du GUI.
  - Le Terrarium vérifie que le mob correspond au biome choisi.
  - Les mobs vivants (Mouton, Enderman, Ghast, Warden, Axolotl, Gardien...) sont **miniaturisés dynamiquement** pour tenir dans le cube, rendus **invincibles** (zéro noyade/suffocation/dégâts), **pacifiés** et bloqués en anti-grief/anti-TP.
  - L'**Ender Dragon** (biome The End) passe en **diorama miniature animé** (zéro Boss Bar, zéro bug de collision) en conservant l'intégralité de ses données NBT. Le **Wither** aussi, dans la **vallée des âmes**, à la place du Ghast : un seul des deux à la fois. Tous deux gardent le vrai modèle du jeu, avec ses animations.
  - Le **Warden** reste visible : il ne s'enterre pas tant qu'il est enfermé. Une fois relâché, il se comporte de nouveau comme d'habitude.
- **Extraction :**
  - Clic droit avec une **Bio-Capsule vide** sur n'importe quel bloc du Terrarium, **OU** déposez une capsule vide dans le slot Bio-Capsule du GUI, **OU** cliquez sur le bouton **`[↑]`**.
  - Le mob retrouve immédiatement sa **taille réelle d'origine** dans la capsule !
  - Si le mob portait un cavalier, celui-ci reste dans le monde.
- **Sécurité anti-perte :** Tant qu'un mob est présent à l'intérieur, **aucun bloc du Terrarium ne peut être cassé** (un message vous invite à retirer le mob avec une Bio-Capsule vide ; `Sneak + Créatif` reste disponible en administration). Les pistons ne déplacent pas non plus les blocs d'un Terrarium assemblé.
- **Si la machine se défait malgré tout** (commande, autre mod) : un mob vivant reprend sa taille et redevient mortel. Un boss reste dans le contrôleur : faites un clic droit dessus avec une Bio-Capsule vide pour le récupérer.

---

## 5. Automatisation & Intégrations

- **JEI** (EMI en 1.21.1 seulement) : onglet **Biomes du Terrarium** avec blocs requis, mob, catalyseur, FE/t et probabilités de récolte. L'aperçu 3D du biome n'existe qu'en 1.21.1 ; en 26.x, c'est une vignette d'icônes.
- **Ponder 3D natif (`[?]`) & GuideME :** Scène interactive 5 étapes dans le GUI et manuel 3D intégré.
- **AE2 / Refined Storage :** Connectez un **ME Import Bus / Storage Bus** (AE2) ou **Importer / External Storage** (Refined Storage) sur le **Harvest Bus** pour extraire les récoltes, et un **ME Export Bus** + câble FE sur le **Catalyst Input**.

---

## 6. Nouveautés Terrarium `0.4.0` : Tapoter la Vitre, Biomes Glitchés & Synergies Inter-Mods

- **Tapoter la Vitre (`Chrono Glass`) :** faites un clic droit (main vide) sur une vitre d'un Terrarium habité pour taquiner son occupant :
  - **Creeper** (seulement avec un biome ajouté par datapack, config ou KubeJS) : sifflement d'amorçage et gerbe de particules de feu d'artifice, sans explosion.
  - **Mini-Enderman :** se téléporte collé à la vitre face à vous en poussant un cri aigu.
  - **Mini-Warden :** lance un micro-boom sonique qui fait vibrer le verre.
  - **Ender Dragon :** grondement et particules violettes. **Wither** : cri et flammes d'âme. **Autres mobs :** petit saut, cœurs et notes.
- **Biomes Glitchés (Hybridation) :** injectez un catalyseur instable (ex. **Fruit de Chorus** sur Océan / Nether / Cerisier / End, ou **Éclat d'Écho** sur Abîmes / Grottes Luxuriantes) par clic droit sur le Contrôleur / `Catalyst Input` ou via les slots catalyseurs :
  - Le mini-biome mute visuellement (surface/accents glitchés + aura colorée) sans jamais affecter le remboursement 1:1 de vos blocs d'origine.
  - Accélère la récolte (`×1,35` à `×1,50`) et ajoute des drops d'anomalies exclusifs dont l'**Éclat de Réalité** (`matterworks_terrarium:reality_shard`).
- **Synergie Orbital × Terrarium (`Bio-Capsule` Cosmique) :** insérez une **Bio-Capsule** revenue d'orbite (`★ Muté Cosmique`) → gravité réduite / flottaison stellaire pour les mobs vivants, **halo d'étoiles rotatif** autour des Boss Dioramas, drops stellaires rares (`starlight_dust` / `ender_pearl` / `reality_shard`), et le statut cosmique est intégralement préservé si vous ressortez le mob !
- **Synergie Gastronomy × Terrarium (Acide Gastrique → Mode Bioluminescent / Toxique) :** pompez de l'**Acide Gastrique** (`#c:gastric_acid`, par tuyau, AE2/RS ou seau sur `Catalyst Input`, réservoir `4 000 mB`) → aura verte néon + particules bioluminescentes, **+50 % vitesse de récolte** et drops bioluminescents/toxiques bonus (`50 mB`/cycle).
- **Rendu & Textures Animées (`0.4.1`) :** dès l'assemblage, l'exosquelette affleurant s'anime (conduits d'énergie émeraude pulsants, globe holographique 3D rotatif sur le Contrôleur, anneaux d'admission dorés sur `Catalyst Input`, chevrons cyan défilants sur `Harvest Bus`, reflets chrono glissants sur `Chrono Glass`) et un **projecteur climatique plafonnier + hologramme de biosphère en veille** illuminent l'intérieur avant même le choix du biome.
