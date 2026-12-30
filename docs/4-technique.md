# Technique

## Les choix

| Sujet | Choix | État |
| --- | --- | --- |
| Moteur | Godot | Décidé |
| Plateformes | Ordinateur et mobile | Décidé |
| Version | Godot 4 standard, sans .NET | Proposé |
| Langage | GDScript | Proposé |
| Image | 2D | Proposé |

Godot est gratuit et libre, et convient bien à la 2D. La version standard suffit pour GDScript et simplifie l'export vers mobile et web.

## Les plateformes

- **Windows, Android et web** peuvent être exportés depuis un ordinateur Windows.
- **iPhone** demande un Mac pour la compilation finale. On le garde pour plus tard.

## Les commandes

| Action | Ordinateur | Téléphone |
| --- | --- | --- |
| Se déplacer | Flèches ou ZQSD | Manette à l'écran, à gauche |
| Agir, parler | Espace ou E | Bouton d'action, à droite |
| Menus | Souris | Toucher |

L'écran est pensé d'abord pour le téléphone : textes d'au moins 16 px et boutons faciles à toucher avec le pouce.

## L'organisation prévue

```text
jeu/
  project.godot
  scenes/       lieux, personnages, interface
  scripts/      règles du jeu, sauvegarde
  donnees/      objets, prix, dialogues
  images/       décors et personnages
  sons/
```

Ce dossier n'existe pas encore. Les textes et les prix seront rangés dans `donnees/`, à part du code, pour pouvoir corriger un dialogue ou équilibrer le jeu sans toucher aux scripts.
