# Requirements
## Business
* [DONE] Bug: missing update of GraphPanel by closing EntryDialog with ok
* [DONE] Bug: app crashes if adding an action pointing to the same id like the current entry



## Technical
* [DONE] update dependencies
* [DONE] support Android 12
* [DONE] remove dependency to jcenter
* [DONE] update to Koin v3
* [DONE] replace nhaarman with mockito-kotlin



# ToDos
* fix all unit tess
* fix all instrumented tests


# Kow-How
* Graphzeichnen: https://de.wikipedia.org/wiki/Graphzeichnen



# Ideas
* touch node on graph allows to change title of node
* current entry isn’t readable, because it is overdrawn by next entry
* implement zooming
* display transition text of current node
* don't use swipe to switch screens use tabs
* Motivations
  * Solve adventure box with a simple and easy to use tool
  * Render the graph of the book nicely
    * zoom
    * pan
    * everything is readable (numbers, nodes, transitions with text)
* start project with Godot to display graph
  * allow to zoom in and out
    * [Zooming with the mouse wheel · GDQuest](https://gdquest.com/tutorial/godot/2d/camera-zoom/)
  * allow to pan the camera
  * load graph from file

