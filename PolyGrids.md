As an added bonus, we've thrown in a couple extra options with a more creative layout design: PolyGrids! There are two PolyGrid methods: PolyGrid or IsoGrid. Both methods use unordered lists for the markup. 

### PolyGrid
PolyGrid is based on flexbox, and is most ideal for creating a visual link list. The max width of the PolyGrid container is 1200px, and is fully responsive. Markup is simple: use an unordered list with class **.polygrid**, and wrap an image and title text (**span.title**) within it, as well optionally add a _small_ tag to show a description within the span title. To make it a link, wrap the image and _span_ title within a link. The last list item should be an empty placeholder, which should be: **li.placeholder**. The placeholder is required. 

### IsoGrid
IsoGrid is based on CSS grid, and is most useful for a unique showcase of products or other featured content. IsoGrid is fluid-with, and is fully responsive. Apply class **.isogrid** to an unordered list, and the markup for each list item should have: 
* Two _div_ elements (each is a skewed "wall"). Any content can be placed within these. 
* Standalone _img_ tag. This can be wrapped within a link. 

