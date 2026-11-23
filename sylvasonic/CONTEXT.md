# Contexte du mix SYLVASONIC

Mix en préparation : une heure de musique, des oiseaux très spatialisés, une forêt tropicale, de la techno tribale. L'audio actuel est une **version de test de 23:17** ; le vrai mix durera environ 1 h, avec un descriptif complet plus tard.

Lis ce fichier au début de chaque session et mets-le à jour dès qu'une consigne durable apparaît (il est publié avec « publish phases »). Voir `../pyrobeats/CONTEXT.md` pour les conventions communes (règles sur les events) ; les couleurs et les effets de Pyrobeats ne se transposent pas ici.

## Règles de l'auteur
- **Un texte d'inspiration rédigé par une IA n'est qu'une piste, pas une consigne.** Il nourrit les idées (couleurs, ambiances) ; seules les demandes de l'auteur font foi.
- Modifier ce mix seulement à la demande de l'auteur.
- **Cinematic : aucune Pénombre** (règle de l'auteur, 23 nov. 2026) : le mode Cinematic ignore la variation « Pénombre » (le flou et les halos de la vidéo font déjà le contraste ; elle y faisait disparaître des barres entières). Elle reste active en 2D et 3D.

## Déroulé prévu (descriptif : `descriptif-sylvasonic.txt`)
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

### Notes de collaborateurs
(à ajouter sous un titre `### Notes de <utilisateur>`)
