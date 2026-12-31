# Changelog

Ce qui change dans **MatterWorks** pour les joueurs et les créateurs de modpacks, version par version. Une ligne sans version de Minecraft vaut pour toutes.

## [terrarium 0.5.0] - 2026-12-30

### Nouveautés
- Le mod est disponible pour Minecraft `26.3`.
- La vallée des âmes accepte le Wither, à la place du Ghast.
- Le manuel GuideME existe en anglais, affiché par défaut, et en français.

### Changements
- La machine s'arrête quand la récolte est pleine, et ne consomme plus d'énergie.
- Les pistons ne déplacent plus les blocs d'un terrarium assemblé, et on ne peut plus poser de bloc dans un biome construit.
- L'Ender Dragon et le Wither miniatures sont un peu plus grands, et leur taille suit celle du terrarium.

### Corrections
- **Minecraft `26.1.2` et `26.2` :** le jeu s'arrêtait au chargement avec le mod. Il démarre, les recettes fonctionnent, et les blocs et objets ont retrouvé leur image.
- **Serveurs :** dans une zone protégée, un visiteur ne peut plus vider la machine ni la commander.
- **Contenu perdu :** un contrôleur détruit autrement que par un joueur rend son contenu, boss compris. Un bloc ou un coffre oublié dans l'enceinte ressort devant le contrôleur.
- **Contenu perdu, Minecraft `26.1.2` et `26.2` :** casser le contrôleur d'une machine défaite ou pas encore assemblée fait bien tomber son contenu.
- **Contenu perdu, Minecraft `1.21.1` :** verser un réservoir pris dans une pile n'efface plus le reste de la pile.
- **Duplications :** capturer une créature montée ne duplique plus son cavalier ni son équipement. En `26.1.2` et `26.2`, l'écran ne duplique plus les blocs soumis ni la créature d'une Bio-Capsule.
- Un Warden enfermé ne s'enterre plus. Il disparaissait en quelques secondes.
- Le contrôleur ne s'assombrit plus une fois le terrarium assemblé : il a la même lumière que les blocs autour de lui.
- **Minecraft 26.x :** l'Ender Dragon et le Wither miniatures ont le vrai modèle du jeu, avec ses animations. C'étaient de simples boîtes colorées.
- **Minecraft `1.21.1` :** l'Ender Dragon miniature bat des ailes.
- **Minecraft `26.1.2` et `26.2` :** les effets lumineux du biome ont leurs vraies couleurs. Ils étaient en magenta et noir.
- Une machine à cheval sur deux chunks ne reste plus bloquée quand on revient près d'elle ou qu'on rouvre le monde.
- Quand la récolte est presque pleine, le butin d'un cycle est tiré une seule fois et attend sa place.
- Changer de biome rend le catalyseur engagé, et un catalyseur formé de deux objets est rendu en entier.
- Une créature à mutation cosmique garde sa mutation quand on la relâche puis la reprend.
- Une Bio-Capsule fonctionne aussi d'un clic droit sur la vitre et sur le contrôleur.
- La commande `/kill` tue une créature enfermée, et une créature libérée par la destruction de la machine redevient normale.
- **Minecraft `26.1.2` et `26.2` :** la machine se ferme aussitôt si une explosion détruit une entrée de catalyseurs ou un bus de récolte.
- **Manuel, JEI et EMI :** les 63 biomes sont présentés, les scènes 3D s'affichent correctement, et les quantités et les textes ne sont plus cachés.

### Pour les modpacks
- Un fichier de biome ou d'hybride au nom invalide (majuscule, espace) est ignoré, avec un message dans le journal. Il empêchait le chargement des données du monde.

## [gastronomy 0.4.0] - 2026-12-30

### Nouveautés
- Le mod est disponible pour Minecraft `26.3`.
- Le manuel GuideME existe en anglais, affiché par défaut, et en français.

### Changements
- La machine s'arrête quand l'acide du plat ne tient plus dans la cuve, et l'écran affiche « Cuve pleine ». L'acide en trop était perdu.
- Le bol d'un ragoût et la bouteille du miel sont rendus par la Glande de Cristallisation. Ils étaient perdus.
- Avec les Dents en Netherite, une pièce sans matériau reconnu (épée en bois, arc, canne à pêche) ne donne plus que de l'acide. Elle rendait des pépites de fer.

