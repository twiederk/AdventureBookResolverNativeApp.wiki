# Requirements
## Business
* [DONE] bug: notes always disappear (BookPanel)
* add IME Action done when editing the title of the entry (EntryDialog)
* select title of book entry when title is "untitled" (EntryDialog)
* render shadow behind entries



## Technical



# To-Dos
* bug: notes always disappear (BookPanel)
* render shadow behind entries
```
        private val shadowPaint = Paint(0).apply {
          color = 0x101010
          maskFilter = BlurMaskFilter(8f, BlurMaskFilter.Blur.NORMAL)
        }
        // Draw the shadow
        drawOval(shadowBounds, shadowPaint)
```


# Know-How



# Ideas
