# Requirements
## Business
* [DONE] bug: view is not centered, when moving to another entry
* [DONE] center label on x coordinates from label
* y coordinate of label can vary between odd and even children to avoid overdrawing
* [DONE] add zoom of 10% and 25%


## Technical



# To-Dos
* bug: pan of graph doesn't work any more
  * GraphView.onDraw always calls guardedCenterOnCurrentBookEntry()
  * idea: add RenderMode to GraphView to decide if it is necessary to center on entry
    * update GraphViewKoinTest with renderMode
    * check movement via buttons in EntryDialog
* calls of `GraphPanel.update() { guardedCenterOnCurrentEntry() }`
  * startup of app: `GraphFragment.onResume() { width = 0; height = 0 }`
  * swipe between fragments: `GraphFragment.onResume() { width = 1080; height = 1984 }`
  * click move button in EntryDialog: `ActionMoveOnClickListener.performClick() { width = 1080; height = 1984 }`
  * pan graph: `no call`



# Know-How



# Ideas
* animate move to graph entry (animate x and y coordinate, if also scale is animated the move would look like a jump)