### Corrections
- **Minecraft `26.1.2` et `26.2` :** le jeu s'arrêtait au chargement avec le mod, puis plantait à l'affichage d'un tuyau ou de l'estomac. Les recettes fonctionnent, et les blocs, les objets et l'acide ont retrouvé leur image.
- **Serveurs :** dans une zone protégée, un visiteur ne peut plus vider la machine.
- **Contenu perdu, Minecraft `26.1.2` et `26.2` :** casser le contrôleur d'une machine défaite ou pas encore assemblée fait bien tomber son contenu.
- **Duplications :** recycler un outil avec les Dents en Netherite ne rend plus davantage de matériau qu'il n'en a coûté. En `1.21.1`, vider la glande avec un inventaire presque plein ne duplique plus d'objets.
- Une machine à cheval sur deux chunks ne reste plus bloquée quand on revient près d'elle ou qu'on rouvre le monde.
- Casser un Cœur Stomacal pas encore assemblé ne bloque plus la machine voisine.
- Quand les sorties sont presque pleines, les minerais d'un plat sont tirés une seule fois et attendent leur place.
- La dernière Pépite Mal Digérée d'une pile donne bien sa récompense.
- La tarte à la citrouille donne bien un diamant, et la machine accepte l'œil d'araignée fermenté.
- Une Ration Spatiale ne donne plus d'indigestion après avoir rouvert le monde.
- Les Dents en Netherite se posent aussi d'un clic droit sur le Cœur Stomacal. Le clic ouvrait l'écran.
- **Minecraft `26.1.2` et `26.2` :** la machine se ferme aussitôt si une explosion détruit un tuyau, une glande ou une trémie.
- **Écran, manuel, JEI et EMI :** les textes ne se chevauchent plus, les fiches sont traduites en français et montrent les recettes du serveur, et les scènes 3D s'affichent correctement.

### Pour les modpacks
- Le tag `gourmet_foods` suffit pour qu'un aliment compte comme plat de luxe : la recette n'exige plus de saturation minimale.

## [orbital 0.4.0] - 2026-12-30

### Nouveautés
- Le mod est disponible pour Minecraft `26.3`.
- Le manuel GuideME existe en anglais, affiché par défaut, et en français.

### Changements
- Les Colis Perdus sont livrés par **Comète Express**.

### Corrections
- **Minecraft `26.1.2` et `26.2` :** le jeu s'arrêtait au chargement avec le mod. Il démarre, les recettes fonctionnent, et les blocs et objets ont retrouvé leur image.
- L'Orbite Haute, la Couronne du Nether et le Vide de l'End peuvent enfin être lancés. Ils demandaient plus d'énergie que la machine ne pouvait en dépenser.
- Le butin des vols, de la décharge et de la pêche arrive dans la Trappe Cargo. Il tombait au sol, hors de portée des entonnoirs et des tuyaux.
- En Orbite Basse, un aliment ou une Bio-Capsule pleine remplace le lingot de cuivre et revient en Ration Spatiale ou en Bio-Capsule Cosmique. C'était impossible à obtenir.
- **Serveurs :** dans une zone protégée, un visiteur ne peut plus arrêter un vol, vider la machine ni inverser le faisceau.
- **Contenu perdu, Minecraft `26.1.2` et `26.2` :** casser le contrôleur d'une machine défaite ou pas encore assemblée fait bien tomber son contenu.
- **Contenu perdu, Minecraft `1.21.1` :** l'énergie au-delà de 50 000 FE est gardée quand on quitte le monde, et verser un réservoir pris dans une pile n'efface plus le reste de la pile.
- Une machine à cheval sur deux chunks ne reste plus bloquée quand on revient près d'elle ou qu'on rouvre le monde.
- Une machine touchée par une explosion ferme aussitôt ses entrées et sorties.
- Le dernier Éclair en Bouteille d'une pile rend sa fiole, et le dernier Colis Perdu donne tout son contenu.
- Le faisceau au repos prend sa couleur indigo en Orbite Haute. Entre plusieurs paliers sans catalyseur, la machine lance le plus haut.
- **Manuel, JEI et EMI :** la gauche et la droite ne sont plus inversées, les scènes 3D s'affichent correctement, les quantités ne sont plus cachées, et les tirages sont traduits en français.

