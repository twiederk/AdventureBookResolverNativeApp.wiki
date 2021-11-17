# Requirements
## Business
* bug: view is not centered, when moving to another entry
* center label on x coordinates from label
* y coordinate of label can vary between of and even children to avoid overdrawing


## Technical
* inline TraversalBookRenderer.log()



# To-Dos
* bug: view is not centered, when moving to another entry
  * moving to other entry updates the current entry (ABR-Framework moveToNextEntry), but the GraphView hasn't called BookRenderer.render() sofar, so the center is calculated on the "old" current entry stored in GraphCanvas.graphEntries
  * solution idea: replace center with centerOnNode and provide current node from game.book to GraphCanvas


# Know-How



# Ideas
* add zoom of 10% and 25%
* animate move to graph entry (animate x and y coordinate, if also scale is animated the move would look like a jump)


