# Requirements
## Business
* bug: zoom Level is lost, after visiting another fragment
* bug: lines of actions must be scaled according to zoom level
* bug: touch entry which is not the current entry, then the graph centers in current entry this should not happen. Instead the touched entry should be displayed for edit or nothing should happen.
* export graph to image
* render current path in TraversalBookRenderer



## Technical
* getExternalStoragePublicDirectory(String!): File! is deprecated



# To-Dos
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




# Know-How



# Ideas