### Pour les modpacks
- Nouveau champ de palier `accepts_synergy_cargo` : il autorise un aliment ou une Bio-Capsule pleine à la place du catalyseur.

## [core 0.4.0] - 2026-12-30

### Nouveautés
- Le mod est disponible pour Minecraft `26.3`.
- Le manuel GuideME existe en anglais, affiché par défaut, et en français.

### Changements
- La pose assistée ne fonctionne plus en mode Aventure.

### Corrections
- **Minecraft `26.1.2` et `26.2` :** le jeu s'arrêtait au chargement avec le mod. Il démarre, les recettes fonctionnent, et les blocs et objets ont retrouvé leur image.
- **Minecraft `26.2` :** le jeu ne plante plus quand on tient la Clé d'Architecte ou qu'on porte les Lunettes Holo-Visor.
- **Serveurs :** dans une zone protégée, un visiteur ne peut plus défaire une machine ni faire tomber son contenu.
- **Contenu perdu, Minecraft `26.1.2` et `26.2` :** casser le contrôleur d'une machine défaite ou pas encore assemblée fait bien tomber son contenu.
- Une machine à cheval sur deux chunks ne reste plus bloquée quand on revient près d'elle ou qu'on rouvre le monde.
- Les blocs d'une machine défaite ne restent plus invisibles après la réouverture du monde.
- Avec les lunettes ou la clé, un clic sur un bloc ou une créature ne pose plus un bloc fantôme caché derrière.
- Maj + clic droit avec la Clé d'Architecte fait bien pivoter la projection.
- Avec Curios, le joueur a un emplacement Tête pour les Lunettes Holo-Visor, sans autre mod ni datapack.
- **Minecraft `1.21.1` :** le Châssis de Calibration garde toute son énergie à la réouverture du monde.
- **Minecraft `26.1.2` et `26.2` :** la machine se ferme aussitôt si une explosion détruit un Port I/O.
- **Manuel :** le Châssis de Calibration demande un seul Port I/O, au centre de la base, et les scènes 3D s'affichent correctement.

### Pour les créateurs de mods
- **Minecraft 26.x :** les transferts d'`AntiDupeTransactionGuard` acceptent aussi `ResourceHandler` et `EnergyHandler`, les seules interfaces qui restent en 26.3.

## [orbital 0.3.3] - 2026-12-25

### Changements
- La baie de lancement est animée : anneaux autour du laser, ondes d'énergie et arcs électriques. Leur vitesse et leur couleur changent pendant un vol, une pêche ou une alerte Kessler.

## [orbital 0.3.2] - 2026-12-25

### Changements
- L'ascenseur spatial assemblé a de nouvelles textures, et ses quatre côtés sont enfin symétriques.

### Corrections
- Il n'y a plus de vide sur les côtés de la machine, ni de faces qui clignotent.

## [terrarium 0.4.1] - 2026-12-25

### Changements
- Le terrarium assemblé a un nouveau cadre plein, aligné avec ses vitres.
- Le cadre, les vitres, le contrôleur, les entrées et les sorties ont des textures animées et lumineuses.
- L'intérieur s'anime dès l'assemblage : projecteur au plafond, filaments d'énergie dans les angles, et un hologramme tant qu'aucun biome n'est choisi.

## [gastronomy 0.3.1] - 2026-12-25

### Changements
- La machine assemblée est un véritable estomac, qui respire et se contracte. Une fenêtre laisse voir l'acide et le repas en cours.
- Une bouche animée la surmonte. Elle mâche pendant la digestion, pend pendant un Crash Glycémique, a des haut-le-cœur pendant une Indigestion, et montre des crocs si les Dents en Netherite sont posées.

## [terrarium 0.4.0] - 2026-12-25

