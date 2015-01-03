You may want to read [[Planned Features]].

This page will contain a thorough list of features provided through the engine.

# Entities

* Walkabout movement and animation control. Walking sprites/animations simply use GIFs with naming conventions. Animation support.
* HumanPlayer child class for manipulating walkabout data based on human input

# Tile map system

* Layer support (RGBA!)
* Passability
* TileSwatch class--tile pack standard used in painting layers
* Tilemap to string
* String to tilemap

# Render

* demo renderer, +render.render()+
* Viewport class: follows user after user goes off screen; zelda-style
* convert GIF animations to PygAnim/support for walkabout animations
* render layers in relation to z-index

# Misc.

* Dummy/debug resources
* Demo (test.py) shows off all features (hopefully)
* Easy configuration (hopefully)