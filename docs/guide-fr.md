# Première simulation

[Téléchargements](../README.md#download-community) · [English](guide.md)

Dans la barre du haut, clique sur **FR** pour passer en anglais et sur **EN** pour revenir au français. La lune et le soleil changent le thème. Ces préférences restent sur cet appareil et ne modifient pas le projet ouvert.

Dans la version 0.3.28, clique sur **Accueil** pour quitter l’éditeur puis sur **Reprendre** pour retrouver ton projet. Enregistre tes modifications avant de fermer l’application. Filtre la bibliothèque avec **Toutes les catégories**. Sélectionne un composant ou un fil pour afficher ses commandes à droite ou, sur petit écran, dans une barre flottante. Les boutons **Annuler** et **Rétablir** se trouvent au-dessus du dessin.

La roue dentée ouvre les **Paramètres** pour choisir la langue et le thème, gérer la licence, consulter l’aide et rechercher des mises à jour. Le badge **PRO** à côté du nom de l’application indique que la licence est active.

1. Depuis l’accueil, ouvre **Démarrage étoile-triangle**.
2. Clique sur **Simuler**, puis sur **S1 · Marche**. Après trois secondes, le moteur passe de **Étoile** à **Triangle**.
3. Clique sur **S0 · Arrêt**. Redémarre, puis clique sur **F1 · Déclencher** pour simuler un défaut thermique. Après **F1 · Réarmer**, appuie de nouveau sur **S1**.
4. Choisis **Fin de simulation**. Double-clique sur un contact temporisé pour changer la durée. Enregistre une copie avec **Ctrl+Maj+S** ou **Cmd+Maj+S**.

## Dessiner et vérifier

- Choisis **Triphasé**, puis clique sur la feuille pour placer L1, L2 et L3.
- Appuie sur **W** et clique sur deux bornes. Ajoute des coudes en cliquant entre les bornes. Clique sur un fil pour créer une jonction. Un simple croisement laisse les fils indépendants.
- Appuie sur **Échap** pour terminer et sur **V** pour sélectionner. Un cercle rouge indique une borne libre. Clique sur **Analyser**, puis sur une anomalie pour la localiser.
- Donne le même repère à la bobine et aux contacts associés sur une même feuille. Appuie sur **0** pour recadrer.
- Enregistre le fichier `.schema` avec **Ctrl+S** ou **Cmd+S** avant de fermer. **Exporter en PDF** produit une copie A4 de la feuille active.

## Catalogue moteurs

Le catalogue est vide au départ. Dans **Catalogue moteurs**, choisis **Importer un catalogue**, ouvre le fichier fictif `examples/demo.json` fourni avec l’application, puis clique sur **Installer**. Les catalogues restent sur ton appareil. Les données d’une référence associée à un moteur sont enregistrées dans le projet.

La simulation est pédagogique. Elle ne valide pas la sécurité d’une installation réelle.

## Sens de rotation du moteur

En simulation, une flèche verte ↻ indique la marche avant et une flèche bleue ↺ la marche arrière. Le sens dépend de l’ordre des phases sur U1, V1 et W1. Pour le vérifier, ouvre **Démarrage à deux sens** et actionne S1, puis S0, puis S2. La flèche disparaît à l’arrêt. Elle reste absente si le sens est indéterminé, notamment en monophasé.

## Passer à Pro

Les essais sont valables pour le nombre de jours indiqué. Les licences peuvent durer plusieurs mois, plusieurs années ou être valables à vie. Chaque nouvelle clé, y compris une clé d’essai ou de lot, commence à sa première activation en ligne réussie. Les autres appareils partagent la même échéance. Retirer un appareil ne remet pas le compteur à zéro. Les clés déjà émises gardent leurs conditions. Les mois et années se calculent en UTC, au dernier jour du mois si nécessaire. Chaque clé d’un lot Entreprise ou Université s’active individuellement. Garde uniquement la clé qui t’est attribuée. Les anciennes licences restent valides.

1. Enregistre tes projets, mets Community à jour vers la version 0.3.26 ou ultérieure et ferme Pro s’il est ouvert.
2. Choisis **Passer à Pro → J’ai déjà une clé**, colle la clé de ton reçu Gumroad ou ta clé Schema et active-la en ligne. Si la commande est en attente, attends une minute et réessaie avec la même clé. Si la licence est déjà active, choisis **Gérer la licence → Installer et ouvrir Pro**.
3. Community télécharge le paquet privé, vérifie sa signature et lance l’installation. Sur Mac Apple Silicon, Pro se place dans ton dossier Applications personnel (`~/Applications`). Sous Windows x64, l’installation concerne ton compte utilisateur. Suis les indications du système.
4. Pro s’ouvre et Community se ferme. Les deux applications restent installées. Pour la suite, lance **Grupedia Schema Pro** avec le même compte système. Autorise l’accès au trousseau si nécessaire. Si Pro le demande, saisis la même clé. Reconnecte-toi au moins tous les 30 jours.
5. Rouvre tes projets. Au premier accès au catalogue, Pro copie ta bibliothèque Community si celle de Pro n’existe pas encore. Les bibliothèques évoluent ensuite séparément.

Si l’installation échoue, réessaie dans **Gérer la licence**. L’activation reste sur ton appareil. L’installateur seul ne permet pas d’activer un autre ordinateur. Garde la clé et les anciens ZIP de livraison confidentiels.

## Sélecteur à deux positions

Dans **Commande**, place un **Sélecteur NO** et un **Sélecteur NF**. Donne-leur le même repère, par exemple **SA1**, pour les commander ensemble. Dans **Simuler**, clique sur le sélecteur ou sur **SA1 · Position 0**. En position 1, le contact NO se ferme et le NF s’ouvre. La position reste maintenue jusqu’au prochain clic. La simulation suivante démarre en position 0.

Ouvre `examples/Selecteur.schema` dans le téléchargement pour essayer avec deux voyants. Les fichiers qui utilisent ces symboles nécessitent la version 0.3.13 ou une version ultérieure.

## Simuler une commande en 24 V

Ouvre `examples/Transformateur.schema`, clique sur **Simuler**, puis bascule **SA1**. Le secondaire de T1 alimente la bobine KM1 en 24 V. Le contacteur KM1 ferme alors le circuit triphasé du moteur.

Pour créer ton schéma, sélectionne **Commande → Transformateur**. Double-clique sur T1 pour régler les tensions. Le réseau simulé fournit 400 V entre deux phases et 230 V entre phase et neutre sur P1 et P2. Utilise S1 et S2 comme les deux extrémités de la boucle de commande isolée. Double-clique sur une bobine ou un voyant pour préciser sa tension nominale. Un champ vide accepte toute tension.

La simulation signale une tension incompatible ou un court-circuit au secondaire. Elle ne modélise ni les courants ni les pertes et ne valide pas une installation réelle.

## Choisir Simple ou Avancé

Arrête la simulation puis choisis le mode dans l’**Inspecteur** à droite ou, si la fenêtre est étroite, au-dessus de la bibliothèque de composants. Le fichier enregistre ce choix par feuille. **Simple** conserve le fonctionnement précédent, y compris les contrôles du transformateur et des tensions renseignées pour les bobines et les voyants.

En **Avancé**, double-clique sur un appareil pour saisir ses valeurs. Pour un contact temporisé, sélectionne-le et clique sur **Caractéristiques électriques** afin de conserver l’accès au réglage de la durée.

- **Sources** — Le triphasé utilise la tension entre phases (400 V par défaut) et la phase simple utilise la tension phase-neutre (230 V par défaut). La limite de courant s’applique par phase. Les charges déterminent le courant demandé.
- **Charges** — La tension nominale est obligatoire pour les moteurs, bobines et voyants alimentés. Sans référence, les puissances proposées sont respectivement 750 W, 10 W et 5 W. Le moteur utilise la tension de ligne du couplage simulé. Une référence fournit ses valeurs de catalogue. En cas de changement de puissance ou de tension, le courant est estimé avec le rendement et le facteur de puissance disponibles. Chacun vaut 1 par défaut.
- **Limites** — Les champs de limite vides restent sans contrôle. La puissance maximale du transformateur est en VA, celle de la source et des contacts en W. Ouvre **Mesures estimées** pour voir le courant et la puissance. Pour un appareil à plusieurs pôles, le courant affiché est celui du pôle le plus chargé.
- **Alertes** — Une tension manquante ou insuffisante bloque la charge. Une surtension simule un dommage immédiat. Une surcharge déclenche une protection ou une source, ou simule une panne sur un autre appareil. Clique sur une alerte pour localiser l’appareil. Réinitialise ou termine la simulation pour effacer les pannes.

**Essai** — Ouvre `examples/Avance.schema` dans les fichiers de l’installateur, lance la simulation et bascule SA1. Observe les mesures. Arrête la simulation, change la tension nominale de M1 à 230 V puis répète l’essai. Le modèle signale la surtension de M1 sur le réseau 400 V.

Ce modèle pédagogique compare strictement les valeurs nominales. Il additionne les intensités sans déphasage et attribue la charge au chemin conducteur le plus court en cas de chemins parallèles. Il ne reproduit pas les transitoires de démarrage, les variations de couplage des enroulements, les courbes de déclenchement ou l’échauffement. Il ne permet pas de dimensionner ou de valider une installation.

## Tester les protections et le sectionneur de commande

1. Ouvre `examples/Protection.schema` dans la version 0.3.27 ou ultérieure. Lance la simulation et passe SA1 en position 1. Q1 protège le circuit du moteur et son contact auxiliaire porte le même repère. Q2 commande séparément le circuit 24 V. Ouvre Q2 pour observer la chute de KM1. Remets SA1 sur 0 avant de refermer Q2.
2. Dans **Commande**, le sectionneur 1P ouvre un conducteur et le 2P ouvre deux conducteurs ensemble. Donne un repère distinct à chaque appareil indépendant. Un **Contact Q** suit le sectionneur ou le disjoncteur de même repère.
3. Dans **Protection**, choisis le disjoncteur simple ou magnétothermique, en 1P ou 3P. En mode simple, les deux types s’ouvrent et se ferment manuellement. En mode avancé, le simple déclenche immédiatement si sa limite configurée est dépassée.
4. Pour tester la surcharge dans cet exemple, termine la simulation, double-clique sur Q1 et règle Ir à 2 A. Redémarre et actionne SA1. Après deux secondes de surcharge continue, Q1 déclenche. Le seuil magnétique Im vaut Ir multiplié par le coefficient choisi. À partir de Im ou sur un court-circuit direct traversant l’appareil, le déclenchement est immédiat. **Réarmer** laisse le circuit ouvert. **Fermer** le reconnecte.

La simulation utilise un délai fixe et des conducteurs idéaux. Elle ne calcule ni la courbe constructeur, ni le courant de court-circuit réel, ni la sélectivité des protections. Ces réglages servent uniquement à l’exercice.

## Retrouver et régler les appareils

Dans les deux modes, ouvre **Appareils** avec **Ctrl+F** ou **⌘F** sur Mac. Cherche un repère, un type d’appareil ou une référence moteur sur la feuille active. Clique sur un résultat pour le localiser. La touche Entrée affiche le premier résultat.

En mode **Avancé**, hors simulation, clique sur **Tension manquante**. Filtre par exemple sur « bobine », vérifie la liste et saisis une tension commune. Seuls les appareils affichés sans tension nominale sont modifiés. **Ctrl+Z** ou **⌘Z** annule le groupe en une seule fois.

- **Moteurs** — Double-clique sur un moteur pour régler le rendement en pourcentage et le facteur de puissance de 0,001 à 1. La puissance saisie correspond à la puissance utile. La puissance absorbée et le courant estimé apparaissent dans la fenêtre. Le bouton **Rétablir la fiche moteur** reprend les données de la référence associée.
- **Mesures** — La carte du triphasé indique le courant de chaque phase. Les barres utilisent la limite réglée par phase ou, si elle est absente, le courant le plus élevé. Les mesures du transformateur distinguent puissance active (W) et apparente (VA). La limite du transformateur porte sur les VA. Clique sur une mesure pour retrouver l’appareil.
- **Pannes** — Clique sur une alerte pour la localiser. **Arrêter et régler** termine la simulation et ouvre les caractéristiques. Relance ensuite l’essai.

## Utiliser le multimètre

Le bouton coché sous **Mode de simulation** indique le mode de la feuille. **Simple** utilise le réseau 400/230 V et les puissances renseignées ou proposées par défaut. **Avancé** tient compte des réglages du réseau et des pannes. Termine la simulation avant de changer de mode.

1. Ouvre `examples/Avance.schema`, clique sur **Simuler**, puis sur **Multimètre** en bas à gauche du dessin.
2. En **V~ Tension**, clique sur les bornes S1 et S2 du transformateur T1. Les pointes A et B indiquent les deux points mesurés. L’écran affiche 24 V. Tu peux aussi cliquer sur des fils. Un troisième clic commence une nouvelle mesure.
3. En **A~ Courant**, clique sur le fil entre SA1 et la bobine KM1. Le fil se colore en orange. Bascule SA1 pour voir le courant passer de 0 à 0,5 A. La sélection reste en place quand tu actionnes les commandes.
4. Utilise la double flèche pour déplacer le multimètre, la gomme pour effacer la mesure et la croix pour le fermer. Les mesures ne modifient pas le câblage.

Un tiret indique une mesure indisponible, par exemple entre deux circuits isolés ou sur un fil dont le courant se répartit entre plusieurs chemins idéaux. Une valeur de zéro est affichée explicitement. Le courant est une estimation du modèle de simulation sans transitoires. Le modèle suppose des enroulements équilibrés pour les mesures en étoile et en triangle.

## Essayer le cycle électropneumatique

1. À l’accueil, ouvre **Cycle de deux vérins**. Clique sur **Simuler**, puis sur **S1 · Marche**. A sort, B sort, B rentre, puis A rentre. Les capteurs de fin de course font avancer le cycle. Une fois les deux vérins rentrés, appuie de nouveau sur S1 pour recommencer.
2. Observe les conduites bleues sous pression et la course des tiges en pourcentage. **P1** coupe l’air et suspend le mouvement. La commande électrique reste active et le mouvement peut reprendre dès que tu rétablis l’air.
3. Essaie **S0** pendant le cycle. La commande des électroaimants se coupe, les distributeurs reviennent au repos et les vérins rentrent si l’air est disponible.

Pour créer ton propre montage, ouvre **Électropneumatique**. L’outil de câblage reconnaît les conduites d’air. Sur le distributeur 5/2 du modèle, 1 reçoit l’air, 4 alimente le côté fond et 2 le côté tige. Les échappements 3 et 5 sont intégrés. Donne le même repère au distributeur et à son électroaimant, par exemple **Y1**. Pour le vérin **A**, utilise **A-** en position rentrée et **A+** en position sortie sur les capteurs NO ou NF.

### Pression et vitesse

Dans **Simulation → Cycle de deux vérins**, clique sur **Simuler**, puis fais défiler le panneau jusqu’à **Pression et débit**. P1 règle la pression de 0 à 12 bar. R1 et R2 règlent la sortie et la rentrée de A. R3 et R4 font de même pour B. Les modifications restent dans le projet. Hors simulation, double-clique sur le symbole pour saisir une valeur précise.

À 6 bar, règle R1 à 50 % et R2 à 100 %. Appuie sur S1. Le vérin A sort en 2,4 s et rentre en 1,2 s. À 0 %, le passage réglé est fermé, le passage inverse reste libre. Pour régler l’échappement, relie V au vérin et D au distributeur. Le régulateur côté tige règle la sortie et celui côté fond la rentrée.

La commande est en 24 V CC. Pour cet exemple, la vitesse relative est l’ouverture multipliée par la racine carrée du rapport entre la pression et 6 bar. Ce modèle pédagogique ne calcule ni les débits réels, ni les forces, ni la charge.

### Essayer les distributeurs

Ouvre **Distributeurs.schema** dans les exemples. Les cinq feuilles proposent un 5/2 bistable, un 5/3, un 4/2 et deux 3/2 (NF et NO) avec vérin simple effet. Dans les deux premières feuilles, S1 et S2 envoient une impulsion sur Y1 ou Y2. Le bistable conserve sa position. Le 5/3 revient au centre. Double-clique sur le 5/3 avant la simulation pour choisir le centre fermé, à l’échappement ou sous pression. Le modèle sans charge ne simule pas la dérive au centre.

### Menus sur ordinateur

**File** permet de créer, ouvrir et enregistrer un projet ou d’exporter une feuille en PDF. **Edit** permet de modifier, dupliquer ou supprimer une sélection et d’annuler ou rétablir une action. **View** règle le zoom, le cadrage, la grille et le panneau latéral. **Simulation** permet de lancer, arrêter ou analyser un schéma. Les commandes indisponibles dans le contexte actuel sont grisées.
