CSS Grid is an alternate method for creating layouts. Rows and columns are automatically formed, and auto-adjust to best fit content within them. Unlike the flexbox-based B3Grid method, there is less control over controlling the size (width and height) of each element. However, markup is much simpler and requires applying far fewer classes to elements. 

### Grid Markup
Wrap elements within a container with the class **.grid**. By default, only one column will be created. To create multiple columns, also apply any of the below classes to the _grid_ wrapper: 
* **.col-2** - two columns
* **.col-3** - three columns
* **.col-4** - four columns
* **.col-5** - five columns
* **.col-6** - six columns

Alternatively, you can use variables to define the number of columns and row height. Simply apply the class **.grid-vars** to apply the variables _--gridcols_ and _--gridrows_ to the _grid_ wrapper.

### Column Content Max/Min
Column content automatically adjusts to the width of the content, by default. However, we may wish to set the column width to adjust to either the widest (maximum) or narrowest (minimum) content widths. Apply either of the following classes: 
* **.col-max** - Sets the size of each column to depend on the largest item in the column
* **.col-min** - Sets the size of each column to depend on the smallest item in the column

**Example:** If we want a three-column grid that adjusts to the **widest** content, we would apply: **.grid.col-max.col-3**

### Equal Height Content
By default, the height of the row is dependent on the largest content within a row, making items within a row appear unequal. We can make each column in a row have the same height simply by applying the class **.fh** (full-height), which makes the child elements within a grid wrapper take on 100% of the height of the largest item within the row. 

**Example:** For a four-column row with the same height for all columns: **.grid.col-4.fh**

### G A P S
By default, there are no gaps between grid rows and columns. To add gap spacing, simply apply any of the below classes to the grid wrapper:
* **.gap** - uses variable _--gridgap_ to apply spacing between both rows and columns.
* **.colgap** - uses variable _--gridcolgap_ to apply spacing between columns only.
* **.rowgap** - uses variable _--gridrowgap_ to apply spacing between rows only.

### Column Flow
By default, elements flow horizontally in a row. To make elements flow vertically, simply apply the class **.col** to the grid wrapper. 

### Row Height
Row heights automatically adjust to height of the contained elements. However, row heights can be limited to adjust to proportions of the height of the viewport. Apply any of these classes to restrict row height based on viewport height: 
* **.rh-full** - each row fills up 100% of the height of the viewport
* **.rh-three-fourths/quarters** - 75% height of viewport
* **.rh-two-thirds** - 67% of height of viewport
* **.rh-half** - 50% of height of viewport
* **.rh-one-third** - 33% of height of viewport
* **.rh-one-quarter/fourth** - 25% of height of viewport
* **.rh-one-fifth** - 20% of height of viewport

### Start Positions
The first element in a CSS grid can made to start in either a column or row. To start in a column, apply the class **.c-start-_X_** to the first element, where _X_ can be 1 - 6. To start on a row, replace _c_ with _r_. 

EX1: **.grid.col-4 p.c-start-3** - Within a 4-column grid, the first paragraph will start in the 3rd column. 

EX2: **.grid.col-4 p.r-start-2** - Within a 4-column grid, the first paragraph will start on the 2nd row. 

### Spanning
Span elements across up to 6 columns or rows. To span any element across columns, apply the class **.c-span-_X_**, where _X_ can be 1 - 6. To span across rows, replace _c_ with _r_.

EX1: **.grid.col-5 div.c-span-2** - Within a 5-column grid, the div element will span across 2 columns.

EX2: **.grid.col-5 div.r-span-3** - Within a 5-column grid, the div element will span across 3 rows.

### Nesting
**IMPORTANT NOTE:** It is _NOT_ possible to nest a CSS grid within a Flexbox (B3Grid) layout. However, Flexbox layouts can be nested within a CSS Grid. 