# Sauvegarde et chargement

Le jeu permet de sauvegarder l’état complet en XML et de le restaurer plus tard.

## Commandes

- `save <nom>` – sauvegarde dans `saves/<nom>.xml`.
- `load <nom>` – charge la sauvegarde.

## Que contient la sauvegarde ?

- Toutes les pièces (avec leur image).
- Les connexions, portes verrouillées, trappes.
- La position du joueur, son inventaire, son historique de déplacements, son poids max.
- L’état des personnages mobiles (position, stratégie, chemin).
- Le temps restant sur le minuteur.

## Format XML

Le fichier généré est auto-descriptif. Un exemple :

```xml
<game saveDate="2026-04-28T14:30:00" timeLeft="420">
  <rooms>
    <room key="room_sas" image="sas.gif">
      <type>normal</type>
      <exits>
        <exit direction="north" target="room_air"/>
      </exits>
      ...
    </room>
  </rooms>
  <player>...</player>
  <movingCharacters>...</movingCharacters>
</game>
```