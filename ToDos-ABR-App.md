# Requirements
## Business
* Create CreateAction composable and call it by pressing the add button (fab)



## Technical
* update dependencies



# To-Dos
* implement validation
```
    fun `if label is empty do not add an action`() {
    fun `if id is empty do not add an action`() {
    fun `if id is same as current entry do not add an action`() {
    fun `add action`() {

    private fun isDataValidToCreateAction(actionLabel: String, actionId: String) =
        actionLabel.isNotEmpty() && actionId.isNotEmpty() && actionId.toInt() != game.book.getEntryId()

    private fun getErrorMessage(actionLabel: String, actionId: String): String {
        if (actionLabel.isEmpty()) return "Can't create action: Label is missing"
        if (actionId.isEmpty()) return "Can't create action: Id is missing"
        if (actionId.toInt() == game.book.getEntryId()) return "Can't create action: Id is same as current node"
        return ""
    }
```



# Know-How



# Ideas
