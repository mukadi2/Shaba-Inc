# Le héros

Pixel art, vu de dessus. Chaque image mesure **32 × 48 pixels**, pour des carreaux de 32 × 32.

| Fichier | Contenu |
| --- | --- |
| `heros-marche.png` | 8 colonnes (les pas), 4 lignes (les directions) |
| `heros-repos.png` | 3 colonnes (debout, respiration, yeux fermés), 4 lignes |
| `ombre.png` | L'ombre, à placer sous le personnage |
| `apercu-marche.gif` | Aperçu agrandi, à ne pas utiliser dans le jeu |

Ordre des lignes : bas (face), gauche, droite, haut (dos).

Dans Godot : filtre de texture sur « Nearest », marche à 10 images par seconde, et agrandissement par nombres entiers (×2, ×3, ×4). Les pieds sont à 45 pixels du haut de l'image.
