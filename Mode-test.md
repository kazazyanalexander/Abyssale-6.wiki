# Mode test – pour développeurs

Le jeu dispose d’un mode test permettant de contrôler l’aléatoire, d’exécuter des scripts et de valider le comportement.

## Commande `alea`

`alea <salle>` force la salle Transporteur à vous téléporter vers la salle spécifiée (au lieu d’un choix aléatoire).  
`alea` sans argument désactive le mode forcé.

Exemple :
alea room_reacteur
go up # depuis le Transporteur, vous arriverez au réacteur
alea # on revient à l’aléatoire normal

text

## Scripts de test

La commande `test <fichier>` lit et exécute les commandes d’un fichier texte (dans `tests/`). Les lignes commençant par `#` sont ignorées.

Commandes spéciales dans les scripts :

- `roomis <salle>` – vérifie que la pièce actuelle est celle attendue.
- `roomhas <objet>` – vérifie que l’objet est présent dans la pièce.
- `roomhasnot <objet>` – vérifie l’absence.
- `playerhas <objet>`, `playerhasnot <objet>` – pour l’inventaire.
- `settestmode <salle>` – active `alea` pour tout le script.
- `cleartestmode` – désactive.

Exemple de fichier `tests/full.txt