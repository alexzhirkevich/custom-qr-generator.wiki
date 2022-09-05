Shape of the QR code highlighting.

```kotlin
fun interface QrHighlightingShape : QrShapeModifier
```

# Default implementations

| Implementation | Description |
| --- | --- |
| `QrHighlightingShape.Default` | Square shape |
| `QrHighlightingShape.Circle` | Circle shape |
| `QrHighlightingShape.RoundCorners` | Rounded corners shape |

# Comments

Any [`QrShapeModifier`](/alexzhirkevich/custom-qr-generator/wiki/QrShapeModifier) can be converted to `QrHighlightingShape` using `QrShapeModifier.asHightlightingShape` function