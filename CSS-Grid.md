CSS Grid is an alternate method for creating layouts. Rows and columns are automatically formed, and auto-adjust to best fit content within them. Unlike the flexbox-based B3Grid method, there is less control over controlling the size (width and height) of each element. However, markup is much simpler and requires applying far fewer classes to elements. 

### Markup
Wrap elements within a container with the class **.grid**. By default, only one column will be created. To create multiple columns, also apply class **.col-_X_**, where _X_ can be between 1 and 6 (one to six columns). 

EX: **.grid.col-3** - creates a 3-column grid. 

**G A P S.** By default, there are no gaps between columns. Simply apply the class **.gap** to add column gap spacing. 