Colors of the QR code elements.

```kotlin
@Serializable
data class QrColors(
    val light : QrColor = QrColor.Unspecified,
    val dark : QrColor = QrColor.Solid(Color(0xff000000)),
    val frame : QrColor = QrColor.Unspecified,
    val ball : QrColor = QrColor.Unspecified,
    val highlighting : QrColor = QrColor.Unspecified,
    val symmetry : Boolean = true,
)
```

| Property | Description |
| --- | --- |
| `val light : QrColor` | Colour of the light QR code pixels |
| `val dark : QrColor` | Colour of the dark QR code pixels |
| `val frame : QrColor` | Colour of the QR code eye frame |
| `val ball : QrColor` | Colour of the QR code eye ball |
| `val highlighting : QrColor` | Colour of the dark QR code pattern highlighting. Applied on top of background, below pattern |
| `val symmetry : Boolean` | If symmetry is true, all QR code eyes will be painted the same way. Otherwise, painting can be mirrored |
