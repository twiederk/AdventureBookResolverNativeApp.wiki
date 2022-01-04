# Requirements
## Business
* use case
  * search for entries
  * set way mark (normal, way point, dead end) in entries of the search result



## Technical
* [DONE] The 'kotlin-android-extensions' Gradle plugin is deprecated. Please use this migration guide (https://goo.gle/kotlin-android-extensions-deprecation) to start working with View Binding (https://developer.android.com/topic/libraries/view-binding) and the 'kotlin-parcelize' plugin.



# To-Dos
* fix layout of BookEntryCard, WayMarkDropDown is to large
  * put WayMarkDropDown in separate line/row
* Use Surface with rounded corners for each BookEntryCard, instead of Divider
* add way mark to search result to allow setting the values (normal, way point, dead end)
  * Implement custom composable (see task type in to-do-compose udemy course)
* replace WayMarkColor by extension function/property
* add tests for WayMarkItem, WayMarkDrowDown, WayMarkColor
* remove way mark command from Generic Command Panel



# Know-How



# Ideas
* bug: if you create a new book the book.note of the old book is still visible in bookNoteEditText. Solution update according view model.
* GenericCommandFragment: SearchResult should display BookEntry in proper color of way mark




