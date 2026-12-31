# MatterWorks Gastronomy — Guide Joueur (La Centrale Digestive)

**MatterWorks Gastronomy** (`matterworks_gastronomy`) — disponible en **`1.21.1`**, **`26.1.2`**, **`26.2`** et **`26.3`** — introduit **La Centrale Digestive**, un multibloc bio-industriel **3×3×3** héritant du moteur de `matterworks_core` qui digère n'importe quel aliment en **minerais cristallisés** et en fluide **Acide Gastrique (`GastricAcid`)**.

---

## 1. Blocs de la Centrale Digestive

| Bloc | ID | Rôle |
| --- | --- | --- |
| **Cœur Stomacal** | `matterworks_gastronomy:stomach_core` | Contrôleur 3×3×3 (validation auto 40 ticks, animation 50 ticks, ouvre l'interface au clic droit). |
| **Trémie Buccale** | `matterworks_gastronomy:mouth_hopper` | Bus d'entrée nourriture (clic droit, chute d'items au-dessus, hoppers, tuyaux, AE2, Refined Storage). |
| **Tuyau Péristaltique** | `matterworks_gastronomy:peristaltic_pipe` | Conduit translucide animé qui **gonfle par onde péristaltique** et **change de couleur** selon le nutriment en transit. |
| **Glande de Cristallisation** | `matterworks_gastronomy:crystallizer_gland` | Bus de sortie des minerais cristallisés (items) et du fluide **Acide Gastrique** (`GastricAcid`, seau / tuyaux / AE2 / RS). |

---

## 2. Assemblage 3×3×3

Matériaux requis (**27 blocs**) :
- **1×** `StomachCoreBlock` (`C`)
- **1×** `MouthHopperBlock` (`M`)
- **1×** `CrystallizerGlandBlock` (`G`)
- **24×** `PeristalticPipeBlock` (`P`)

### Plan par couche (vue de dessus, façade avant vers le haut)

| Couche Y = -1 (Base) | Couche Y = 0 (Milieu) | Couche Y = +1 (Sommet) |
| --- | --- | --- |
| `P G P` | `P C P` | `P P P` |
| `P P P` | `P P P` | `P M P` |
| `P P P` | `P P P` | `P P P` |

1. Posez le **Cœur Stomacal** (`C`), puis cliquez droit avec la **Clé d'Architecte** (`matterworks_core:architect_wrench`) pour afficher les **Ghost Blocks**.
2. Shift + Clic droit avec la clé fait pivoter le motif (0° / 90° / 180° / 270°).
3. Une fois les 27 blocs posés, l'animation d'assemblage de **50 ticks** démarre automatiquement et fusionne la structure en **estomac anatomique 3D en forme de J** (fundus bombé, grande/petite courbure, sphincter pylorique, duodénum relié à la glande, fenêtre vitrée d'acide gastrique, œsophage pulsatile et **bouche 3D articulée à mâchoires & langue animées**).

---

## 3. Fonctionnement & Compatibilité Universelle

La Centrale Digestive lit directement les **Data Components natifs (`minecraft:food`)** de chaque aliment :
- **Nutrition** (points de faim) et **Saturation** sont lus automatiquement pour les aliments vanilla et tous les mods culinaires (**Farmer's Delight**, **Pam's HarvestCraft**, **Croptopia**, etc.) sans configuration manuelle.
- Jetez des aliments sur la **Trémie Buccale** ou branchez un hopper / bus AE2 / Refined Storage.
- Récupérez les minerais et l'**Acide Gastrique** (`GastricAcid`, 16 000 mB) depuis la **Glande de Cristallisation** (clic droit main vide pour les minerais, seau vide pour l'acide, ou extraction automatique par tuyaux / AE2 / RS).
- **Videz l'acide régulièrement :** un plat ne se termine que si tout son acide tient dans la cuve. Sinon la machine s'arrête, l'écran affiche « Cuve pleine » et le plat attend. Elle repart dès qu'il y a assez de place. Rien n'est perdu.
- **Le récipient du plat est rendu :** le bol d'un ragoût ou la bouteille du miel sort par la glande avec les minerais.

---

## 4. Mémoire des 5 Plats : Régime Équilibré vs Indigestion

Le Cœur Stomacal mémorise les **5 derniers plats consommés** :

| État métabolique | Condition | Effet | Indice visuel |
| --- | --- | --- | --- |
| **Normal** | 1 à 2 plats distincts sans répétition | Vitesse `100 %` · Rendement `100 %` | Bulles digestives standard |
| **Régime Équilibré** | Alternance d'au moins **3 plats différents** sans répétition consécutive | **+50 % rendement** (minerais + `GastricAcid`) | Particules émeraude + onde péristaltique vive |
| **Indigestion** | Répétition consécutive du même plat (ou ≥ 3 fois le même plat sur 5) | **-80 % vitesse** (5× plus lent) | **Particules vertes** + spasmes lents vert acide dans les tuyaux |