### Nouveautés
- **Tapoter la vitre :** un clic droit à main vide fait réagir la créature. Un Creeper lance une fausse alerte, un Enderman vient vous fixer, un Warden envoie une petite onde sonique.
- **Biomes glitchés :** trois biomes hybrides, et un nouvel objet, l'Éclat de Réalité.
- **Avec Orbital :** une créature de Bio-Capsule Cosmique flotte dans le terrarium et donne un butin supplémentaire.
- **Avec Gastronomy :** l'Acide Gastrique, au seau ou par tuyau, accélère la machine de 50 % et ajoute des chances de butin.

### Pour les modpacks
- Les biomes glitchés se règlent par datapack (`data/<ns>/terrarium_hybrids/`), dans `config/matterworks_terrarium/hybrids/` ou avec KubeJS. La commande `/matterworks_terrarium export_hybrids` copie ceux du mod.
- La cuve d'acide contient 4 000 mB et accepte le tag `#c:gastric_acid`.

## [gastronomy 0.3.0] - 2026-12-25

### Nouveautés
- **Plats épicés :** un Rot de Feu cuit les objets au sol.
- **Plats sucrés :** un Sugar Rush triple la vitesse pendant 20 secondes, suivi de 10 secondes de Crash Glycémique.
- **Plats avariés :** une Indigestion Explosive donne plus d'acide et des Pépites Mal Digérées, à ouvrir. Certaines cachent un diamant.
- **Étoiles Michelin :** des repas variés et nourrissants donnent de 1 à 3 étoiles, une toque sur la machine, jusqu'à 30 % de rendement en plus et des Cristaux Gastronomiques.
- **Dents en Netherite :** la machine recycle les outils et les armures, et mâche même la TNT.
- **Avec Orbital :** une Ration Spatiale ne cause jamais d'indigestion et améliore la vitesse et le rendement.

### Pour les modpacks
- Trois tags décident des réactions : `spicy_foods`, `sugary_foods` et `spoiled_foods`.

## [orbital 0.3.0] - 2026-12-25

### Nouveautés
- **Décharge orbitale :** envoyez vos déchets dans l'espace contre de l'énergie, un bonus de rendement ou des objets. Trop de pollution déclenche le Syndrome de Kessler : le faisceau rougit et des météorites enflammées tombent autour de la base. Un Filet de Nettoyage Orbital envoyé en orbite réduit la pollution.
- **Colis Perdus :** à ouvrir pour un butin insolite, comme le Fromage Lunaire ou le Vieux Satellite de Villageois. Parfois, une capsule s'écrase aussi près de la base.
- **Pêche Atmosphérique :** inversez le faisceau, par un bouton ou un signal de redstone, pour capturer des éclairs en bouteille pendant l'orage, attirer les Phantoms la nuit et former des Blocs de Nuage Solide, qui annulent les dégâts de chute.
- **Avec Terrarium :** une Bio-Capsule pleine revient d'orbite en version Cosmique.
- **Avec Gastronomy :** un aliment revient d'orbite en Ration Spatiale, à la saturation triplée.

### Pour les modpacks
- La décharge et les colis se règlent par datapack (`data/<ns>/orbital_disposal/` et `data/<ns>/lost_parcels/`). Le seuil de pollution est dans la configuration (`kesslerThreshold`, 100 par défaut). KubeJS est pris en charge.

## [terrarium 0.3.0] - 2026-12-25

### Nouveautés
- **63 biomes** à construire : 53 de l'Overworld, 5 du Nether et 5 de l'End.
- **Catalogue des biomes** dans l'écran de la machine, avec recherche, filtres et liste des blocs à fournir.
- **Construction animée :** une fois tous les blocs fournis, le biome se construit couche par couche. Les blocs sont rendus quand on le retire.
- **Bio-Capsule :** elle capture toutes les créatures, boss compris, les place dans le terrarium et les reprend. Elles y sont miniatures, pacifiques et invincibles.
- **Mode découverte**, facultatif : il faut d'abord analyser un biome avec le Scanner de Biome.

### Changements
- On ne peut plus casser un bloc du terrarium tant qu'une créature est dedans.

### Pour les modpacks
- Les biomes se modifient, s'ajoutent ou se désactivent dans `config/matterworks_terrarium/biomes/`. La commande `/matterworks_terrarium export_biomes` copie ceux du mod.
- Le mode découverte s'active avec `requireBiomeDiscovery`. Le seuil de vie pour capturer un boss et les créatures interdites se règlent aussi dans la configuration.

