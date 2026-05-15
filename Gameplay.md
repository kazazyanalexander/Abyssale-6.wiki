# Gameplay

## Objectif final

Rétablir le courant dans la salle du réacteur. Pour cela, vous devez :

1. Explorer les 13 salles.
2. Collecter des objets (cartes, clé anglaise, combinaison de plongée…).
3. Échanger certains objets avec des PNJ pour en obtenir d’autres.
4. Déverrouiller les portes verrouillées.
5. Atteindre le réacteur et résoudre le puzzle électrique.

## Commandes principales

| Commande | Description |
|----------|-------------|
| `go nord/sud/est/ouest/haut/bas` | Se déplacer. |
| `look` | Réafficher la description de la pièce. |
| `take <objet>` | Ramasser un objet. |
| `drop <objet>` | Déposer un objet. |
| `inventory` / `inv` | Voir l’inventaire et le poids. |
| `eat <objet>` | Manger un objet (ex. cookie magique). |
| `use <objet>` | Utiliser un objet (clé, torche…). |
| `charge` | Charger le téléporteur (Beamer) dans la pièce actuelle. |
| `fire` | Se téléporter vers la pièce mémorisée. |
| `talk [nom]` | Parler à un PNJ (sans nom → popup). |
| `give <objet>` | Donner un objet à un PNJ (popup si `give` seul). |
| `back` | Revenir à la pièce précédente (si accessible). |
| `help` | Afficher l’aide. |
| `save <nom>` | Sauvegarder la partie (XML). |
| `load <nom>` | Charger une partie XML. |
| `test <fichier>` | Jouer un script de test (développeur). |
| `lang <en/fr/de/zh>` | Changer la langue à la volée. |
| `alea <salle>` | Forcer la destination de la salle Transporteur (mode test). |
| `quit` | Quitter le jeu (confirmation). |

## Stratégies

- **Exploration systématique** : notez les directions bloquées par une porte verrouillée.
- **Gestion du poids** : le cookie magique augmente votre capacité de transport ( +13 kg). Ne le mangez pas trop tôt si vous êtes chargé.
- **Beamer** : chargez-le dans une salle stratégique (ex. carrefour) pour revenir rapidement après une exploration.
- **Dialogues** : parlez aux PNJ ; certains vous donnent des indices ou acceptent des échanges.
- **Torche** : conservez-la pour l’easter egg (voir [[Easter egg|Easter%20egg]]).