Shape of the QR code eye ball.

```kotlin
fun interface QrBallShape : QrShapeModifier
```

# Default implementations

| Implementation | Description |
| --- | --- |
| `QrBallShape.Default` | Square shape |
| `QrBallShape.AsPixelShape` | Special style for QR code ball - ball pixels will be counted as qr pixels. For example, `QrPixelShape.Circle` style will make QR code ball look like a square of 9 balls. |
| `QrBallShape.Circle` | Circle shape |
| `QrBallShape.Rhombus` | Rhombus shape |
| `QrBallShape.RoundCorners` | Rounded corners shape |

# Comments

Any [`QrShapeModifier`](/alexzhirkevich/custom-qr-generator/wiki/QrShapeModifier) can be converted to `QrBallShape` using `QrShapeModifier.asBallShape` function