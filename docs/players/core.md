# MatterWorks Core — Guide Joueur

**Mod ID :** `matterworks_core` (NeoForge `1.21.1`, `26.1.2`, `26.2`)  
Noyau commun de la suite **MatterWorks** (*Orbital*, *Gastronomy*, *Terrarium*). Il fournit le moteur d'assemblage multibloc 3D, la projection holographique assistée et la protection anti-duplication des bus d'entrée/sortie.

---

## 1. Outils de Construction Guidée

### Clé d'Architecte (`matterworks_core:architect_wrench`)
- **Tenir en main (principale ou secondaire) :** affiche les blocs fantômes translucides des contrôleurs multiblocs actifs à proximité.
- **Clic droit sur un contrôleur :** active/désactive la projection fantôme, ou démarre immédiatement l'assemblage si tous les blocs sont déjà en place.
- **Maj + Clic droit sur un contrôleur :** fait pivoter la projection sur l'axe **Y** (`0°`, `90°`, `180°`, `270°`).
- **Clic droit en visant un bloc fantôme :** déclenche la **pose assistée sécurisée** (consomme le bloc correspondant dans votre inventaire côté serveur).

### Lunettes Holo-Visor (`matterworks_core:holo_visor`)
- Équipables dans l'emplacement **Casque** vanilla **ou** dans l'emplacement **Tête (`head`) de Curios** si Curios est installé.
- Active automatiquement la vision des blocs fantômes **les mains libres** dans un rayon de 32 blocs.
- Permet la pose assistée au clic droit tout en tenant vos blocs de construction ou d'autres outils.

### Codes couleur des Blocs Fantômes
- **Cyan translucide :** bloc manquant à placer.
- **Contour cyan/vert vif :** bloc fantôme actuellement ciblé par le réticule (prêt pour la pose assistée).
- **Boîte rouge pulsante :** bloc incorrect ou obstruction empêchant l'assemblage.

---

## 2. Fonctionnement des Multiblocs

Tous les multiblocs MatterWorks suivent un cycle de vie en trois étapes :
1. **`UNFORMED` (Non formé) :** posez le contrôleur et suivez la projection fantôme. Le serveur vérifie automatiquement la structure toutes les **40 ticks** (2 secondes), quelle que soit la rotation horizontale Y (`0°/90°/180°/270°`).
2. **`ASSEMBLING` (Assemblage — 50 ticks / 2,5 s) :** une vague de particules énergétiques balaye la structure de bas en haut avec des effets sonores mécaniques pendant la matérialisation holographique. Les bus I/O restent verrouillés durant cette phase.
3. **`FORMED` (Formé) :** la structure adopte son **modèle 3D unifié** (style *Immersive Engineering*) et active ses ports I/O (Items, Fluides, Énergie FE).

> **Sécurité :** si un bloc de la structure est cassé, tous les ports I/O sont immédiatement verrouillés avant la libération des items pour éviter toute perte ou duplication avec les entonnoirs, tuyaux, AE2 ou Refined Storage.

---

## 3. Multibloc de Référence : Châssis de Calibration (3×3×3)

Matériaux requis :
- `1×` **Contrôleur de Châssis de Calibration** (`matterworks_core:calibration_controller`)
- `1×` **Port I/O Multibloc** (`matterworks_core:multiblock_io_port`)
- `24×` **Châssis Industriel** (`matterworks_core:industrial_casing`, ou tout bloc du tag `#matterworks_core:multiblock_casings`)

Structure par couche (de bas en haut) :
- **Couche Y=0 (Base) :** anneau 3×3 de Châssis Industriels avec le **Port I/O** au centre.
- **Couche Y=1 (Milieu) :** anneau creux (centre en air) avec le **Contrôleur** au milieu de la façade avant.
- **Couche Y=2 (Toit) :** dalle pleine 3×3 de Châssis Industriels.

---

## 4. Intégrations Optionnelles (JEI, EMI, Curios, GuideME)

- **EMI :** onglet dédié **Assemblage Multibloc 3D** (`matterworks_core:multiblock_assembly`) avec aperçu 3D interactif — *Clic gauche* pour pivoter (+45°), *Clic droit* pour inspecter couche par couche (Y-slice).
- **JEI :** catégorie **Assemblage Multibloc** (`matterworks_core:multiblock_assembly`) avec rendu 3D rotatif, vue assemblée complète par défaut, flèches **▲/▼** et molette pour inspecter chaque couche individuellement (`ALL` / `Couche X/Y`), badge cliquable pour revenir à la vue complète, titre ajusté avec infobulle complète et liste des matériaux (BOM).
- **Curios :** les lunettes `holo_visor` sont automatiquement reconnues dans le slot `head`.
- **AE2 & Refined Storage :** connectez directement vos Storage Bus / External Storage / Import-Export Bus sur les `multiblock_io_port`.
