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
