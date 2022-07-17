# Requirements
## Business
* remove save button, instead save game by every change automatically
* [DONE] EntryScreen: Bug: list of action isn't cleared/initialied
* [DONE] SolutionScreen: display number of reachable entries



## Technical
* [DONE] update dependencies
* [DONE] ViewModels get Game as constructor argument
* [DONE} Screens get ViewModels and navController as arguments



# To-Dos
* remove save button, instead save game by every change automatically
* handle exception in save
```
    private fun save() {
        try {
            bookViewModel.onSaveClick()
            Toast.makeText(this, "Saved: ${game.book.title}", Toast.LENGTH_SHORT)
                .show()
        } catch (exception: Exception) {
            Toast.makeText(
                this,
                "Save failed: ${exception.localizedMessage}",
                Toast.LENGTH_SHORT
            ).show()
        }
    }
```
* use latest stable version of abr-framework




# Know-How



# Ideas
* GraphViewModel, TraversalBookRenderer and BookViewModel are code smells


