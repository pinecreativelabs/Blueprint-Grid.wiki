Intended primarily for printer-friendly content, Print Grid can be used to divide content up into columns. Create elements with up to 12 columns. Columns can have specified widths in either cm- or em-based units. 

## .pgrid
Apply the class **.pgrid** to any element that will be divided into columns. This is most ideal for paragraphs, although any element can be have this applied. 

### COLUMN COUNT
To specify how many columns should be created, apply class  **.cc-_X_**, where _X_ can be 1 - 12 (up to 12 columns).

EX: **p.pgrid.cc3** = paragraph divided into 3 columns.

### COLUMN WIDTHS
There are two measurement units that can be used to specify column widths: _em_ or _cm_.

### COLUMN GAPS
By default, _.pgrid_ creates 1em of gap spacing between columns. Use these classes to modify the amount of gap spacing:
* **.no-gap** - removes gap spacing
* **.cg-2x** - doubles gap spacing (2em)
* **.cg-3x** - triples gap spacing (3em)
* **.cg-4x** - quadruples gap spacing (4em)
* **.cg-5x** - 5x the gap spacing (5em)
* **.cg-6x** - 6x the gap spacing (6em)

## Paper Pages
Some content may be designed for specific paper page sizes, intended for printing. We've included some common paper page sizes, which _.pgrid_ content can be wrapped within. Wrap printable content within a paper page, like so: **.paper .page**.

### Page Sizes
Paper page sizes can be specified by applying any of the below classes to a _.page_ (ex. **.paper .page.a4**). 
* **.a0** - 
* **.a1** - 
* **.a2** - 
* **.a3** - 
* **.a4** - 
* **.a5** - 
* **.a6** - 
* **.a7** - 
* **.b5** - 
* **.c5** - 
* **.letter** - 8.5 x 11in
* **.gov-letter** - 8 x 10in
* **.half-letter** - 5.5 x 8.5in
* **.legal** - 8.5 x 14in
* **.gov-legal** - 8.5 x 13in
* **.tabloid** - 11 x 17in
* **.ledger** - 17 x 11in
* **.jr-legal** - 5 x 8in