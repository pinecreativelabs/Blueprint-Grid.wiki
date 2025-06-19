B3Grid (Blocks and Bricks Base Grid) is a flexbox-based method to create layouts, and is comprised of "units", each of which has different behaviors. There is also an "Express" method, which is a lighter and simpler approach.

## B3Grid Express
This is a very simple method for creating Flexbox layouts. Child elements will be wrapped within the container class **.flex**. By default, flex items are in the row orientation. Modify the flex items with the following classes:
* **.flex** - default rows
* **.flex.column** - puts items into columns
* **.flex.reverse** - reverse row
* **.flex.columns.reverse ** - reverse columns
* **.flex.middle** - vertically centers items
* **.flex.start** - content positioned at start of container
* **.flex.end** - content positioned at end of container
* **.flex.around** - even spacing around items
* **.flex.evenly** - even spacing distribution within container
* **.flex.between** - even spacing between items
* **.flex.stretch** - items stretch to fill container
* **.flex.baseline** - items align on baseline

**ITEM WIDTH.** Child elements can have any of the following classes applied to specify a width for each column:
* **.sidebar** - 20% width
* **.main** - 80% width
* **.full** - 100% width
* **.half** - 50% width
* **.third** - 33% width
* **.two-thirds** - 66% width
* **.fourth** - 25% width
* **.fifth** - 20% width

These are responsive on screen sizes under 1200px. 

**EXAMPLE MARKUP.** A basic three-column layout with equal height items would be:

`<div class="flex stretch reverse">`
   `<div class="third">Item 1</div>`
   `<div class="third">Item 2</div>`
   `<div class="third">Item 3</div>`
`</div>`

## B3Grid Units
There are four types of B3Grid units: 
1. Panes
2. Blocks
3. Bricks
4. Tiles

### Panes
Panes are units that fill up the entire viewport, which can be evenly divided up into: 
* Full (1x1 = 1 pane)
* Halves (2x2 = 4 panes)
* Thirds (3x3 = 9 panes)
* Quarters (4x4 = 16 panes)
* Fifths (5x5 = 25 panes)
* Sixths (6x6 = 36 panes)

Panes cannot be nested within containers, as they will occupy the full width of the viewport, regardless. They are very useful for app layouts and dashboard pages that need to be contained explicitly within a viewport. 

Simply apply the class **.pane** to an element, and wrap **.block** elements within it. Let's say we want to create a 3x3 pane layout, so that there are 9 panes always contained within the viewport, we would wrap 9 **.block** elements within: 

**.pane.thirds**

If we add more than 9 elements to the above container, the 10th or more items won't be displayed. However, we could change that to **.quarters**, assuming there are at most 16 panes (or simply wrap the additional elements within another **.pane.thirds** unit). The maximum number of panes that can be displayed is 36 (**.pane.sixths** to create a 6x6 pane layout). 

It is also possible to divide pane units into full-height elements, so that each unit fills up the full height of the viewport. To create a four-pane layout with only 4 panes that fills up the full height of the viewport, we would do: 

**.pane.full.quarters**

Additional pane sizes can be specified as follows: 
* 3x2 (6 panes): **.pane.thirds.ph-halves**
* 4x2 (8 panes): **.pane.quarters.ph-halves**
* 4x3 (12 panes): **.pane.quarters.ph-thirds**
* 5x2 (10 panes): **.pane.fifths.ph-halves**
* 5x3 (15 panes): **.pane.fifths.ph-thirds**
* 5x4 (20 panes) : **.pane.fifths.ph-quarters**
* 6x2 (12 panes): **.pane.sixths.ph-halves**
* 6x3 (18 panes): **.pane.sixths.ph-thirds**
* 6x4 (24 panes): **.pane.sixths.ph-quarters**
* 6x5 (30 panes): **.pane.sixths.ph-fifths**

For example, we may wish to display our top 10 most popular items. Our best bet would be wrap 10 **.block** items within a **.pane.fifths.ph-halves** wrapper.

