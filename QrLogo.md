QR code center logo

```kotlin
data class QrLogo(
    val drawable: DrawableSource = DrawableSource.Empty,
    @FloatRange(from = 0.0, to = 1/3.0) val size : Float = 0.2f,
    val padding : QrLogoPadding = QrLogoPadding.Empty,
    val shape: QrLogoShape = QrLogoShape.Default,
    val scale: BitmapScale = BitmapScale.FitCenter,
    val backgroundColor : QrColor = QrColor.Unspecified
)
```

# Properties

| Property | Description |
| --- | --- |
| `drawable` | Logo image represented as a source of android `Drawable` |
| `size` | Size of the logo relative to QR code actual pattern size. Should be from `0f` to `.333f`. Otherwise, code can be unreadable |
| `padding` | Style of the logo padding |
| `shape` | Shape of the logo. Applied both to image and padding |
| `scale` | Way of resizing image to the appropriate size |
| `backgroundColor` | Color of the code background. Applied below image |
