# Requirements
## Business



## Technical



# To-Dos



# Know-How



# Ideas
* new (additional) book renderer

* traverse down the tree
  * store the depth of each entry by going down
    * => top: depth * 500
    * => bottom: top + 250
  * calculate width of each leaves and sum up the required width by traversing up
    * => left: (children.width - width) / 2
    * => right: left + width
* find lowest left in tree and add the inverted(positive) value to all left and right coordinates

* render padding elements and allow separate color for debugging
* padding elements exist only between entries
* What is the condition to use the width of current entry and not the width of its children?
  * only entry on this depth level
  * last entry on this depth level

