# Le héros

Pixel art, vu de dessus, avec 8 directions. Chaque image mesure **64 × 64 pixels**, pour des carreaux de 32 × 32. Le personnage fait environ 40 pixels de haut.

| Fichier | Contenu | Vitesse conseillée |
| --- | --- | --- |
| `heros-repos.png` | 8 images par direction | 4 images par seconde |
| `heros-marche.png` | 12 images par direction | 14 images par seconde |
| `heros-course.png` | 10 images par direction | 16 images par seconde |
| `ombre.png` | L'ombre, à placer sous le personnage | |
| `apercu-*.gif` | Aperçus agrandis, à ne pas utiliser dans le jeu | |

Une ligne par direction, dans cet ordre : bas, bas-gauche, gauche, haut-gauche, haut, haut-droite, droite, bas-droite.

Dans Godot : filtre de texture sur « Nearest » et agrandissement par nombres entiers (×2, ×3, ×4). Le point au sol, entre les pieds, est à 32 pixels du bord gauche et 53 pixels du haut.
