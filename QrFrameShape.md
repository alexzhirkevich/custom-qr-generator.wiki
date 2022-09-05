Shape of the QR code eye frame.

```kotlin
fun interface QrFrameShape : QrShapeModifier
```

# Default implementations

| Implementation | Description |
| --- | --- |
| `QRFrameShape.Default` | Square shape |
| `QRFrameShape.AsPixelShape` | Special style for QR code eye frame - frame pixels will be counted as qr pixels. For example, `QrPixelShape.Circle` style will make eye frame look like a chaplet. |
| `QRFrameShape.Circle` | Circle shape |
| `QRFrameShape.RoundCorners` | Rounded corners shape |

# Comments

Any [`QrShapeModifier`](/alexzhirkevich/custom-qr-generator/wiki/QrShapeModifier) can be converted to `QrFrameShape ` using `QrShapeModifier.asFrameShape ` function