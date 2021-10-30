# Requirements
## Business
* display edge.label for next actions to line in Graph
* display message if action isn't added, because of missing label or id
  * `fun View.showSnackbar(message : String) { Snackbar.make(this,message,Snackbar.LENGTH_SHORT).show() }`
  * `fun Context.showToast(msg: String,length : Int) { Toast.makeText(this, msg, Toast.LENGTH_SHORT).show() }`



## Technical



# ToDos
* increase padding between GraphEntries of different depth
  * Try different passing sizes with app (250, 300, 350)
* fix unit tests
  * add labelX and labelY to unit tests



# Know-How



# Ideas
* Bug: When the app is started the graph is not centered properly