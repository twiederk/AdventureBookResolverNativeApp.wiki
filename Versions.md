# Version 5.6.0 (23.07.2022)
* Added load and save to internal files only
* Added export and import functionality


# Version 5.5.0 (18.07.2022)
* Added auto-save
* Added number of reachable entries to solution screen
* Bug fix: list of action isn't initialized


# Version 5.4.0 (28.05.2022)
* Added run command to EntryScreen
* Dropped AttributesAndBookFragment and InventoryFragment


# Version 5.3.0 (24.06.2022)
* Added InventoryScreen
* Added shadow to BookEntryId


# Version 5.2.0 (20.06.2022)
* Added drawer to GraphScreen
* Added bottom navigation


# Version 5.1.0 (19.06.2022)
* Added Solution to ActionsDropDow to navigate to SolutionScreen 
* Added touch event to BookEntryList to navigate to EntryScreen


# Version 5.0.0 (16.06.2022)
* Use Jetpack Compose instead of view system


# Version 4.27.0 (02.06.2022)
* Replaced AddActionDialog with CreateActionScreen composable


# Version 4.26.0 (29.05.2022)
* Added roll die buttons 
* Removed command drop down
* Simplified list of book entries


# Version 4.25.0 (26.05.2022)
* Create book from main menu with CreateBookScreen


# Version 4.24.0 (21.05.2022)
* Added buttons for path, way points, unvisited and solve (GenericCommandFragment)


# Version 4.23.0 (19.05.2022)
* Replace all view stack components with composables (GenericCommandFragment)
* Remove clear history from main menu


# Version 4.22.0 (25.04.2022)
* Display all entries of solution not only way points
* Display number of solution while calculating permutations


# Version 4.21.0 (23.04.2022)
* Added new ValidationBookSolver with optimized calculation of solution


# Version 4.20.0 (16.04.2022)
* Provide feedback while calculating solution


# Version 4.19.0 (26.03.2022)
* Added display of entry id to entry screen


# Version 4.18.1 (21.03.2022)
* Bug fix: old title was displayed in entry screen


# Version 4.18.0 (20.03.2022)
* Added selection of whole title in EntryScreen
* Added done IME action to title to close EntryScreen


# Version 4.17.0 (19.03.2022)
* Created EntryScreen with WayMarkDropDown.
* Moved GenericCommandPanel next to GraphPanel in tab order.


# Version 4.16.0 (13.03.2022)
* Display way mark in result list of unvisited entries
* Bug fix: clear output of last command, before display output of next command


# Version 4.15.0 (03.03.2022)
* Added search by entry id
* Bug fix: App crashed when save of game failed


# Version 4.14.0 (10.01.2022)
* draw below leaves, which are the first entry in the row
* bug fix: entry was not properly centered above its children
* bug fix: app crashed if image was to large to export to PNG
* way points are now displayed in a list where the way mark can be edited


# Version 4.13.0 (05.01.2022)
* Added search for book entries
* Display search result with compose
* Allow to set way mark of book entry in search result


# Version 4.12.0 (02.01.2022)
* Bug fix: notes always disappear (BookPanel)
* Added IME Action done when editing the title of the entry (EntryDialog)
* Added rendering of shadow behind entries


# Version 4.11.0 (30.12.2021)
* export graph to image
* Bug fix: lines of actions must be scaled according to zoom level
* Bug fix: touch entry which is not the current entry, then the graph centers in current entry this should not happen.
* Bug fix: zoom Level is lost, after visiting another fragment


# Version 4.10.0 (28.12.2021)
* Bug fix: open failed: EACCES (Permission denied) when loading a book from file on Android 11 (Scoped Storage)
* Added display of message when game is saved.


# Version 4.9.0 (23.11.2021)
* Added IMEActions to AddActionDialog
* Added save fab
* Display labels in alternating Y-position


# Version 4.8.0 (20.11.2021)
* bug: view is not centered, when moving to another entry
* center label on x coordinates from label
* add zoom of 10% and 25%


# Version 4.7.0 (08.11.2021)
* arrange graph entries centered above their children (TraversalBookRenderer)


# Version 4.6.0 (30.10.2021)
* display edge.label for actions to line in Graph
* display message if action isn't added, because of missing label or id


# Version 4.5.0 (28.10.2021)
* Render complete title of book entry in graph without overlapping other book entries


# Version 4.4.0 (26.10.2021)
* Added zooming (50%, 100%, 200%)
* Use -ktx libs


