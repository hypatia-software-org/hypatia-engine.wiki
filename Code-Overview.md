The game engine package is currently divided into the following module:

  * [[Tiles Module|#tiles-module]]
  * sprites module
  * render
  * constants

Checkout +examples/exploremap.py+ for a functional demo.

= Tiles Module

You use 3D lists of tile names to create a +TileMap+:

```python
import tiles


blueprint = [
             [  # layer
               ['default', 'default', 'default'],  # row
               ['default', 'default', 'default'],
               ['default', 'default', 'default']
             ]
            ]
tilemap = tiles.TileMap('debug', blueprint)
```

You can save a +TileMap+ to file:

```python
tilemap_string = tilemap.to_string()

with open('test.tilemap', 'wb') as f:
    f.write(tilemap_string)
```

You can load a +TileMap+ from file:

```python
tilemap = tiles.tilemap_from_string(tilemap_string)
```

Each tile has its associated +TileProperties+, you can access them via their tile coordinates:

```python
tilemap[(3, 3)]
```

The +TileMap+ object is basically some meta data + each layer of tiles as a single image in a list:

```python
for surface in tilemap.layer_images:
    # do something with the layer image pygame surface
    pass
```

== TileSwatch

A +TileSwatch+ defines tile graphics and properties. A tile's properties are set in +tileswatch.ini+. Below the +TileSwatch+ we're defining is +'debug'+, which comes as a default +TileSwatch+ with Hypatia Engine:

```python
tilemap = tiles.TileMap('debug', blueprint)
```

Remember, a +TileSwatch+ is how +TileMap+ knows how to extrapolate +TileProperties+ and graphic data for blitting to the respective layer surface.

Hypatia Engine comes with a default +TileSwatch+ called _debug_ in +resources/tileswatches/debug+. The aforementioned directory contains:

  * block-bottom.png
  * block.png
  * block-top.png
  * default.png
  * swatch.ini
  * water.png

The PNG files are uniform size images for creating a tilemap. The swatch.ini file define the properties for the aforementioned PNGs (tiles!). Here's the default contents of said debug swatch _swatch.ini_:

```
# Swatch config file

#[master]

[tile_properties]
default=requires_feet
wall=impass_all
water=impass_all,requires_boat
block-bottom=impass_all
```

= sprites module

Graphical abstractions of game objects, e.g., player, enemy.

== Walkabout

A +Walkabout+ is just a collection of graphical representations of a stateful game object, like a human player, and its states of directions and actions. You can create a Walkabout for anything:

```python
hat = sprites.Walkabout('hat')
```

This will organize the sprites from +resources/walkabouts/hat+ (included by default in Hypatia Engine).

+Walkabout+ objects can have children +Walkabout+ objects. All this means is that a child +Walkabout+ position is always relative to its parent. If you draw the parent +Walkabout+, it draws its (if any) available children.

Assign the +hat+ +Walkabout+ as a child to a new player +Walkabout+:

```python
player = sprites.Walkabout(children=[hat])
```

+Walkabout+ can take a list of +Walkabout+ objects to assign as "children". In the instance above does not define the +Walkabout+ directory--it defaults to +debug+ (+resources/walkabouts/debug+).

= render module

= constants module

= game module