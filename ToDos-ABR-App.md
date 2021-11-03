# Requirements
## Business
* arrange graph entries centered above their children


## Technical



# To-Dos
* add test
  * create graph
  * render
  * add entry
  * render
  * assert that internal data of TraversalBookRenderer is cleared
* implement TraversalBookRenderer
  * implement calculation of edges
  * implement center() or should it happen only in GraphCanvas?
  * implement touch() or should it happen only in GraphCanvas?
* scaling should happen only in GraphCanvas
* replace use of DepthBookRenderer class with BookRenderer interface
* refactor TraversalBookRenderer.calculateEntry
  * does GraphEntry require property depth?
* What is the condition to use the width of current entry and not the width of its children?
  * only entry on this depth level
  * last entry on this depth level


# Know-How



# Ideas
* export graph to image