### Blocks
Blocks are flexbox units that are most ideal for standard web and application layouts. Blocks can be nested within panes, other blocks, or within a CSS grid layout. Simply wrap **.block** elements within a wrapper with either class: **.block-wrap** or **.row** (they are both flexbox wrappers). 

### Bricks
Similar to blocks, bricks are flexbox units that are rendered as an inline block. These are ideal for creating a more compact layout, and they can be nested within panes, blocks, or within a CSS grid layout. Wrap **.brick** elements within a **.brick-wrap** or **.row** wrapper. 

### Tiles
Tiles are flexbox units that are specific to unordered lists, and rendered as inline blocks. They are most ideal for small compact layouts, such as a menu or other UI design. Tiles can be nested within anything. Simply create an unordered list with the class **.tiles**!

***
## Containers
We can wrap blocks, bricks, and tiles within containers in order to restrict their width. 
* **.container** - standard container, up to 85em (approx. 1360px).
* **.container-960** - limits width up to 960px
* **.container-1200** - limits width up to 1200px
* **.container-1600** - limits width up 1600px
* **.container-fluid** - 100% width

***
## Direction, Alignments, Ordering
Out of the box, all elements flow horizontally in a row direction, and use a baseline alignment. These can be overridden by applying some classes to the unit wrappers. 

### Columns
Apply class **.col** or **.column** to any unit wrapper to make elements flow vertically (ex. **.block-wrap.col**). 

### Reverse
We can reverse the flow of elements so that elements go from last to first. This can be applied to both rows or columns. 
* **.row-rev** or **.row.reverse** - reverse row order
* **.col-rev** or **.col.reverse** - reverse column order

### Horizontal Alignments
We can horizontally align elements by wrapping them with a unit wrapper with these classes applied: 
* **.around** - items have space before, between, and after them
* **.between** - items have space between them
* **.evenly** - items have even spacing between them

### Vertical Alignments
To vertically align items, apply these classes: 
* **.top** or **.start** - aligns items at the top / beginning of wrapper
* **.bottom** or **.end** - aligns items at the bottom / end of wrapper 
* **.center** or **.middle** - aligns items in the center / middle of wrapper
* **.stretch** - items are stretched to fit container
* **.baseline** - aligns items on the baseline 

### Ordering
Apply these classes to individual items: 
* **.featured** - always displayed first, taking top priority
* **.first** - displayed first
* **.last** - displayed last

***
## Base Widths & Heights
Unit wrappers and individual items can have widths and heights defined.

Width and height values range from 5 to 100, incremented in values of 5 (ex. 5, 10, 15, ... ,90, 95, 100). Also supported are one-third and two-third widths (33, 34 and 66, 67 respectively). 

### Base Widths
Base widths can be applied to any element item, and are based on a percentage width of it's container. Apply the class **.bwX**, where X is a numeric value as stated above. 

EX1: **.block.bw75, .block.bw25** - two blocks, with the first occupying 75% width, the second occupying 25% width. 

EX2: **.brick.bw-one-third, .brick.bw-two-thirds** - two bricks, with the first taking up one-third, the second taking up two-thirds width.

EX3: **.bw20, .bw60, .bw20** - three items, with the first and third taking up 20% width each, and the middle block taking up 40% width. 

### Base Heights
Base heights are proportionate to the viewport height. Apply the class **.bhX**, where X is a numeric value as stated above. 

EX1: **.block.bh50** - the block will occupy 50% of the height of the viewport

EX2: **.brick.bh33** - the brick will occupy one-third of the height of the viewport

EX3: **.bh25** - the item will take up 25% of the height of the viewport

### Relative Heights
To make the height of an item relative to that of it's container, simply remove the b from a Base Height class: **.hX**. 

EX: **.h100** - the item will be equal to 100% of the height of it's container. 

