# Requirements
## Business
* arrange graph entries centered above their children


## Technical



# To-Dos
* refactor TraversalBookRenderer.calculateEntry
  * does GraphEntry require property depth?
  * try to return mocked scaled color from GraphPaint to avoid Hamcrest matcher in verify statements
* What is the condition to use the width of current entry and not the width of its children?
  * only entry on this depth level
  * last entry on this depth level
* DoD
* Release



# Know-How



# Ideas
* use with to edge label to center label on x coordinates from label
* export graph to image
```
public static Bitmap loadBitmapFromView(View v) {
    Bitmap b = Bitmap.createBitmap( v.getLayoutParams().width, v.getLayoutParams().height, Bitmap.Config.ARGB_8888);                
    Canvas c = new Canvas(b);
    v.layout(v.getLeft(), v.getTop(), v.getRight(), v.getBottom());
    v.draw(c);
    return b;
}

try (FileOutputStream out = new FileOutputStream(filename)) {
    bmp.compress(Bitmap.CompressFormat.PNG, 100, out); // bmp is your Bitmap instance
    // PNG is a lossless format, the compression factor (100) is ignored
} catch (IOException e) {
    e.printStackTrace();
}

```
* bug: label of edges overlap entries in graph
* replace use of DepthBookRenderer class with BookRenderer interface in KoinConfiguration
* create test for TraveralBookRenderer with two smaller children above larger parent
* create test for TraveralBookRenderer with smaller children of another smaller child above larger parent

