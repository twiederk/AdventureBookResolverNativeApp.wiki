# Requirements
## Business



## Technical
* [DONE] replace view app bar with compose app bar
* [DONE] replace view fab with compose fab
* [DONE] replace GraphFragment and GraphPanel with GraphScreen
  * [DONE] remove ViewPager
* [DONE] use compose navigation



# To-Dos
* DoD
* Release
* update and clean backlog



# Know-How
* [Views in Compose](https://developer.android.com/jetpack/compose/interop/interop-apis#views-in-compose)


# Ideas
* rename GenericCommand to Solution
* move all screens to screen package
* delete package of fragments
* MainAppBarViewModel and CreateBookScreenViewModel share the title property and should be consolidated in one view model
* move all private methods of MainActivity to ViewModel
* fix export to PNG
* Bug: GraphView doesn't update after Restart
* Bug: GraphAppBar doesn't update title after Load
* replace view GraphView with composable