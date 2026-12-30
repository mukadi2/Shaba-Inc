# Contribuer à Shaba Inc

Merci de votre intérêt pour le jeu ! Ce guide explique comment aider, même si vous ne programmez pas.

## Avant de commencer

- Lisez l'[objectif du jeu](docs/1-objectif.md), puis l'[histoire de base](docs/2-histoire-et-ville.md).
- Regardez si un [sujet](https://github.com/mukadi2/Shaba-Inc/issues) existe déjà.
- Pour une petite correction, comme une faute ou un lien cassé, proposez-la directement.
- Pour tout le reste, **ouvrez d'abord un sujet** et attendez une réponse. Vous éviterez de travailler pour rien.

> **Licence :** elle n'est pas encore choisie. Avant une contribution importante (code, dessin, musique, scène), demandez dans le sujet comment votre travail pourra être utilisé.

## Comment aider

| Vous aimez | Vous pouvez |
| --- | --- |
| Écrire | Relire les dialogues, proposer une scène, corriger des fautes |
| Les langues et la culture congolaises | Vérifier les noms, les mots en swahili et les détails de la vie quotidienne |
| Dessiner | Proposer des décors, des objets ou des personnages en pixel art |
| Le son | Proposer des ambiances, des bruitages ou de la musique |
| Programmer | Aider sur Godot, dès que le dossier `jeu/` existera |
| Jouer | Tester les versions et dire où l'on se perd ou s'ennuie |

## Les règles du jeu à respecter

1. **Tout est fiction.** Pas de vraie ville, de vraie personne, d'autorité ni d'entreprise réelle.
2. **Les enfants vont à l'école, jamais à la mine.**
3. **La mine n'est pas embellie**, mais on ne montre pas la violence pour choquer.
4. **Aucune communauté n'est moquée ou accusée**, ni par un nom, ni par un accent, ni par un rôle.
5. **Votre travail est à vous.** Ne copiez pas les images, les textes ou les sons d'un autre jeu. Si vous utilisez un élément libre, donnez son auteur, sa source et sa licence.

## Les conventions

### Textes

- Le projet est en français simple, avec des phrases courtes.
- Un dialogue tient en une ou deux phrases par réplique.
- Chaque scène donne un nouveau but au joueur, ou montre l'effet de ce qu'il vient de faire.

### Images

- Pixel art 2D, vu de dessus, sur des carreaux de **32 × 32 pixels**.
- Les images du personnage font **64 × 64 pixels**. L'ordre des directions est dans le [mode d'emploi du héros](heros/LISEZMOI.md).
- PNG à fond transparent, à la taille réelle, sans flou ni pixel à moitié transparent.
- Pour les écrans et les menus, suivez l'[identité visuelle](docs/6-identite-visuelle.md).

### Code

Ces règles serviront quand le projet Godot sera créé. Elles sont encore proposées.

- Godot 4 standard et GDScript.
- Les prix et les dialogues vont dans `donnees/`, jamais dans les scripts.
- Le jeu doit rester utilisable sur téléphone.

### Fichiers

Des noms en minuscules, sans accent ni espace, avec des tirets : `atelier-four.png`.

## Proposer un changement

Si Git est nouveau pour vous, ouvrez simplement un sujet et joignez votre texte ou votre image. Quelqu'un vous aidera à l'ajouter.

Sinon :

1. Faites une copie du dépôt avec le bouton **Fork**, puis récupérez-la :

   ```bash
   git clone https://github.com/VOTRE-NOM/Shaba-Inc.git
   cd Shaba-Inc
   ```

2. Créez une branche avec un nom clair :

   ```bash
   git switch -c dialogue-mama-masengo
   ```

3. Faites **un seul changement à la fois**, puis enregistrez-le :

   ```bash
   git add docs/2-histoire-et-ville.md
   git commit -m "Dialogue de Mama Masengo au marché"
   git push -u origin dialogue-mama-masengo
   ```

4. Ouvrez une **pull request** vers `main` et remplissez le modèle proposé. Pour un changement visuel, ajoutez une capture.

## Et après ?

La personne responsable du projet relit chaque proposition. Elle peut l'accepter, demander une modification ou la refuser si elle ne va pas dans le sens du jeu. Les décisions sur l'histoire et la direction du jeu lui reviennent.

Le projet avance sur du temps libre : une réponse peut prendre plusieurs jours.

En participant, vous acceptez le [code de conduite](CODE_OF_CONDUCT.md).
