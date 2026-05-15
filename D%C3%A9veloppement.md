# Développement – Architecture et contribution

## Architecture technique

Le jeu suit une architecture **MVC** :

- **Modèle** : `Room`, `Entity`, `Character`, `MovingCharacter`, `Item`, `Player`, `Door`, `TransporterRoom`…
- **Vue** : `GameGUI`, `TransitionPanel`, `OverlayManager`, `InventoryPopup`, `CharacterCallout`, `IntroductionPage`…
- **Contrôleur** : `GameEngine`, `Parser`, `Command` et ses sous‑classes.

### Packages principaux

| Package | Rôle |
|---------|------|
| `pkg_core` | Point d’entrée, moteur de jeu, GUI principale. |
| `pkg_command` | Commandes (`GoCommand`, `TakeCommand`, …). |
| `pkg_characters` | PNJ, joueur, entités. |
| `pkg_gameplay` | Salles, portes, transporteur. |
| `pkg_items` | Objets, factory. |
| `pkg_ui_components` | Éléments d’interface réutilisables. |
| `pkg_utility` | Sons, internationalisation, XML, directions. |
| `pkg_exceptions` | Exceptions métier. |

## Compilation et exécution

```bash
javac -d out $(find . -name "*.java")
jar cfe game.jar pkg_core.Game -C out .
java -jar game.jar
```