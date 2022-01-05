# Requirements
## Business
* use case
  * search for entries
  * set way mark (normal, way point, dead end) in entries of the search result



## Technical
* [DONE] The 'kotlin-android-extensions' Gradle plugin is deprecated. Please use this migration guide (https://goo.gle/kotlin-android-extensions-deprecation) to start working with View Binding (https://developer.android.com/topic/libraries/view-binding) and the 'kotlin-parcelize' plugin.



# To-Dos



# Know-How
* [When should I use Android Jetpack Compose Surface composable](https://stackoverflow.com/questions/65918835/when-should-i-use-android-jetpack-compose-surface-composable?)



# Ideas
* bug: if you create a new book the book.note of the old book is still visible in bookNoteEditText. Solution update according view model.
* clear view models after create or load book
* GenericCommandFragment: SearchResult should display BookEntry in proper color of way mark
* WayMark command should display book entries with list of BookEntryCards
* Remove Command.Search to remove @file:Suppress("unused")




