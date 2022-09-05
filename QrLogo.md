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
| [`drawable`](/alexzhirkevich/custom-qr-generator/wiki/DrawableSource) | Logo image represented as a source of android `Drawable` |
| `size` | Size of the logo relative to QR code actual pattern size. Should be from `0f` to `.333f`. Otherwise, code can be unreadable |
| [`padding`](/alexzhirkevich/custom-qr-generator/wiki/QrLogoPadding) | Style of the logo padding |
| [`shape`](/alexzhirkevich/custom-qr-generator/wiki/QrLogoShape) | Shape of the logo. Applied both to image and padding |
| [`scale`](/alexzhirkevich/custom-qr-generator/wiki/BitmapScale) | Way of resizing image to the appropriate size |
| [`backgroundColor`](/alexzhirkevich/custom-qr-generator/wiki/QrColor) | Color of the code background. Applied below image |
