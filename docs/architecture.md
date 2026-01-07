# Architecture

## Overview
`main.py` initialise Pygame et delegue la logique a `core/game.py`.
`Game` possede les groupes de sprites et orchestre update + render.

## Game Loop
1. Input dans `main.py` met a jour `Game.pressed`.
2. `Game.update()` : mouvement des sprites + charge de la barre d'evenement.
3. `Game.render()` : affichage sprites + barres (vie, evenement).

## Modules
- `core/game.py` : orchestration globale
- `entities/` : comportement des sprites
- `systems/collision.py` : helper unique de collision
- `systems/comet_event.py` : barre d'evenement + pluie de cometes

## Collisions
Toutes les collisions passent par `Game.check_collision()` qui delegue a
`systems/collision.py` pour garder un point d'entree unique.
