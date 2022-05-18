# Requirements
## Business
### Main Activity
* [DONE] remove clear history from main menu

### GenericCommandFragment
* replace all view stack components with composables
* remove solve, unvisited, way points and path from drop down
* use one common composable to display book entries

## Technical
* update dependencies



# To-Dos
* remove view output area and use composable output area instead
* remove GenericCommandPanel and all unnecessary view stack components
* inject Game in GenericCommandViewModel instead of GenericCommandPanel
* replace commands in drop down view with composables
  * replace with button (solve, unvisited, way points and path)
  * use same composable to display book entries
  * Path needs to be changed from output of string to output of List<BookEntry>
  * Create: needs book title as argument
  * Search: needs search string as argument
  * Run: needs entry id as argument
  * Roll die: needs number of dies and bonus as argument



# Know-How



# Ideas
