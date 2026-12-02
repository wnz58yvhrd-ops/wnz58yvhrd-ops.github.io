# Race Commando — virage « combat de véhicules en arène »

Décidé avec Mathieu le 2 décembre 2026, après le test de la version 3D (course sur l'île).
- Le style visuel 3D PS1 est validé : vraie 3D, rendu basse résolution tramé, véhicules fusionnés.
- Le format course est abandonné : trop brouillon sur petits tracés.
- Nouvelle direction : jeu de combat de véhicules en arène, façon Twisted Metal / Death Race.

## Boucle de jeu
- Combat à mort dans une arène fermée : 1 joueur contre 5 IA. Le dernier en vie gagne la manche.
- Un tournoi enchaîne les arènes : chaque pilote a son arène thématique, avec un boss à la fin.
- Les ennemis sont beaucoup plus résistants qu'en course. Chaque véhicule a son blindage (léger, moyen, lourd).
- Des « mobs » circulent : soldats à pied, patrouilles.
  - On peut les écraser ou les percuter.
  - Ils rechargent la jauge de coup spécial.
  - Ils tirent un peu, sans danger réel.

## Armes et objets
Arme de base : mitrailleuse infinie avec surchauffe et visée assistée.

Les objets sont des caisses de munitions de couleur. Une icône flotte au-dessus et indique leur contenu.

| Couleur | Objet | Effet |
|---|---|---|
| Rouge | Roquettes ×3 | Tête chercheuse, gros dégâts |
| Jaune | Mines ×3 | Posées derrière soi, cachées à moitié |
| Violet | Minigun « surpuissante » | 8 s de tir très rapide, gros dégâts |
| Bleu | Nitro ×2 | Gros turbo, permet de percuter fort |
| Vert | Réparation | +40 % de blindage |
| Noir (rare) | Bombe téléguidée | Explosion énorme |

## Coup spécial par pilote
La jauge se remplit avec les dégâts infligés, les mobs écrasés, et quand on n'est pas touché.

| Pilote | Coup spécial |
|---|---|
| John Commando | Salve de 4 missiles (comme dans One Man Army) |
| John Vietnam | Flèche explosive tirée depuis la jeep |
| Casey Cuistot | Le four crache une gerbe de flammes (napalm) |
| Max Grand-Écart | Charge en toupie, avec un coup de pied qui éjecte l'ennemi |
| Buck Lonestar | Charge du pick-up à cornes de taureau, qui projette en l'air |
| Jackson Dynamite | Lancer de bâtons de dynamite en éventail |
| Viktor Skorpion | Tir du canon du blindé, recul énorme |
| T-1664 | Laser de l'œil rouge, en rayon continu |

## Mise en scène des destructions
- Quand le joueur détruit un ennemi :
  - ralenti d'environ 1 s ;
  - la caméra tourne autour de l'épave ;
  - une bulle BD affiche la punchline du pilote ;
  - le pilote fait une petite animation (salut, poing levé, lunettes).
- Fil des destructions affiché à l'écran, avec un portrait.

## Arène 1 : le manoir du dictateur (inspiré de la fin de *Commando*)
- **Au centre**, un manoir haut et traversable :
  - un grand hall au rez-de-chaussée, avec des colonnes, des meubles et un lustre ;
  - des baies vitrées qui éclatent au passage ;
  - une terrasse accessible par une rampe.
- **Autour**, un jardin à la française :
  - des haies taillées qui forment couloirs et cachettes, et qui délimitent l'arène ;
  - une fontaine, des statues, des allées de gravier.
- **Les volumes** :
  - un tunnel ou garage souterrain qui relie le manoir au hangar à bateaux ;
  - des rampes et des différences de hauteur.
- **Les bords** : la plage et un ponton.
- **Le décor** : des miradors, des sacs de sable, des barils explosifs, des soldats qui patrouillent.
- Cette arène sert de brouillon pour définir le reste du jeu.

## Technique à prévoir
- La physique doit gérer les hauteurs (sol, rampes, étage, terrasse) : fonction de hauteur et sols praticables.
- Les murs deviennent des boîtes orientées (OBB), plus des cercles seulement.
- Les objets destructibles sont des instances masquables (vitres, barils), avec des éclats de verre en particules.
- L'IA d'arène doit chercher une cible, la contourner, ramasser des caisses et fuir quand son blindage est bas.
- On garde de la version actuelle :
  - le rendu PS1 ;
  - les modèles (`commando4x4`, `technical`) ;
  - les particules, les sons, la musique et le vidéoclub en VHS.

## Ambiance générale (ajouté le 2 décembre 2026, retour de Mathieu)
Objectif : un jeu fun, plein de références, qui donne envie aux auditeurs du podcast de jouer et de proposer des idées.
- L'ambiance mélange film d'action des années 80-90, post-apo « Death Race » et vidéoclub, partout : sons, musique, jaquettes, menus, titre.
- **Le titre** :
  - logo chromé et métallique façon affiche de *Terminator*, avec reflets, néons et éclairs ;
  - apparition cinématographique : zoom lent, flash, impact sonore.
- **L'écran start** :
  - plan cinéma sur les véhicules des pilotes, garés côte à côte devant nous de nuit ;
  - projecteurs, fumée, néons, les pilotes adossés à leur véhicule.
- **Les jaquettes VHS** :
  - abandonner les bustes 3D, jugés moches et anguleux ;
  - passer à un style « dessin de jaquette » : illustration peinte façon affiches 80s, portraits pastiches réalistes, aplats et dégradés, typographies de film ;
  - pistes : illustrations dessinées en code (canvas), ou images que Mathieu fournit et qu'on intègre.

## Son et musique
- **Les bruitages** passent d'un rendu 16 bits à un rendu plus réaliste, façon 32 bits / Twisted Metal :
  - moteurs V8 qui grondent ;
  - tôle froissée, verre brisé ;
  - mitrailleuses lourdes, explosions avec queue de réverbération ;
  - cris des soldats écrasés, voix d'annonceur.
- **Sources des bruitages** :
  - packs de sons libres de droits (licence CC0 ou équivalente) trouvés en ligne ;
  - à défaut, synthèse plus riche : couches, distorsion, convolution.
- **La musique** : métal rugueux, guitares saturées, batterie lourde.
  - Un thème par arène, en pastiche du style musical de chaque film (instrumentation, rythme, ambiance) : percussions métalliques et cuivres façon *Commando*, cuivres héroïques façon *Rambo*, synthés et frappes métalliques façon *Terminator*, etc.
  - Aucune reprise de mélodie existante : on évoque le style, pas les notes.
- **Rappel droits** : pas de sons ni de musiques extraits des jeux Twisted Metal ou des films, ils sont protégés.

## Illustrations des jaquettes : ressources Adobe de Mathieu (accord donné le 2 décembre 2026)
- Mathieu autorise l'utilisation de son compte Adobe (connecteur Adobe) pour les visuels.
- Test du 2 décembre : la recherche Adobe Stock en filtre gratuit (`pricing: free`, `Photo`) fonctionne.
  - 831 résultats pour un « soldat musclé, peintures de camouflage, mitrailleuse ».
  - Exemples gratuits : 168035493 (soldat avec camouflage sur le visage), 334050717, 314081298.
- **Méthode prévue** :
  - chercher une photo gratuite par pilote (modèle anonyme : jamais un vrai acteur) ;
  - l'obtenir via `asset_license_and_download_stock` (sans frais pour les images gratuites) ;
  - détourer le personnage (`image_remove_background`) ;
  - le styliser en « peinture de jaquette 80s » (effets Adobe, ou filtre canvas maison : postérisation, grain, lumière de bord orange et bleue) ;
  - l'intégrer dans la jaquette.
- **Points de vigilance** :
  - vérifier que la licence Adobe Stock couvre l'intégration dans un jeu web public ;
  - n'utiliser que des modèles anonymes, jamais le visage d'un vrai acteur ;
  - les personnages restent des pastiches originaux.

## Jaquettes : portraits peints (fait)

- 8 photos Adobe Stock **gratuites** (licence standard, modèles anonymes, aucune célébrité) :
  168035493 (Commando), 491988525 (Vietnam), 224606991 (Casey), 418871581 (Max),
  313580621 (Buck), 364427030 (Jackson), 476414825 (Viktor), 107353923 (T-1664).
- Retouche locale : recadrage, masque doux + vignette, lissage bilatéral, étalonnage en dégradé
  (ombre / teinte du film / lumière crème), lumière clé latérale + contre-jour coloré,
  légère postérisation, grain. Exportées en WebP 320×400 et intégrées dans la page.
- La licence standard couvre l'usage dans un site ou un jeu web (pas de revente des images seules).
