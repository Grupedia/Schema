# Première simulation

[Téléchargements](../README.md) · [English](guide.md)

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

## Passer à Pro

1. Enregistre tes projets. Si tu utilises Community 0.3.9, installe Community 0.3.11 pour accéder au bouton **Passer à Pro**. Choisis **Voir les offres** pour comparer les éditions. La boutique en ligne est en préparation.
2. Décompresse le ZIP privé reçu avec la licence. Clique sur **Passer à Pro → J’ai déjà une clé**, puis colle toute la clé du fichier **License.txt**. Active ta licence en ligne et reconnecte-toi tous les 30 jours.
3. Sur Mac Apple Silicon, ouvre le DMG et glisse Pro dans Applications. Sur Windows x64, décompresse aussi le ZIP interne avant de lancer le fichier EXE. Lance Setup.exe.
4. Lance Pro avec le même compte système. Si nécessaire, saisis la même clé dans **Gérer la licence**. Tu peux aussi activer Pro directement sans installer Community.
5. Rouvre tes projets. Lors du premier accès au catalogue, Pro copie la bibliothèque Community si celle de Pro n’existe pas encore. Les deux bibliothèques évoluent ensuite séparément.

Garde la clé et le ZIP confidentiels. En cas de fichier manquant, contacte la personne qui a fourni la licence.

## Sélecteur à deux positions

Dans **Commande**, place un **Sélecteur NO** et un **Sélecteur NF**. Donne-leur le même repère, par exemple **SA1**, pour les commander ensemble. Dans **Simuler**, clique sur le sélecteur ou sur **SA1 · Position 0**. En position 1, le contact NO se ferme et le NF s’ouvre. La position reste maintenue jusqu’au prochain clic. La simulation suivante démarre en position 0.

Ouvre `examples/Selecteur.schema` dans le téléchargement pour essayer avec deux voyants. Les fichiers qui utilisent ces symboles nécessitent la version 0.3.13 ou une version ultérieure.

## Simuler une commande en 24 V

Ouvre `examples/Transformateur.schema`, clique sur **Simuler**, puis bascule **SA1**. Le secondaire de T1 alimente la bobine KM1 en 24 V. Le contacteur KM1 ferme alors le circuit triphasé du moteur.

Pour créer ton schéma, sélectionne **Commande → Transformateur**. Double-clique sur T1 pour régler les tensions. Le réseau simulé fournit 400 V entre deux phases et 230 V entre phase et neutre sur P1 et P2. Utilise S1 et S2 comme les deux extrémités de la boucle de commande isolée. Double-clique sur une bobine ou un voyant pour préciser sa tension nominale. Un champ vide accepte toute tension.

La simulation signale une tension incompatible ou un court-circuit au secondaire. Elle ne modélise ni les courants ni les pertes et ne valide pas une installation réelle.
