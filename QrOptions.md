# QrOptions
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

| Property | Description |
| --- | --- |
| `val width : Int` | Width of the output QR code image in pixels |
| `val height : Int` | Height of the output QR code image in pixels |
| `val padding : Float` | Padding of the QR code pattern. Should be from `0.0f` to `0.5f` |
| `val offset : QrOffset` | Offset of the QR code pattern relative to it padding. |
| `val colors : QrColors` | Colors of the QR code elements |
| `val logo : QrLogo` | QR code center logo |
| `val background: QrBackground` | Style of the QR code background |
| `val shapes: QrElementsShapes` | Shapes of the QR code elements |
| `val codeShape : QrShape` | Shape of the QR code pattern |
| `val errorCorrectionLevel: QrErrorCorrectionLevel` | Level of QR code error correction. Allows some parts of QR code to be damaged or used for the logo. |

Should be created using ```QrOptions.Builder``` class or ```createQrOptions``` DSL build function.