> **Conseil d'automatisation :** Alternez en boucle au moins 3 plats variés (ex. Steak, Pain, Saumon cuit) via un distributeur séquentiel, AE2 ou Refined Storage pour maintenir **+50 % de rendement** en continu.

---

## 5. Interface Graphique (GUI) & Ponder 3D

- Faites un clic droit (main vide) sur le **Cœur Stomacal** pour ouvrir le **GUI industriel** : 3 slots d'entrée nourriture, grille de sortie minérale 3×3, jauge d'**Acide Gastrique**, barre de digestion colorée par nutriment et indicateur visuel des **5 derniers repas** (`Normal` / `Équilibré +50%` / `Indigestion -80%`).
- Cliquez sur le bouton **`[?]`** en haut à droite du GUI pour lancer le **tutoriel 3D interactif (Ponder)** présentant la structure 3×3×3 couche par couche, le flux péristaltique et la mécanique de variété alimentaire.

---

## 6. Sécurité Anti-Duplication

En cas de casse d'un bloc de la structure pendant la digestion, `AntiDupeTransactionGuard` verrouille immédiatement tous les bus I/O (`MouthHopper` et `CrystallizerGland`) et invalide les caches hoppers / AE2 / Refined Storage avant tout drop.

> **Attention :** casser le **Cœur Stomacal** rend tous les objets, mais **l'acide de la cuve est perdu**. Videz-la d'abord.

---

## 7. Nouveautés Gastronomy `0.3.0` : Réactions Digestives, Étoiles Michelin, Dents en Netherite & Synergie Orbital

- **3 Réactions Digestives :**
  - **Épicé / Chaud (`#matterworks_gastronomy:spicy_foods` : Poudre de Blaze, Crème de Magma, Boule de feu, piments moddés) → *Rot de Feu* :** crache des flammes qui **cuisent instantanément les items au sol** (`RecipeType.SMELTING`) et enflamment 3 s tout être vivant autour du réacteur, joueurs compris (accroupissez-vous pour l'éviter).
  - **Overdose de Sucre (`#matterworks_gastronomy:sugary_foods` : Gâteau, Miel, Cookie, Tarte, Sucre) → *Sugar Rush + Crash Glycémique* :** au bout de 3 doses sucrées (ou 1 Gâteau / Miel), le réacteur vibre en 3D et tourne à **×3 vitesse** pendant 20 s, puis fait un **Crash Glycémique** de 10 s (pause + ronflements `Zzz`).
  - **Aliments Avariés (`#matterworks_gastronomy:spoiled_foods` : Poisson-globe, Chair putréfiée, Œil d'araignée, Œil d'araignée fermenté, Pomme de terre empoisonnée) → *Indigestion Explosive* :** geyser vert d'acide gastrique (`+150 mB`) et régurgitation de **Pépites Mal Digérées** (`matterworks_gastronomy:undigested_nugget`, clic droit pour casser et tenter de trouver un diamant avalé par erreur !).
- **Système d'Étoiles Michelin (1 à 3 ★) :** maintenir 3 à 5 plats variés à haute nutrition dans `DietMemory` fait apparaître une **toque de chef 3D** + **1 à 3 étoiles dorées en orbite** au-dessus du réacteur, conférant une **aura de Saturation** (et Régénération à 3 ★) aux joueurs proches. Rendement +15 points à 2 ★ et +30 points à 3 ★, avec une chance de **Cristal Gastronomique** (`matterworks_gastronomy:gastronomic_crystal`, 15 % à 2 ★, 45 % à 3 ★).
- **Upgrade « Dents en Netherite » (*Pica Industriel*) :** appliquez `matterworks_gastronomy:netherite_teeth` (clic droit sur le Cœur Stomacal ou la Trémie Buccale) pour mâcher :
  - **Outils & armures** → recyclés en matériaux (lingots, pépites, diamants, débris de netherite, pierre taillée ou cuir, selon la pièce et sa durabilité) + `200 mB` d'Acide Gastrique. Une pièce dont le matériau n'est pas reconnu (bois, arc, canne à pêche, outil d'un autre mod au nom inconnu) ne rend que l'acide.
  - **TNT** → `+1 000 mB` d'Acide Gastrique + 1 à 2 **Cristaux Gastronomiques** + 2 à 4 poudres à canon + un **Rot Cinétique** non destructif qui projette les êtres vivants jusqu'à 12 blocs ! (L'upgrade est restitué atomiquement si vous cassez le Cœur Stomacal.)
- **Synergie Orbital × Gastronomy :** les **Rations Spatiales Lyophilisées** (`matterworks_orbital:space_ration`) sont **immunisées contre l'indigestion** dans `DietMemory`, comptent toujours comme plat gastronomique distinct pour les 3 ★ Michelin et offrent **×1,4 vitesse** + **+25 % rendement**.
