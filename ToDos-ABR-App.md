# Requirements
## Business
* [DONE] bug: view is not centered, when moving to another entry
* [DONE] center label on x coordinates from label
* y coordinate of label can vary between odd and even children to avoid overdrawing


## Technical



# To-Dos
* graph disappears after changing zoom
  * center is calculated on unzoomed data
* pan of graph doesn't work any more
* calls of `GraphPanel.update() { guardedCenterOnCurrentEntry() }`
  * startup of app: `GraphFragment.onResume() { width = 0; height = 0 }`
  * swipe between fragments: `GraphFragment.onResume() { width = 1080; height = 1984 }`
  * click move button in EntryDialog: `ActionMoveOnClickListener.performClick() { width = 1080; height = 1984 }`
  * pan graph: `no call`



# Know-How



# Ideas
* add zoom of 10% and 25%
* animate move to graph entry (animate x and y coordinate, if also scale is animated the move would look like a jump)


