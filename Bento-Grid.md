Bento Grid is a dynamic layout method that relies on vanilla javascript to create a layout. It automatically positions elements, depending on their size within a grid. Element dimensions can easily be specified using a data attribute (ex: data-bento="3x3").

Additionally, optional "filler" elements can be used to occupy available space. Elements will scale to size to accommodate their content.

The following vanilla javascript file will be needed: 

**/source/methods/js/bento-grid.js**

This script will automatically organize elements into a "best-fit" layout, depending on available space within a screen. Elements with specified dimensions will have inline grid-area CSS styles applied to them. 

## Markup
Wrap child elements ("Bento boxes") within a **.bentogrid** container. Apply the following data attribute to child elements to specify dimensions: **data-bento="2x2"**. Any child elements that do _NOT_ have this data attribute will be treated as "filler" elements, which will be used to fill up available space. 

```
<div class="bentogrid">
   <div data-bento="1x2">...content...</div>
   <div data-bento="3x2">...content...</div>
   <div data-bento="2x1">...content...</div>
   <div>...filler box 1...</div>
   <div>...filler box 2...</div>
</div>
```