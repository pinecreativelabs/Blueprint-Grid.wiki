Intended primarily for printer-friendly content, Print Grid can be used to divide content up into columns. Create elements with up to 12 columns. Columns can have specified widths in either cm- or em-based units. 

## .printgrid
Apply the class **.printgrid** to any element that will be divided into columns, with gap spacing. This class uses the CSS variables _--colcount_ and _--colgap_ to apply a custom column count, and gap spacing for rows and columns. Column widths auto-fill the available space. 

## COLUMNS
**COLUMN COUNT:**

To specify how many columns should be created, apply class  **.cc-_X_**, where _X_ can be 1 - 12 (up to 12 columns). EX: **p.cc3** = paragraph divided into 3 columns.

**COLUMN WIDTHS:**

Column widths can be specified using either **em** or **cm** units. For centimeter-based widths, the values range in value from 1 to 12: **.cw-cm-X**

Where X is a value between 1 and 12. Alternatively, column widths can be specified by **em** values ranging in values incremented by 5, ranging from 5 to 30: **.cw-em-5/10/15/20/25/30**

**COLUMN GAPS:**

By default, _.pgrid_ creates 1em of gap spacing between columns. Use these classes to modify the amount of gap spacing:
* **.col-gap** - uses _--colgap_ variable to apply gap spacing
* **.no-gap** - removes gap spacing
* **.cg-2x** - doubles gap spacing (2em)
* **.cg-3x** - triples gap spacing (3em)
* **.cg-4x** - quadruples gap spacing (4em)
* **.cg-5x** - 5x the gap spacing (5em)
* **.cg-6x** - 6x the gap spacing (6em)

**SPANNING COLUMNS**

A child element of a multi-column print layout can be made to span across all columns. Simply apply the following class to a child element: **.c-span**

## Paper Pages
Some content may be designed for specific paper page sizes, intended for printing. We've included some common paper page sizes, which _.pgrid_ content can be wrapped within. Wrap printable content within a paper page, like so: **.paper .page**.

**Page Sizes**

Paper page sizes can be specified by applying any of the below classes to a _.page_ (ex. **.paper .page.letter**). 
* **.a0** - 841 x 1189mm
* **.a1** - 594 x 841mm
* **.a2** - 420 x 594mm
* **.a3** - 297 x 420mm
* **.a4** - 210 x 297mm
* **.a5** - 148 x 210mm
* **.a6** - 105 x 148mm
* **.a7** - 74 x 105mm
* **.a8** - 52 x 74mm
* **.a9** - 37 x 52mm
* **.a10** - 26 x 37mm
* **.b5** - 176 x 250mm
* **.c5** - 162 x 229mm
* **.letter** - 8.5 x 11in
* **.gov-letter** - 8 x 10in
* **.half-letter** - 5.5 x 8.5in
* **.legal** - 8.5 x 14in
* **.gov-legal** - 8.5 x 13in
* **.tabloid** - 11 x 17in
* **.ledger** - 17 x 11in
* **.edp** - 11 x 14in
* **.jr-legal** - 5 x 8in
* **.ansi-c** - 17 x 22in
* **.ansi-d** - 22 x 34in
* **.ansi-e** - 34 x 44in
* **.arch-a** - 9 x 12in
* **.arch-b** - 12 x 18in
* **.arch-c** - 18 x 24in
* **.arch-d** - 24 x 36in
* **.arch-e** - 36 x 48in
* **.arch-e1** - 30 x 42in
* **.biz-card** - 2 x 3.5in

By default, paper pages have no padding. To add 1cm of page padding, simply apply class _.pad_ to a page container (ex. **.paper .page.pad**).

**LANDSCAPE ORIENTATION.** All paper pages are in portrait orientation by default. To change the orientation to landscape, simply apply the class **.landscape** to any page class (ex: **.letter.landscape**).