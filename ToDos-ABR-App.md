# Requirements
## Business
* use case
  * search for entries
  * set way mark (normal, way point, dead end) in entries of the search result



## Technical
* [DONE] The 'kotlin-android-extensions' Gradle plugin is deprecated. Please use this migration guide (https://goo.gle/kotlin-android-extensions-deprecation) to start working with View Binding (https://developer.android.com/topic/libraries/view-binding) and the 'kotlin-parcelize' plugin.



# To-Dos
* add search result using compose
  * use view model to store search result
  * use view model to handle change of query and result
* add way mark to search result to allow setting the values (normal, way point, dead end)
* allow to expand search result to display note of entry
* remove way mark command from Generic Command Panel



# Know-How



# Ideas
* bug: if you create a new book the book.note of the old book is still visible in bookNoteEditText. Solution update according view model.




