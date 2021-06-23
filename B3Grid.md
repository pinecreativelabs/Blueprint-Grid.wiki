B3Grid is a flexbox-based method to create layouts. 

## B3Grid Units
There are four types of B3Grid elements: 
1. Panes
2. Blocks
3. Bricks
4. Tiles

### Panes
Panes are elements that fill up the entire viewport, which can be evenly divided up into: 
* Full pane (1x1 = 1 pane)
* Halves (2x2 = 4 panes)
* Thirds (3x3 = 9 panes)
* Quarters (4x4 = 16 panes)
* Fifths (5x5 = 25 panes)
* Sixths (6x6 = 36 panes)

Panes cannot be nested within containers, as they will occupy the full viewport regardless. They are very useful for app layouts that need to be contained explicitly within a viewport. 

### Blocks
Blocks are flexbox units that are most ideal for standard web and application layouts. Blocks can be nested within panes, rows, other blocks, or within a CSS grid layout. 

### Bricks
Similar to blocks, bricks are flexbox units that are rendered as an inline block. These are ideal for creating a more compact layout, and they can be nested within panes, rows, blocks, or within a CSS grid layout. 

### Tiles
Tiles are flexbox units that are specific to unordered lists, and rendered as inline blocks. They are most ideal for small compact layouts, such as a menu or other UI design. Tiles can be nested within anything. 