### Quick Widths
A simple and quick way to create a layout with up to 6 columns, with responsive support. Apply any of the below classes to a wrapper element: 
* **.full** - single column at 100% width
* **.halves** - two columns at 50% width each
* **.thirds** - three columns at 33.33% width each
* **.quarters / .fourths** - four columns at 25% width each
* **.fifths** - five columns at 20% width each
* **.sixths** - six columns at about 17% width each

EX: **.row.fourths** - each item contained within this wrapper will be 25% of the width of the container. 

### Scaling (Growth Rates)
Items can be made to scale, or _grow_, in proportion to it's container. By default, all items grow at a 1:1 ratio, making all items of the same width, when no width-specific classes are applied. To adjust the ratio in which a specific item adjusts it's width in relation to the other items in a row, apply any of these classes: 
* **.g0** or **.no-grow** - removes growth ratio, making item appear as an inline item 
* **.g1** - default growth rate
* **.g2** - 2x item width in proportion to other items
* **.g3** - 3x item width in proportion to other items
* **.g4** - 4x the item width in proportion to other items
* **.g5** - 5x item width in proportion to other items
* **.g6** - 6x item width in proportion to other items

***
## Responsive Behavior
Some layouts may need to have specific widths or behaviors on various device sizes. Supported device (screen) sizes are: 
* **XX-Large** - TVs and Large Desktops (_>=1601px_)
* **X-Large** - Desktops (_>= 1201px_)
* **Large** - Laptops (_between 769 and 1200px_)
* **Medium** - Tablets (_between 481 and 768px_)
* **Small** - Standard Mobile (_between 321 and 480px_)
* **X-Small** - Small Mobile (_<=320px_)
* **XX-Small** - Wearables (_<=240px_)

### Screen Size Widths
In addition to using the base widths, screen-size-specific classes can be applied to any element. 
* **.xxl-_X_**
* **.xl-_X_**
* **.lg-_X_**
* **.md-_X_**
* **.sm-_X_**
* **.xs-_X_**
* **.xxs-_X_**

Where _X_ is a numeric value ranging between 5 and 100, incremented by a value of 5 (5, 10 , 15, ..., 90, 95, 100). Also supported are one-third and two-third widths (33, 34 and 66, 67 respectively).

For example, a three-column block layout could become two columns over one full column on a tablet device. To do this, our markup would be: 

**.block.bw33.md-50, .block.bw33.md-50, .block.bw33.md-100**

### Responsive Heights
Both base (viewport) and element heights have responsive support across devices.
For base (viewport) heights: 
* **.bhX-xxl**
* **.bhX-xl**
* **.bhX-lg**
* **.bhX-md**
* **.bhX-sm**
* **.bhX-xs** 

Where X is a numeric value ranging between 5 and 100, incremented by a value of 5 (5, 10 , 15, ..., 90, 95, 100). Also supported are one-third and two-third widths (33, 34 and 66, 67 respectively). 

For element heights (based on %), simply remove the **b** from the above classes. Note that **xxs** is NOT supported, since this covers devices 320px or less. For example, to make an element occupy 50% of the container's height on a medium device: **.h50-md**. If the element should occupy 50% of the viewport on a medium device: **.bh50-md**.

### Responsive Growth Rates
Apply growth rates to specific device sizes. Only works on blocks. 
* **.block.gX-** xxl / xl / lg / md / sm / xs

Where X is any value between 0 an 6. For example, a block could be made to grow 3x only on extra large devices, and 4x on extra extra large devices: **.block.g3-xl.g4-xxl**

### Responsive Alignments
Align items on specific screen sizes: 
* **.around-** xxl / xl / lg / md / sm
* **.between-** xxl / xl / lg / md / sm
* **.evenly-** xxl / xl / lg / md / sm

Note that alignments are NOT supported at the xs and xxs sizes. 

### Responsive Ordering
Like a boss, order items on specific screen sizes: 
* **.featured-** xxl / xl / lg / md / sm / xs / xxs
* **.first-** xxl / xl / lg / md / sm / xs / xxs
* **.last-** xxl / xl / lg / md / sm / xs / xxs