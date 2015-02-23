# General

* installer
* code cleanup, optimization
* unit testing
* docstrings up-to-date

# Wiki

* More videos/screencast gifs of game.
* YouTube videos.
* Wiki needs instructions for the designer/easy instructions for sprites and such.

# algorithms

Generic structures for algorithms, i.e.:
* a*
* bsp

# render/effects

* surface/screen distortions
* nodraw replacements (tiles, color, image)
* test hat animations with actual animations to test anchoring.

# Procedural generation

* walkabout sprite generation from starting character info AND playtime
* map generation: flow maps, binary space partitions, etc
* foe generation, foe behavior generation

# Tile map

* Paralax
* 3d blueprint_from_string support
* set player pos
* cycle_palette added as tile_property; example is water tile; see swatch.ini
* AnimatedTile, with effects support, e.g., shift_pallete; reflect changes in Walkabout
* Fuller implementation/configuration of the anchor/Walkabout child system. test/debug with animated children. make animated hat/helmet?

# Entities

* generic npc
* pushable attribute for npcs
* npcs inherit from walkabout