Way of resizing image to the appropriate size.

```kotlin
fun interface BitmapScale {

    fun scale(drawable: Drawable, width : Int, height : Int) : Bitmap
}
```

# Methods

```kotlin
fun scale(drawable: Drawable, width : Int, height : Int) : Bitmap
```

Create `Bitmap` from `Drawable` with desired `width` and `height` in a specific way.

# Default implementations

| Implementation | Description |
| --- | --- |
| `BitmapScale.FitCenter` | Simple resize. Image aspect ration can be broken |
| `BitmapScale.CenterCrop` | Crop given image and cut necessary bitmap from center. Image's aspect ratio will be kept |
