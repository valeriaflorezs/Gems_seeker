# Gems Seeker: Educational Game Built on a Binary Search Tree

**English** · [Español](README.es.md)

2D educational adventure and puzzle game for school-age children, built with Pygame for the Data Structures 2 course. The player's inventory is a **binary search tree (BST) implemented from scratch**, keyed by each gem's power, and every game mechanic maps to a BST operation.

## BST operations in the game

| BST operation | Game mechanic |
|---|---|
| Insert | Collecting a new gem |
| Search | Traps and chests ask for a gem of an exact power |
| Delete (successor / predecessor) | An enemy takes a gem; if the exact one is missing, the closest node in power is removed |
| Maximum | The exit portal consumes the most powerful gem (`encontrar_maximo()`) |
| Traversals | Inventory view in in-order, pre-order and post-order |
| Closest match | If the exact gem for a chest is missing, the closest available power is used |

## Controls

- `W` `A` `S` `D` or arrow keys: move
- `Space`: trigger a special event (trap, special gem or search)
- `I`, `P`, `O`: show the inventory with each BST traversal

## Tech stack

Python 3 · Pygame · custom BST (`core/arbol_bst.py`, `core/nodo.py`)

## Getting started

```bash
git clone https://github.com/valeriaflorezs/Gems_seeker.git
cd Gems_seeker
pip install pygame
python main.py
```

## Project structure

```
main.py          # entry point
core/            # BST and node classes
game/            # world, entities and game loop
assets/sprites/  # gems, enemies, chests, portal
docs/            # project document (Spanish)
```

## Authors

- **Valeria Florez Sarmiento** · [GitHub](https://github.com/valeriaflorezs)
- Katherin Barrera López
- Nátaly Cárdenas
- Laura Rivera
