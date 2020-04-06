### How it works
* Features flex-containers(rows) and flex-items (cells)...both are required to work
* excels at vertical centering and equal heights
* super easy to reorder boxes

### Flex-container (parent)
* `flex-direction` direction of rows
* `flex-wrap` direction of columns
* `flex-flow` short hand for writing direction & row
* `justify-content` determining distribution of the flex-items within the flex-container on the main axis...
  * how should space be allocated relative to the width of each item?
* `align-items` aligns our items on the cross axis

### Flex-items (children)
* most have to do with ordering...and how wide they are
* also how they're going to change size...based on their dimensions 
* `order` its any number...
* `flex: G S B;` short hand for these 3 properties
  * `flex-grow` how fast a box expands
  * `flex-shrink` how fast a box shrinks
  * `flex-basis` "width"...but use percentages or relative measures 

### Flexbox Grid
* bootstrap 4 is written in a flexbox grid
* pro tips...
  * you want to use margin and padding (i guess just more firm values vs flex...its more concrete controls) when 
    you want need to be more exact  
* flexbox grid is just a way of using flexbox to practically set up a grid system

