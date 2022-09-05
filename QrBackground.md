Style of the QR code background. Can consist of color, image or both.

```kotlin
data class QrBackground(
    val drawable: DrawableSource = DrawableSource.Empty,
    @FloatRange(from = 0.0, to = 1.0) val alpha : Float = 1f,
    val scale: BitmapScale = BitmapScale.FitCenter,
    val color: QrColor = QrColor.Solid(Color(0xffffffff))
)
```

#Properties

| Property | Description |
| --- | --- |
| [`drawable`](/alexzhirkevich/custom-qr-generator/wiki/DrawableSource) | Background image represented as a source of android `Drawable` |
| `alpha` | Level of background image transparency. From `0f` to `1f` |
| [`scale`](/alexzhirkevich/custom-qr-generator/wiki/BitmapScale) | Way of resizing image to the appropriate size |
| [`color`](/alexzhirkevich/custom-qr-generator/wiki/QrColor) | Color of the QR code background. Applied below image |