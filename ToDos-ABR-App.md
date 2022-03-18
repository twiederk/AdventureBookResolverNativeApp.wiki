# Requirements
## Business
* [DONE] move GenericCommandPanel next to GraphPanel in tab order
* add WayMarkDropDown to allow to set way_mark of entry



## Technical




# To-Dos
* fix instrumented tests
   * f70e2870e7e85ec95689a4ed023dd3cbb455ef41 is the first bad commit: Added book entry title to EntryScreen
   * git bisect reset
   * create branch
   * create own view model for EntryScreen
* remove EntryDialog
* remove dialog_entry.xml
* remove EntryDialog tests
* Tests
  * KoinConfiguration
  * BookEntryViewModel



# Know-How



# Ideas
* EntryScreen
  * title must be fully selected to be replaced easily
* drop FragmentViewPager
* drop PlayerFragment
* drop InventoryFragment
* create GraphScreen => drop GraphFragment
* create SolutionScreen => drop GenericCommandFragment
* use compose navigation







