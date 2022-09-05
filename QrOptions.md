Used to apply visual styles for QR code.

```kotlin
data class QrOptions(
    @IntRange(from = 0) val width : Int,
    @IntRange(from = 0) val height : Int,
    @FloatRange(from = .0, to = .5) val padding : Float,
    val offset: QrOffset,
    val colors : QrColors,
    val logo: QrLogo,
    val background: QrBackground,
    val shapes: QrElementsShapes,
    val codeShape : QrShape,
    val errorCorrectionLevel: QrErrorCorrectionLevel
) 
```

# Properties

| Property | Description |
| --- | --- |
| `width` | Width of the output QR code image in pixels |
| `height` | Height of the output QR code image in pixels |
| `padding` | Padding of the QR code pattern. Should be from `0.0f` to `0.5f` |
| [`offset`](/alexzhirkevich/custom-qr-generator/wiki/QrOffset) | Offset of the QR code pattern relative to it padding. |
| [`colors`](/alexzhirkevich/custom-qr-generator/wiki/QrColors) | Colors of the QR code elements |
| [`logo`](/alexzhirkevich/custom-qr-generator/wiki/QrLogo) | QR code center logo |
| [`background`](/alexzhirkevich/custom-qr-generator/wiki/QrBackground) | Style of the QR code background |
| [`shapes`](/alexzhirkevich/custom-qr-generator/wiki/QrElementsShapes) | Shapes of the QR code elements |
| [`codeShape`](/alexzhirkevich/custom-qr-generator/wiki/QrShape) | Shape of the QR code pattern |
| [`errorCorrectionLevel`](/alexzhirkevich/custom-qr-generator/wiki/QrErrorCorrectionLevel) | Level of QR code error correction. Allows some parts of QR code to be damaged or used for the logo. |

# Comments
Should be created using ```QrOptions.Builder``` class or ```createQrOptions``` [DSL](/alexzhirkevich/custom-qr-generator/wiki/DSL) build function.
