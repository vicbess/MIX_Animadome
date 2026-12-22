# Contexte du mix SYLVASONIC

Mix en préparation : une heure de musique, des oiseaux très spatialisés, une forêt tropicale, de la techno tribale. L'audio actuel dure **45:10** (18 déc. 2026) ; version en lecture : `0003` (19 déc. 2026), identique à `0002` sauf de 33:46 à 36:26 ; l'analyse du son vient de `BIODOME_Sylvasonic_0003.wav` (passage 33:46-36:27 refait seul et recollé le 19 déc. 2026). Le MP3 lu a été refait depuis ce WAV (320 kb/s), calé à l'échantillon près : l'export `0003_small` de 03_Exports, lui, est en retard de 47 ms, ne pas le remettre. L'auteur a redécoupé les phases lui-même (25 phases, le 19 déc.) : ses textes dans le descriptif font foi. Le MP3 de lecture `0003` avait 47 ms de retard : recalé le 19 déc. 2026 ; l'outil le fait désormais à chaque analyse.

Lis ce fichier au début de chaque session et mets-le à jour dès qu'une consigne durable apparaît (il est publié avec « publish phases »). Voir `../pyrobeats/CONTEXT.md` pour les conventions communes (règles sur les events) ; les couleurs et les effets de Pyrobeats ne se transposent pas ici.