## [core 0.3.0] - 2026-12-25

### Nouveautés
- **Tutoriels 3D interactifs**, étape par étape, ouverts par le bouton `[?]` des machines. On peut tourner autour de la scène et zoomer. Aucun autre mod n'est nécessaire.
- Les écrans des trois machines partagent le même style.

## [orbital 0.2.1] - 2026-12-25

### Nouveautés
- **Minecraft `26.1.2` et `26.2` :** l'écran de la machine et son tutoriel 3D sont disponibles, comme en `1.21.1`.

### Corrections
- **Minecraft `1.21.1` :** les textes de l'écran ne se chevauchent plus.

## [gastronomy 0.2.1] - 2026-12-25

### Nouveautés
- **Minecraft `26.1.2` et `26.2` :** l'écran de la machine et son tutoriel 3D sont disponibles, comme en `1.21.1`.

### Corrections
- La machine assemblée ne s'affiche plus en violet et noir.

## [terrarium 0.2.1] - 2026-12-25

### Nouveautés
- **Minecraft `26.1.2` et `26.2` :** l'écran de la machine, son tutoriel 3D, la Bio-Capsule et la nouvelle apparence du terrarium sont disponibles, comme en `1.21.1`.

### Corrections
- **Minecraft `1.21.1` :** le contrôleur assemblé a retrouvé sa vraie texture.

## [orbital 0.2.0] - 2026-12-25

### Nouveautés
- **Minecraft `1.21.1` :** la machine a un écran, avec l'énergie, le carburant, l'état de la bouée et la progression du vol. Le bouton `[?]` ouvre un tutoriel 3D.

## [gastronomy 0.2.0] - 2026-12-25

### Nouveautés
- **Minecraft `1.21.1` :** la machine a un écran, avec la cuve d'acide, la digestion en cours et les cinq derniers repas. Le bouton `[?]` ouvre un tutoriel 3D.

## [terrarium 0.2.0] - 2026-12-25

### Nouveautés
- **Minecraft `1.21.1` :** la **Bio-Capsule**, réutilisable, capture une créature et la place dans un terrarium assemblé.
- **Minecraft `1.21.1` :** la machine a un écran, avec les catalyseurs, la récolte, l'énergie et le nombre de créatures. Le bouton `[?]` ouvre un tutoriel 3D.

### Changements
- **Minecraft `1.21.1` :** le terrarium assemblé a un sol plein, des poutres continues et un contrôleur encastré.

## [core 0.2.0] - 2026-12-25

### Nouveautés
- **JEI :** les machines se consultent couche par couche, avec les flèches ▲/▼ ou la molette.

### Corrections
- **JEI :** les titres longs ne passent plus sous l'icône, et les dimensions sont dans le bon ordre.

## [orbital 0.1.4] - 2026-12-25

### Corrections
- **JEI :** les textes, l'aperçu 3D et les objets obtenus ne se chevauchent plus.

## [gastronomy 0.1.5] - 2026-12-25

### Corrections
- Les faces de la machine assemblée ne clignotent plus, et l'acide ne traverse plus les vitres.

## [core 0.1.2] - 2026-12-25

### Nouveautés
- **GuideME :** le mod a son manuel, avec une scène 3D. Le livre est dans l'onglet créatif.

## [orbital 0.1.3] - 2026-12-25

### Nouveautés
- **GuideME :** le livre du manuel est dans l'onglet créatif. Maintenir `G` sur un objet du mod ouvre sa page.

## [gastronomy 0.1.4] - 2026-12-25

### Nouveautés
- **GuideME :** le livre du manuel est dans l'onglet créatif. Maintenir `G` sur un objet du mod ouvre sa page.

## [terrarium 0.1.3] - 2026-12-25

### Nouveautés
- **GuideME :** le livre du manuel est dans l'onglet créatif. Maintenir `G` sur un objet du mod ouvre sa page.

## [orbital 0.1.2] - 2026-12-25

### Changements
- La Poussière Stellaire et les Débris d'Alliage Orbital ont leurs propres textures.

## [gastronomy 0.1.2] - 2026-12-25

### Changements
- La Glande de Cristallisation et le Seau d'Acide Gastrique ont de nouvelles textures, plus détaillées.

