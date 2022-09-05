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
| [`darkPixel`](/alexzhirkevich/custom-qr-generator/wiki/QrPixelShape) | Shape of the dark QR code pattern pixels |
| [`lightPixel`](/alexzhirkevich/custom-qr-generator/wiki/QrPixelShape) | Shape of the light QR code pattern pixels |
| [`frame`](/alexzhirkevich/custom-qr-generator/wiki/QrFrameShape) | Shape of the QR code eye frame |
| [`ball`](/alexzhirkevich/custom-qr-generator/wiki/QrBallShape) | Shape of the QR code eye ball |
| [`highlighting`](/alexzhirkevich/custom-qr-generator/wiki/QrHighlightingShape) | Shape of the QR code highlighting |