## Règles de l'auteur
- **Un texte d'inspiration rédigé par une IA n'est qu'une piste, pas une consigne.** Il nourrit les idées (couleurs, ambiances) ; seules les demandes de l'auteur font foi.
- Modifier ce mix seulement à la demande de l'auteur.
- **Cinematic : aucune Pénombre** (règle de l'auteur, 23 nov. 2026) : le mode Cinematic ignore la variation « Pénombre » (le flou et les halos de la vidéo font déjà le contraste ; elle y faisait disparaître des barres entières). Elle reste active en 2D et 3D.
- **Global et local séparés** (19 déc. 2026) : un effet local (un oiseau qui chante, une fleur qui éclôt) et un effet global (feuillage, nuit qui tombe) peuvent se marier mais sont toujours deux effets distincts, désactivables séparément. Éviter les effets trop localisés et trop de « points » allumés, tout en gardant du contraste.
- **Un effet qui existe dans la réalité doit se reconnaître** (19 déc. 2026) : chercher des références visuelles ; un feuillage doit donner l'illusion nette de feuilles qui bougent au vent, par un motif d'allumage logique.

## Déroulé d'origine, version de test, dépassé (descriptif : `descriptif-sylvasonic.txt`)
1. Début zen, puis uniquement des oiseaux.
2. Passage expérimental : électro, puis trap avec de grosses basses et des oiseaux.
3. Plusieurs morceaux de techno tribale : beaucoup de percussions, oiseaux bizarroïdes ou nocturnes, insectes et grenouilles de nuit.
4. Fin zen, sans basses, avec oiseaux et forêt tropicale.

Le descriptif a 7 phases aux **timings provisoires** (calés sur les ruptures de la version de test : 3:30, 6:30, 10:00, 14:30, 18:30, 21:30). Chaque phase a un encart « ⏱ Timing » et un encart « Son » que l'auteur remplit ; ils serviront à l'analyse de l'audio. Quand les vrais timings arrivent, recaler aussi les clés de `fxmap.js`.

## Palette
Couleurs d'oiseaux tropicaux, **chaque couleur localisée dans son secteur du dôme** (une espèce = une couleur = un territoire), car le son des oiseaux sera très spatialisé. Au plus 3 couleurs d'oiseaux par phase : on choisit un groupe (`set`) par phase ; le groupe « tous » (10 couleurs) est réservé au passage « oiseaux seuls ».
| Groupe (`set`) | Couleurs, du chant le plus grave au plus aigu |
|---|---|
| aube | turquoise #00A896, émeraude #02C39A, magenta #FF007F |
| solaire | écarlate #E60026, orange feu #FF5400, jaune #FFD60A |
| clairiere | indigo #3A0CA3, émeraude #02C39A, or #FFB703 |
| nuit | violet #7209B7, bleu glacier #4CC9F0, blanc lunaire #CAF0F8 |
| tous | écarlate, orange, or, jaune, émeraude, turquoise, bleu cobalt #2D6CDF, violet, magenta, blanc lunaire |
| grenouille | émeraude, bleu cobalt, jaune (dendrobates) |

Forêt : dominante verte (feuillage #2D6A4F → vert tendre #95D5B2), puits de lumière turquoise pâle au sommet ; la nuit, feuillage bleu-vert plus sombre. Fleurs : magenta #FF007F, cœur or #FFB703.

## Effets créés pour ce mix (novembre 2026)
Code dans `show.template.html` (aides `SYL_SETS`, `sylXY`, `sylDot`, `sylCalls` juste avant le bloc `Object.assign(FX…)` des effets de base ; effets juste avant `Panache`). Banque : oiseaux en **Sky**, forêt dans la nouvelle catégorie **Forest**. Coût moyen par image mesuré à 60 LEDs par barre (24 entre parenthèses) :
| Effet | Rôle | Coût |
|---|---|---|
| Ramage | oiseaux, fond rythmique : chaque chant détecté dans la bande des oiseaux (aigus, environ 3 à 10 kHz) lance une trille de perles dans le territoire de son espèce ; espèce choisie par la brillance du chant | 0,05 ms (0,03) |
| Plumage | oiseaux, fond : chaque espèce a un secteur de plumage irisé qui s'éveille quand ses oiseaux chantent ; scintillements sur les aigus | 0,7 ms (0,3) |
| Envol | oiseaux, event : volée qui traverse le dôme en arc | 0,04 ms (0,02) |
| CriAra | oiseaux, event : cri de perroquet, éclat franc répété 2 ou 3 fois | 0,05 ms (0,02) |
| Feuillage | forêt, fond : canopée dans le vent, trouées de noir, puits de lumière ; `night:1` pour la nuit | 0,4 ms (0,17) |
| Lianes | forêt, fond : lianes qui poussent du bord vers le sommet et fleurissent au bout | 0,15 ms (0,06) |
| Lucioles | forêt, nuit : insectes lumineux qui clignotent, plus nombreux quand les aigus sont denses | 0,08 ms (0,03) |
| Grenouilles | forêt, nuit : coassements (bas-médiums) qui gonflent le sac vocal de grenouilles posées près du bord | 0,03 ms (0,01) |
| Floraison | forêt, event : une fleur tropicale s'ouvre et se referme | 0,06 ms (0,02) |
Les effets de fond peuvent aussi être posés comme events (fondu d'entrée et de sortie automatique). Réglages principaux : `set`, `size`, `minS` (force mini d'un chant, 0..1), `rate`, `rot` (rotation des territoires, en tours), `floor` (lueur de repos de Plumage), `count`, `night`.

Câblage actuel (`fxmap.js`, provisoire, pour voir les effets) : aube → Feuillage + Plumage + Ramage (aube) ; oiseaux seuls → Plumage + Ramage (tous) + Lianes ; expérimental → Feuillage bas + Plumage + Ramage (solaire, chants marqués) ; tribal I → Feuillage de nuit + Lucioles + Ramage (nuit) ; tribal II et III → + Grenouilles ; fin → Feuillage + Lianes + Plumage + Ramage (clairière). Envol, CriAra et Floraison sont dans la banque, à placer à la main.

## Passe contraste (lois de scénographie LED, 2026-11-22)
Retour de l'auteur sur Pyrobeats, valable ici : le noir pur doit naître de la forme de l'animation (espace entre les éléments, creux, fond derrière ce que l'effet représente), jamais d'un masque spatial indépendant (bruit, zones) ; un effet étalé doit rester symétrique sur le dôme.
- **Feuillage** refait : l'ancien masque de bruit (taches de noir arbitraires) est remplacé par des feuilles séparées (110, spirale d'or, ellipse + nervure), qui se balancent dans le vent ; le noir est l'espace entre elles ; dérive très lente de la canopée.
- **Plumage** : même anneau (rayon 0,62) pour tous les territoires, barbes de plume séparées par du noir, lueur de repos 0,12.
- **Ramage** : chants placés sur le même anneau pour toutes les espèces.
- **Chants → espèces** : rang de brillance parmi les chants des ± 60 s (et non sur tout le mix) : chaque espèce garde sa part de chants dans chaque passage (avant : 152 / 40 / 40 en phase 1, un territoire brillait seul).
- **Lianes** : une liane par angle cible régulier, chemin qui reste dans sa direction, pousse plafonnée à 5 barres.
Mesures (audit `tools/audit-lois-led.js` + asymétrie entre 6 secteurs, rapportée au nombre de LEDs) : asymétrie mini avant / après : 0,83→0,92 ; 0,47→0,73 ; 0,64→0,83 ; 0,73→0,80 ; 0,70→0,85 ; 0,66→0,76 ; 0,50→0,68 (phases 1 à 7). Noir pur 21-48 % → 31-69 % ; dôme jamais plein ; 0 erreur, ≤ 1,3 ms par image hors pics passagers. L'écart restant vient des éléments locaux et du temps (lianes qui poussent à des moments différents, territoires d'oiseaux selon qui chante).
Comparaison : `compare.html?mix=sylvasonic&variants=original,actuel&from=<début>&to=<fin>`. La variante `original` utilise les copies `Ramage0`, `Plumage0`, `Feuillage0`, `Lianes0` (dans le template) : les retirer, avec `variants/`, après le choix de l'auteur. Sauvegarde : `clean/backups/avant-contraste/`.

## Events placés (2026-11-22, à la demande de l'auteur : 5 types au plus, thème oiseaux tropicaux)
Trois nouveaux types (banque Sky) : **Parade** (oiseau de paradis : éventail de plumes irisées qui s'ouvre depuis le bord, frémit et se replie ; 0,15 ms à 60 LEDs), **Colibri** (bonds vifs de fleur en fleur, vol stationnaire, fleur qui s'allume au bout ; 0,01 ms), **Duo** (deux oiseaux de territoires opposés se répondent de plus en plus vite, fil de lumière au dernier échange ; 0,07 ms). Avec **Envol** et **CriAra**, cela fait 5 types placés ; Floraison reste en banque, non placée.
32 events dans `events-plan.json` (tous `snap:false`, calés sur les chants détectés par `sylCalls` : chants les plus forts → Parade / CriAra, deux espèces différentes à moins d'une seconde → Duo, rafales de chants → Colibri, ruptures de l'analyse et entrées de phase → Envol). Couleurs par `ov.set`, celles du groupe de la phase. `layers.js` régénéré par `auto-layers.py mixes/sylvasonic --no-events` (pas d'events automatiques : EvilPenta / Ruée sont des effets de lave) ; il ajoute 7 variations automatiques d'intensité (Feuillage, Plumage). Les instants dépendent de la version de test : à recalculer sur le vrai mix.

À revoir quand le vrai mix arrive : la détection des chants se fait sur la bande `FEATURES.high` du mélange ; si des pistes séparées d'oiseaux (ou leur placement dans l'espace) sont fournies, les analyser à part et s'en servir pour les territoires.

## Refonte « forêt, seconde génération » (19 déc. 2026, phases 1, 1b, 2, 2b, 3, 3b, 7, 16, 20 ; **validée par l'auteur le 19 déc. 2026**, les cris d'oiseaux (Chants) en particulier)
### Règles validées, à suivre pour les phases suivantes
1. **Dessiner avec les barres et les nœuds du dôme**, jamais une image peinte par-dessus (elle se réduit à des points épars), sauf pour un effet très organique et détaillé, comme un feuillage sous le vent (exception posée par l'auteur le 22 déc. 2026).
2. **Donner autant que possible à chaque effet global ses propres barres** (rayons, couronnes ou bord), pour que les couches se lisent séparément.
3. **1 à 3 éléments locaux à la fois**, chacun posé sur un nœud et ses barres.
4. **Un instrument = un geste lumineux**, toujours le même dans tout le mix.
5. **Environ 40 % du dôme en noir.**
6. **Utiliser les stems à fond, en croisant avec le descriptif** (19 déc. 2026) : pour chaque instrument ou son cité dans le descriptif, partir du stem qui le contient (saxophone, flûte → Vents ; synthé, orgue → Guitare / Piano / Médiums ; percussions → Batterie ; voix → Voix) ; le mix complet ne sert qu'à défaut.
7. **Utiliser la stéréo au maximum** (19 déc. 2026) : la position d'un effet suit la direction gauche / droite mesurée dans le son (stem de préférence). Les sons placés précisément le sont par l'auteur dans l'onglet AMBISONIE : cette position l'emporte alors sur la stéréo.
   Appliqué (19 déc. 2026) : Chants, Coassée et Volute suivent le son (`son:1`), la Volute suit le stem Vents là où il joue (`vents:1`). Les oiseaux de paradis (piste séparée, 0:00 à 3:13) sont centrés dans la stéréo : pour les répartir, placer leur piste dans AMBISONIE.

Constat : une image peinte sur le dôme (feuille, frise) se réduit à des points épars, car il n'y a des LEDs que sur 120 barres. Les nouveaux effets dessinent **avec les barres et les nœuds** (`svG()` dans le template : couronnes, rayons, 5 axes, touffes du bord), et dans une phase chaque effet global a ses barres à lui.
| Effet | Type | Barres |
|---|---|---|
| Canopée | global : palmier vu d'en dessous, rafales de vent (remplace Feuillage) | rayons + touffes du bord |
| Didgé, Chœur | global : didgeridoo ; voix cristallines | couronnes |
| Volute | global : saxophone ou flûte, hauteur de note = hauteur sur le dôme | une ligne qui court |
| Stridule, Marais | global discret : insectes ; eau noire | bord |
| Arpège | global : synthétiseur, cascades (3b) | couronnes et zigzags |
| Transe | global : ronde tribale (7) | zigzags |
| Géants | global : troncs millénaires (16) | 5 axes |
| Fontaine | global : eau (20) | rayons |
| Chants, Éclosion, Coassée | **locaux** : oiseaux, fleurs, grenouilles | un nœud et ses barres |
Son : `voix.js` (écrit par `tools/voix.py <mix>`, 1 min 20) suit la mélodie, le bourdon, les insectes et les chants d'oiseaux ; **à relancer si l'audio change**. Dans ces phases, les 21 events et les variations automatiques calés sur l'ancien audio ont été retirés ; sauvegarde : `clean/backups/avant-refonte-foret-20261219/`. Les autres phases gardent les anciens effets. Ne pas relancer `auto-layers.py` sans vérifier qu'il n'y remet rien.

## Ambisonie du mix (22 déc. 2026, choix de l'auteur)
Répartition **« tout autour »** (pas « face au nord ») : un son à droite s'entend à l'est, sans avant ni arrière ; une animation qui le suit va à l'est et garde son côté avant ou arrière.

**Oiseaux : placement très marqué autour du dôme** (règle de l'auteur). Toute animation d'oiseau va franchement du côté de son chant, même si l'écart est faible dans le son. Les autres animations suivent leur son avec une exagération plus légère.

## Les 16 phases restantes (20 déc. 2026, **validées par l'auteur le 22 déc. 2026**)
Phases 3b1, 4, 4b, 4b1, 5, 6, 6b, 10, 11, 12, 13, 14, 15, 17, 18, 19 dessinées selon l'ensemble de règles (`docs/moteur-effets.md`, « Dessiner avec les barres »). Onze effets nouveaux, détail dans le descriptif : Saccade, Infra, Ouh, Claves, Sève, Peaux, Vertige, Bricole, Infini, Orgue, Clarines. Feuillage, Plumage, Ramage, Lucioles et Grenouilles (ancienne génération) ne servent plus dans aucune phase.
- **Fil de la nuit tribale** : la ronde (Transe) se resserre de la phase 6 à la phase 11 et change de couleurs à chaque morceau (violet glacé, puis magenta et or, puis vert et jaune) ; la phase 12 passe à l'hypnose (Vertige).
- Les 11 events et 7 variations automatiques qui restaient étaient calés sur l'ancien audio : retirés. Sauvegarde : `clean/backups/avant-barres-20261220/`.
- Les phases déjà validées n'ont pas été touchées.

## Events dans les moments vides (20 déc. 2026, **validés par l'auteur le 22 déc. 2026**)
Demande de l'auteur : peu d'events, surtout là où l'image « fait vide ». 18 events, 5 types, tous dessinés avec les barres ; posés par la page, calés sur un son réel, couleurs de la phase, place et taille différentes à chaque fois. Les anciens events (Parade, Colibri, Duo, Envol, CriAra, Floraison) ne servent plus.
| Event | Ce qu'on voit | Où |
|---|---|---|
| Migration | vol d'oiseaux en V qui traverse le dôme | 0:11 ; 9:15 ; 43:39 |
| Regard | deux yeux à pupille fendue s'ouvrent, clignent, se ferment | 11:53 ; 20:36 ; 21:32 ; 26:08 ; 36:24 |
| Craquement | le bois se fend du sol vers le sommet, puis la sève le remplit | 14:34 ; 14:43 ; 15:05 ; 15:15 |
| Dominos | rangée de barres qui tombe en cascade | 33:33 ; 35:05 ; 35:34 |
| Goutte | goutte depuis le sommet, ronds dans l'eau | 37:05 ; 37:47 ; 38:21 |
Pour Goutte et Dominos, c'est l'impact (30 % et 25 % de la durée) qui tombe sur le son, pas le début. Trouver les vides : `tools/mesure-vide.js`.

## Phases 1, 1b et 18 retouchées (22 déc. 2026 ; **validées par l'auteur**)
- **1 et 1b** : Canopée en mode `feuilles` (demande de l'auteur : « comme si de vraies petites feuilles bougeaient ») : petites feuilles en masses irrégulières qui dérivent, chaque feuille frémit à son rythme et montre son revers pâle sous les rafales, taches de soleil (`sun`). Reprise d'après une vidéo de vent dans les feuilles choisie par l'auteur (mesures image par image : 24 à 64 % de l'image bouge, 2 à 4 retournements par seconde selon le vent) : état du vent lent (calme → vent fort, 1 à 3 min), frémissement permanent dont la vitesse suit le vent, balancement des branches, bords des masses qui scintillent ; mesuré sur le dôme : 16-25 % (1) à 55 % (1b) de lumière qui bouge, 2 à 5 retournements/s. C'est l'exception « image détaillée » de la règle n° 1. Les palmes et les herbes ne sont plus dessinées dans ces phases.
- **18** (Forêt mystérieuse, « pas assez lente et mystérieuse ») : plus sombre (lumière moyenne 0,18 → 0,10, noir 36-41 % → 40-56 %), un tiers de mouvement en moins ; Géants vert sapin sombre et or vieilli, lumière qui monte en 8 s ; orgue bleu nuit qui retombe bas après le paroxysme ; cloches plus rares (une toutes les 4,5 s au début, 1,6 s à la fin), résonance 5,5 s.
- Seconde reprise de 1 et 1b (demandes de l'auteur) : couleurs adoucies (`sat` 0,62), teintes naturelles de feuillage seulement (vert jaune, olive, vert sombre bleuté : `tint`), feuillage qui couvre le dôme (`dens` 0,8, 21-30 % de noir : exception voulue à la règle des 40 %), frémissement plus lent (1,6 à 2,8 retournements/s). Réglage d'outil `fond:1` : le feuillage est posé derrière, les oiseaux, le saxophone et la fleur le **remplacent** au lieu de s'y ajouter.
- **Transition feuilles → palmier** de 3:30 à 6:30 (phases 2 et 2b, `morph:[210,390]`) : les feuilles se retirent d'abord entre les palmes, puis sur les palmes, qui se dessinent à leur place ; teinte et force des feuilles gardées (`flook`, `lvf`) pour qu'il n'y ait aucun saut à 5:05.
- Troisième retouche : feuilles irrégulières (longueur, écart, parfois chevauchées ou trouées, pointe décentrée, éclat propre à chaque feuille) au lieu de pointillés réguliers.
- Sauvegarde : `clean/backups/avant-secondaires-20261222/` (même état de départ).

## Accalmies de la techno tribale (22 déc. 2026, demande de l'auteur, **validées**)
- Six accalmies repérées sur la forme d'onde (−7 à −12 dB, basse et percussions coupées, médiums et aigus gardés) deviennent des sous-phases : 7b (21:41), 7d (22:54, la ronde revient à 23:11), 10b (23:59), 11 (26:07, entrée calme de 7 s), 11c (27:42), 11e (29:05) ; reprises : 7c, 10c, 11b, 11d, 11f (copies des effets du morceau). Pas d'autre accalmie dans 6, 6b et 12.
- Vocabulaire commun des accalmies (un look) : la ronde s'efface en 3 s ; **Infini** lent (bandes en hélice qui montent, ou descendent pour la seconde accalmie d'un morceau) ; **Marais** (reflets lents au pied) ; **Stridule** ; grenouilles et oiseaux du morceau gardés ; couleurs du morceau, assombries (≈ 40 % de noir, 3 à 4 fois moins de mouvement).
- Les variations d'intensité s008 à s012 (creux dans les cassures) sont supprimées : les sous-phases les remplacent. Sauvegarde : `clean/backups/avant-accalmies-20261222/`.

## Anims secondaires (22 déc. 2026, à la demande de l'auteur, **validées**)
Le mix n'en avait aucune. Elles sont toutes tirées d'une primaire (variations d'intensité dans `layers.js`, ids `s001`…`s012`) et suivent la forme du morceau, que les primaires ne suivent pas : elles réagissent aux frappes, pas au volume.
- **Cassures** (le son retombe, la batterie continue) : la primaire s'atténue de moitié, remonte dans les 6 dernières secondes et s'éclaire (×1,3) à la reprise. Phases 13:05 (Canopée), 14:30 (Sève, Claves), 21:30 (Transe), 23:17 (Transe, Peaux), 26:07 (Transe, Claves).
- **Montées** : 09:41 (Saccade, Arpège jusqu'à la trap), 18:30 (Transe, Peaux, 18:30 → 18:55).
- Écartées car déjà dessinées par les primaires : partie calme de 20:31 (Transe et Peaux entrent par leurs fenêtres), ralentissement de 32:45 (Vertige s'éteint par sa fenêtre), montée de 32:59 (Bricole grandit seule), éclat de 10:00 (Saccade trop rare). Les primaires qui suivent déjà le volume (Infra, Géants, Fontaine) n'en ont pas.
- Mesures : creux −13 à −40 %, reprises +7 à +17 %, ni saut nouveau ni valeur invalide, noir inchangé. Sauvegarde : `clean/backups/avant-secondaires-20261222/`.

## De la forêt millénaire à la fin : l'automne, puis le vert (22 déc. 2026, demande de l'auteur, **validé**)
- **Récit** : le feuillage de la phase 1 (`mode:'feuilles'`, `fond:1`) revient dans la phase 16, sombre entre les troncs, et tourne à l'automne feuille après feuille (`turn` : 0 → 35 % en 16, 60 % en 17, tout or, rouille et pourpre brun à la fin de 18). La phase 19 est le cœur de l'automne, puis le vert repousse de 43:18 à 43:52.
- **Phase 17** : Infini passe du bleu violet à la rouille et l'or (`#7A2E0E` → `#F2B34A`), l'oiseau en blanc chaud. Même mouvement qu'avant.
- **Phase 18** (validée le 22 déc.) : rien d'enlevé ni accéléré ; seul un feuillage très sombre s'ajoute derrière et s'efface devant l'orgue (39:50).
- **Phase 20** : **feuillage verdoyant et calme** (consigne de l'auteur). Fontaine et Chœur gardés mais ralentis : une vague toutes les 3,2 s au lieu de 1,15 s, sans éclaboussure vive (`soft`), un halo toutes les 5 s au plus (`gap`, `att`), un seul oiseau. Mesure : moitié moins de mouvement, 7 fois moins de sauts de lumière.
- **Secondaires** `s008` à `s012` (le feuillage suit le saxophone, l'orgue et les voix ; l'eau suit les chants). **Events** : `Chute` (feuilles mortes qui descendent en se balançant) à 38:34, 39:24, 40:36, 41:48, 42:54 et 43:21, de plus en plus nombreuses.
- Sauvegarde : `clean/backups/avant-ambisonie-20261222/`.

### Notes de collaborateurs
(à ajouter sous un titre `### Notes de <utilisateur>`)

<!-- STYLE-MIX:DEBUT (géré par « Gérer ce Mix ») -->
Règle : toute animation de ce mix respecte la description globale et s'inspire de ces couleurs et de leurs nuances (teinte à ±15°, variations de clarté, fondus doux entre couleurs voisines). Parts de lumière à viser : dominante ≈ 50 %, importante ≈ 25 %, tertiaire ≈ 15 %, accent ≈ 8 % (touches sur les détails), flash ≈ 2 % (uniquement éclats brefs et coups forts). Le descriptif d'une phase prévaut : une couleur qu'il nomme peut être utilisée même si elle n'est pas dans le nuancier.

## Description globale du mix
Une forêt tropicale vivante en 45:10 : oiseaux très spatialisés, électro, trap puis techno tribale. Le dôme est la canopée, vue d'en dessous.
Déroulé : aube et matinée, oiseaux-synthés et trap (8:24), tourterelles (12:41), bois vivant (14:30), techno tribale, oiseaux de nuit, insectes, grenouilles (18:30), électro (32:59), forêt millénaire puis mystérieuse (36:23), fontaines et chants magiques (43:36).
Chaque oiseau a sa couleur et son territoire. Sa lumière part d'où vient son chant : stéréo, ou position posée dans AMBISONIE.
Un instrument = un geste, le même tout le mix : didgeridoo et voix sur les couronnes, saxophone ou flûte en ligne qui court, percussions en pulsations et rondes, synthés en cascades.
Ce qui existe dans la nature doit se reconnaître : feuillage, troncs, eau, fleurs qui éclosent.
Effets globaux (feuillage, nuit, eau) et locaux (oiseau, fleur, grenouille) restent séparés. Au plus 3 éléments locaux à la fois, environ 40 % du dôme en noir.
Dessiner avec les barres et les nœuds, jamais avec une image peinte, sauf pour un effet très organique et détaillé (un feuillage sous le vent, par exemple). Chaque effet global a ses barres : rayons, couronnes ou bord.
Feuillage vert, turquoise pâle au sommet, au plus 3 couleurs d'oiseaux par phase. La nuit : bleu-vert sombre, violet, blanc lunaire.
Ambiance organique, qui respire, jamais agressive ; la techno tribale est dense mais reste une forêt.
Chaque instrument part de son stem. Fondus entre phases, jamais abrupts.

## Nuancier du mix
Couleurs choisies : #2d6a4f, #95d5b2, #00a896, #4cc9f0, #caf0f8, #7209b7, #ff007f, #ffb703
Rôles : dominante (≈ 50 %) #2d6a4f ; importante (≈ 25 %) #95d5b2 ; tertiaire (≈ 15 %) #00a896 ; accent (≈ 8 %) #4cc9f0, #caf0f8, #7209b7, #ff007f, #ffb703
Nuances conseillées : #0b3014 #1a4d30 #2d6a4f #46816c #649387 | #6b926d #7fb38e #95d5b2 #afeed4 #cbffef | #00684c #00886f #00a896 #48bfb7 #7cd1d1 | #008b9b #1faac6 #4cc9f0 #80e0ff #b2f2ff | #8fafb0 #abcfd3 #caf0f8 #d8f8ff #dff6ff | #2b0074 #4c0098 #7209b7 #9038bf #a65cbc | #a00067 #d10075 #ff007f #ff5085 #ff8592 | #c17200 #e29300 #ffb703 #ffd857 #fff191

<!-- STYLE-MIX:FIN -->
