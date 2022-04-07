Chaos Grid is the anti-grid grid. It does the following:
* Turns common elements into inline-blocks 
* Uses either relative or absolute positioning of elements
* Offsets elements from the top, bottom, left, or right from the chaos-grid wrapper

## Overview
Chaos Grid turns the following child elements into inline-blocks: 
* a
* article
* blockquote
* code
* details
* div
* figure
* form
* iframe
* img
* nav
* p
* pre
* section
* video

Place any of the above elements within a container with the class **.chaos-grid**. 

By default, the following happens to all chaos-grid elements: 
* Displayed as inline-blocks
* Relative-positioned 
* Have minimum width of 10% of viewport, except img and video tags

This is only applied directly to child elements of the chaos-grid container. 

## Positioning Elements
Just like alternate realities, we can create chaos by making every other element either relative- or absolute-positioned.

### Relative Chaos
To make every other element relative-positioned. Simply apply the class **.relative** to the chaos-grid wrapper, and the following happens: 
* Odd-numbered elements are relative-positioned with z-index of 1
* Even-numbered elements are absolute-positioned with z-index of 2

ex: **.chaos-grid.relative**

### Absolute Chaos
Alternatively, can create absolute chaos by making every other element absolute-positioned. Apply the class **.absolute** to the chaos-grid wrapper. 
* Odd-numbered elements are absolute-positioned with z-index of 1
* Even-numbered elements are relative-positioned with z-index of 2

ex: **.chaos-grid.absolute** 

Additionally, we can create absolute chaos on every other 2nd, 3rd, 4th, or 5th element. To be this evil, we can apply any of the following classes to the chaos-grid wrapper: 
* **.absolute-seconds** - every 2nd element is absolute-positioned, z-index = 2
* **.absolute-thirds** - every 3rd element is absolute-positioned, z-index = 3
* **.absolute-fourths** - every 4th element is absolute-positioned, z-index = 4
* **.absolute-fifths** - every 5th element is absolute-positioned, z-index = 5

All other elements are relative-positioned with a z-index of 1. Example: **.chaos-grid.absolute-fourths** will make every 4th element absolute-positioned with a z-index of 4. 

## Orderly on Mobile
Chaos will reign on mobile by default. However, we may want to retain order on mobile devices for the sake and sanity of mobile users. Apply the class: **.orderly-on-mobile** to the chaos-grid wrapper. This will do the following on devices 667px and down:
* Makes all elements relative-positioned
* Displays all elements as blocks, 100% width max. 
* Resets all offsets to 0

Ex: **.chaos-grid.orderly-on-mobile**

## Offsets
We can offset elements from their original position within the chaos-grid wrapper. Elements can be either pushed or pulled from the top, bottom, left, or right. 

### Push vs Pull
Pushing an element means that it is moved in the positive direction, whereas pulling it is moved in the negative direction. By default, all pushed elements are moved by 1em, and pulled elements are moved by -1em. 

The default push / pull values can be changed in the _chaos-grid.css_ file. 