# Version 4.3.1 (25.10.2021)
* Bug fix: missing update of GraphPanel by closing EntryDialog with ok
* Bug fix: app crashes if adding an action pointing to the same id like the current entry
* Updated dependencies
* Added support for Android 12
* Removed dependency to jcenter
* Updated to Koin v3
* Replaced nhaarman with mockito-kotlin


# Version 4.3.0 (12.12.2020)
* click on current entry opens EntryDialog
* remove EntryPanel from EntryFragment
* Bug: note get lost, because event to save note isn't fired


# Version 4.2.0
* move to entry by touching entry in GraphView
* bug: graph isn't centered on first open of app
* get ABR running on laptop


# Version 4.1.0
* update Android Gradle Plugin
* update Kotlin
* update dependencies
* update targetSdkVersion
* fix ignored instrumented tests
* fix IntelliJ findings


# Version 4.0.0
* add in-app payment for empty book
* update versions of dependencies
* add plantUML for diagrams in asciidoctor
* moved DoR and DoD to wiki



# Version 3.2.0
* replace add action with floating action button (fab)
* Know-How
  * https://material.io/develop/android/components/floating-action-button/
  * https://medium.com/better-programming/android-free-courses-3b550ce388e6
  * https://www.udacity.com/course/material-design-for-android-developers--ud862



# Version 3.1.0
* Your anti-virus program might be impacting your build performance. Android Studio checked the following directories: C\Users\Torsten Wiederkehr\.gradle, D:\Android-SDK, E:\sourcecode\GraphView, C:\Users\Torsten Wiederkehr\.AndroidStudio3.5\system
* entry_fragment_layout.html add GraphPanel
* display entry.id in GraphEntry
* add restart to option menu
* Know-How
  * https://developer.android.com/reference/android/app/AlertDialog.Builder
  * https://www.mkyong.com/android/android-alert-dialog-example/
  * https://developer.android.com/guide/topics/ui/dialogs



# Version 3.0.0
* use Android Studio for development
* display graph in EntryFragment
  * move graph around
  * center on current entry
* Know-How
  * https://medium.com/quick-code/pinch-to-zoom-with-multi-touch-gestures-in-android-d6392e4bf52d
  * https://developer.android.com/training/gestures/scale
  * https://developer.android.com/training/custom-views/custom-drawing
  * https://developer.android.com/topic/performance/graphics/load-bitmap
  * https://developer.android.com/reference/kotlin/android/widget/ImageView
  * https://developer.android.com/reference/android/graphics/Canvas
  * https://developer.android.com/guide/topics/graphics/drawables
  * https://stackoverflow.com/questions/37518745/evenly-spacing-views-using-constraintlayout/37518746#37518746



# Version 2.2.1
* bug fix: set provisions and gold to initial values at restart


# Version 2.2.0
* display action in green if they lead to way point
* display action in red if they lead to dead end



# Version 2.1.0
* add commands to set way mark, display way points and solve the book
* handle exceptions in command execution



# Version 2.0.0
* update kotlin_version to 1.3.61
* delete ING files and decompress script
* fix willReturn errors
* color move button yellow if dest entry is unvisited, color move button blue if dest entry is visited
* disable eat button if provisions is zero
* package structure
  * domain: Game
  * gui: MainActivity
  * gui.entry: EntryPanel * Listeners
  * gui.attributesandbook: Attributes- and BookPanel * Listeners
  * gui.inventory: Gold- and ItemPanel * Listeners
  * gui.genericcommand: GenericCommandPanel * Listeners



# Version 1.3.0
* administer provisions



# Version 1.2.0
* implemented book note



# Version 1.1.0
* administer gold on InventoryPanel



