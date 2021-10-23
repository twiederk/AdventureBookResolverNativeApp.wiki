# Requirements
## Business
* Bug: missing update of GraphPanel by closing EntryDialog with ok
* Bug: app crashes if adding an action pointing to the same id like the current entry
* Bug: current entry isn’t readable, because it is overdrawn by next entry



## Technical
* compile project
* install app on emulator
* update dependencies



# ToDos



# Kow-How
* Graphzeichnen: https://de.wikipedia.org/wiki/Graphzeichnen



# Ideas
* Motivations
  * Solve adventure box with a simple and easy to use tool
  * Render the graph of the book nicely
    * zoom
    * pan
    * everything is readable (numbers, nodes, transitions with text)
* implement zooming
* display transition text of current node
* don't use swipe to switch screens use tabs
* start project with Godot to display graph
  * allow to zoom in and out
    * [Zooming with the mouse wheel · GDQuest](https://gdquest.com/tutorial/godot/2d/camera-zoom/)
  * allow to pan the camera
  * load graph from file