## [terrarium 0.1.2] - 2026-12-25

### Changements
- L'Entrée Catalyseur et le Bus de Récolte ont de nouvelles textures, plus détaillées.

## [core 0.1.1] - 2026-12-25

### Corrections
- Les blocs et objets du mod affichent leurs propres textures, au lieu de celles de Minecraft.

## [orbital 0.1.1] - 2026-12-25

### Corrections
- Les blocs et objets du mod affichent leurs propres textures.
- **GuideME :** la page de l'ascenseur spatial s'ouvre sans erreur.

## [gastronomy 0.1.1] - 2026-12-25

### Corrections
- Le Cœur Stomacal et la Trémie Buccale affichent leurs propres textures.

## [terrarium 0.1.1] - 2026-12-25

### Corrections
- Le Contrôleur de Biosphère affiche ses propres textures.

## [terrarium 0.1.0] - 2026-12-25

Première version, pour Minecraft `1.21.1`, `26.1.2` et `26.2`.

### Nouveautés
- **Le terrarium :** une enceinte vitrée de 5×5×5 à 13×13×13, qui simule un écosystème et produit ses ressources. Plus elle est grande, plus elle va vite, jusqu'à 4 fois.
- Trois écosystèmes : Overworld luxuriant, forteresse du Nether et vide de l'End.
- Les créatures enfermées ne disparaissent pas, ne s'échappent pas et n'abîment rien.
- Compatible avec JEI, EMI (`1.21.1` seulement), GuideME, AE2 et Refined Storage.

### Pour les modpacks
- Les écosystèmes se règlent par datapack (`data/matterworks_terrarium/ecosystems/`) ou avec KubeJS.

## [gastronomy 0.1.0] - 2026-12-25

Première version, pour Minecraft `1.21.1`, `26.1.2` et `26.2`.

### Nouveautés
- **La centrale digestive :** une machine de 3×3×3 qui transforme la nourriture en minerais et en Acide Gastrique.
- La machine retient les cinq derniers plats. Toujours le même : Indigestion, 80 % de vitesse en moins. Au moins trois plats différents : Régime Équilibré, 50 % de rendement en plus.
- Les tuyaux se gonflent au passage de la nourriture et changent de couleur selon le plat.
- Les aliments des autres mods sont acceptés.
- Compatible avec JEI, EMI (`1.21.1` seulement), GuideME, AE2 et Refined Storage.

### Pour les modpacks
- Les conversions se règlent par datapack (`data/matterworks_gastronomy/nutrient_recipes/`) ou avec KubeJS.

## [orbital 0.1.0] - 2026-12-25

Première version, pour Minecraft `1.21.1`, `26.1.2` et `26.2`.

### Nouveautés
- **L'ascenseur spatial :** une base de 5×5×3, reliée par laser à une bouée posée à Y 200 ou plus haut. Une nacelle monte en orbite et rapporte des ressources.
- Quatre destinations : Orbite Basse, Orbite Haute, Couronne du Nether et Vide de l'End.
- Si la base ou la bouée est cassée en plein vol, la mission s'arrête sans rien dupliquer.
- Compatible avec JEI, EMI (`1.21.1` seulement), GuideME, AE2 et Refined Storage.

### Pour les modpacks
- Les destinations se règlent par datapack (`data/matterworks_orbital/orbital_tiers/`), y compris pour les dimensions d'autres mods, ou avec KubeJS.

## [core 0.1.0] - 2026-12-25

Première version, pour Minecraft `1.21.1`, `26.1.2` et `26.2`. Ce mod est requis par les autres mods MatterWorks.

### Nouveautés
- **La Clé d'Architecte et les Lunettes Holo-Visor :** elles montrent en transparence les blocs qui manquent à une machine, et aident à les poser.
- Les machines s'assemblent avec une animation, puis deviennent un seul grand modèle 3D.
- **Le Châssis de Calibration :** une machine de démonstration de 3×3×3.
- Les entrées et sorties sont protégées contre la duplication, avec les entonnoirs, les tuyaux, AE2 et Refined Storage.
- Compatible avec JEI, EMI (`1.21.1` seulement), GuideME, KubeJS et Curios.
