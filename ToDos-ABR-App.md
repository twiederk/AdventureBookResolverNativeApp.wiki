# Requirements
## Business
* arrange graph entries centered above their children


## Technical



# To-Dos
* fix test with Universum.abr
  * getChildren => getDeeperChildren
  * isLeaf => hasDeeperChildren
  * rename Universum.abr => UniverseOfInfinity
* test with all played books
* test with diamond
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


