# Requirements
## Business
* bug: view is not centered, when moving to another entry
* center label on x coordinates from label
* y coordinate of label can vary between of and even children to avoid overdrawing


## Technical
* inline TraversalBookRenderer.log()



# To-Dos
* check all unit and instrumented tests
* test: touch entry to move to it. Is this entry now centered properly?
* override onViewCreated of GraphFragment and call centerOnCurrentEntry there. Can the function initalCentering be removed then?

* calls of `GraphPanel.update() { guardedCenterOnCurrentEntry() }`
  * startup of app: `GraphFragment.onResume() { width = 0; height = 0 }`
  * swipe between fragments: `GraphFragment.onResume() { width = 1080; height = 1984 }`
  * click move button in EntryDialog: `ActionMoveOnClickListener.performClick() { width = 1080; height = 1984 }`
  * pan graph: `no call`



# Know-How



# Ideas
* add zoom of 10% and 25%
* animate move to graph entry (animate x and y coordinate, if also scale is animated the move would look like a jump)


