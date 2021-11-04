# Requirements
## Business
* arrange graph entries centered above their children


## Technical



# To-Dos
* implement TraversalBookRenderer
  * implement touch() or should it happen only in GraphCanvas?
    * fix tests with touch()
    * remove BookRenderer.touch()
* check graph of Starship Traveller book
* implement scaling in GraphCanvas
* replace use of DepthBookRenderer class with BookRenderer interface
* refactor TraversalBookRenderer.calculateEntry
  * does GraphEntry require property depth?
* What is the condition to use the width of current entry and not the width of its children?
  * only entry on this depth level
  * last entry on this depth level


# Know-How



# Ideas
* export graph to image
* bug: label of edges overlap entries in graph

