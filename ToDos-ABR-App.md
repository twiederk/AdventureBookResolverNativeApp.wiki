# Requirements
## Business
* [DONE] add export and import functionality
* load and save games only to internal files



## Technical
* update dependencies
* [DONE] GraphViewModel and BookViewModel are code smells



# To-Dos
* create LoadScreen
  * create mockup of LoadScreen
    * display list of files
    * load game by touching item in list of files
  * create LoadScreenViewModelTest
  * create LoadScreenViewModel
  * create LoadScreenComposeTest
  * create LoadScreen composable
  * connect menu option in GraphScreenDrawer with LoadScreen composable (ScreenRoute)
* add tests for FileHelper



# Know-How
* [Data and file storage overview](https://developer.android.com/training/data-storage)
* [Access app-specific files](https://developer.android.com/training/data-storage/app-specific)




# Ideas
* SolutionScreen not access EntryScreenViewModel. Therefore the EntryScreen composable must be provided with the id of the book entry it should display to get rid of the initBookEntry() method
* Bug: book title isn't updated in GraphScreenAppBar after import of book
* Bug: export crashed app when file to export to already exists


