# Comet Fall (Pygame)

Petit shooter 2D en Pygame avec ennemis et pluie de cometes.

## Requirements
- Python 3.10+
- pygame (voir `pyproject.toml`)

## Run
```
python main.py
```

## Controls
- Fleches gauche/droite : bouger
- Espace : tirer
- Clic souris : demarrer la partie

## Structure
- `core/` : boucle et orchestration du jeu
- `entities/` : sprites (player, monster, projectile, comet)
- `systems/` : collisions et logique d'evenements
- `docs/` : notes d'architecture
- `PygameAssets-main/` : assets (images, sons)
