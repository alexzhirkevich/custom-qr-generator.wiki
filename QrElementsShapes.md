Shapes of the QR code elements.

```kotlin
data class QrElementsShapes(
    val darkPixel : QrPixelShape = QrPixelShape.Default,
    val lightPixel : QrPixelShape = QrPixelShape.Default,
    val frame : QrFrameShape = QrFrameShape.Default,
    val ball : QrBallShape = QrBallShape.Default,
    val highlighting : QrHighlightingShape = QrHighlightingShape.Default,
)
```

# Properties

| Property | Description |
| --- | --- |
| `darkPixel ` | Shape of the dark QR code pattern pixels |
| `lightPixel ` | Shape of the light QR code pattern pixels |
| `frame ` | Shape of the QR code eye frame |
| `ball ` | Shape of the QR code eye ball |
| `highlighting ` | Shape of the QR code highlighting |