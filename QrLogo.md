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

| Property | Description |
| --- | --- |
| `val drawable : DrawableSource ` | Logo image represented as a source of android `Drawable` |
| `val size : Float ` | Size of the logo relative to QR code actual pattern size. Should be from `0f` to `.333f`. Otherwise, code can be unreadable |
| `val padding : QrLogoPadding ` | Style of the logo padding |
| `val shape : QrLogoShape ` | Shape of the logo. Applied both to image and padding |
| `val scale : BitmapScale ` | Way of resizing image to the appropriate size |
| `val backgroundColor : QrColor ` | Color of the code background. Applied below image |