# Version 1.0.0
* create own icon
  * Create app icons with Image Asset Studio (https://developer.android.com/studio/write/image-asset-studio)
  * Adaptive Symbol (https://developer.android.com/guide/practices/ui_guidelines/icon_design_adaptive.html)
* Bug: after loading book title of current entry isn't displayed in EntryPanel
  * log life cycle events: LogActivity, LogFragment



# Version 0.9.0
* Commands
  * RestartCommand
* Architecture
  * clean up Git commits
  * calculate effort for ABR, ABR - libGDX and ABR - Native App development
  * remove import of Mockito?
  * functions of game doesn't need to return String, if String is never shown
* Bug: load must update all panels



# Version 0.8.0
* Commands
  * AddItemToInventoryCommand
  * DisplayInventoryCommand
  * RemoveItemFromInventoryCommand
* Architecture
  * update com.android.tools.build:gradle to current version
  * increase font size of labels
  * Know-How
    * Styles and Themes (https://developer.android.com/guide/topics/ui/look-and-feel/themes)
    * What’s your text’s appearance? (https://medium.com/androiddevelopers/whats-your-text-s-appearance-f3a1729192d)



# Version 0.7.0
* Architecture
  * update com.android.tools.build:gradle to current version
  * create EntryFragment to avoid soft keyboard overlaying widgets
* EntryPanel
  * display hint in entry note edit text



# Version 0.6.0
* Architecture
  * document that *Listeners are KoinComponents to get their dependencies injected
  * document that Tests with Koin have the suffix KoinTest
  * convert into KoinComponents and inject game dependency
    * ExecuteOnClickListener
    * ClearOnClickListener,
    * AttributeOnClickListener
    * ActionMoveAdapter
  * support only portrait mode
* GenericCommandFragment
  * create GenericCommandPanel
* ActionPanel
  * instrumented test for move action
* Commands
  * DeleteCommand (ActionMoveRecyclerView with swipe)
  * Know-How
    * https://medium.com/@zackcosborn/step-by-step-recyclerview-swipe-to-delete-and-undo-7bbae1fce27e
    * https://developer.android.com/reference/android/support/v7/widget/helper/ItemTouchHelper.SimpleCallback
    * https://gist.github.com/keinix/b1aa2417dbea9311a1207eddf8b9d47b
    * https://stackoverflow.com/questions/36399787/how-to-count-recyclerview-items-with-espresso



# Version 0.5.0
* AddCommand
* EditCommand
* MoveCommand
* NoteCommand
* DisplayActionsCommand
* Know-How
  * https://developer.android.com/reference/android/support/v7/widget/RecyclerView.html RecyclerView Api
  * https://developer.android.com/guide/topics/ui/layout/recyclerview Create a List with RecyclerView
  * https://github.com/android/views-widgets-samples/tree/master/RecyclerViewKotlin/ views-widgets-samples RecyclerView



# Version 0.4.0
* DisplayPathCommand (Tries, Entries)
* use dependency injection (Dagger2 or Spring for Android)
  * Game should not be an companion object.
* Know-How
  * https://insert-koin.io/docs/2.0/getting-started/android/
  * https://insert-koin.io/docs/2.0/documentation/koin-core/index.html
  * https://insert-koin.io/docs/2.0/documentation/koin-android/index.html
* document panels in asciidoc
  * use ascii-doctor (https://asciidoctor.org/docs/asciidoctor-gradle-plugin/)



# Version 0.3.0
* DisplayAttributesCommand
* IncreaseAttributeCommand
* DecreaseAttributeCommand
* Know-How
 * https://developer.android.com/training/constraint-layout
 * https://developer.android.com/training/constraint-layout#adjust-the-view-size
* update IntelliJ Android plugins
* Bug: title text color is black instead of white
* replace Layout.pdf with layout for each fragment using html
* Know-How
  * https://www.w3schools.com/howto/howto_css_devices.asp
  * https://www.w3schools.com/howto/howto_js_mobile_navbar.asp



# Version 0.2.0
* LoadCommand
* SaveCommand
* improve test on classes
  * GenericCommandFragment
  * Game
  * MainActivity
* enable instrumented testing
* migrate to androidx
* Know-How
  * AndroidX
    * Migrating to AndroidX (https://developer.android.com/jetpack/androidx/migrate)
    * Maven artifact mappings (https://developer.android.com/jetpack/androidx/migrate/artifact-mappings)
    * Class Mappings (https://developer.android.com/jetpack/androidx/migrate/class-mappings)
  * Android Testing
    * Test your app: https://developer.android.com/studio/test
    * Build local unit tests: https://developer.android.com/training/testing/unit-testing/local-unit-tests.html
    * Build instrumented unit tests: https://developer.android.com/training/testing/unit-testing/instrumented-unit-tests.html
    * Writing and using Hamcrest Matchers: https://www.slideshare.net/shaiyallin/hamcrest-matchers
    * Advanced Android Espresso (https://www.youtube.com/watch?v=JlHJFZvZyxw#t=7m40s)
      * Espresso Samples: https://github.com/chiuki/espresso-samples



# Version 0.1.0 (30.09.2019)
* compress and decompress scripts
* display book title
* create layout for main, inventory and generic command tab
* implement generic command panel
* implement create book
