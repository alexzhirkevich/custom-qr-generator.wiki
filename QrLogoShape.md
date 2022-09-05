Shape of the QR code logo

```kotlin
fun interface QrLogoShape : QrShapeModifier
```

# Default implementations

| Implementation | Description |
| --- | --- |
| `QrLogoShape.Default` | Square shape |
| `QrLogoShape.Circle` | Circle shape |
| `QrLogoShape.Rhombus` | Rhombus shape |
| `QrLogoShape.RoundCorners` | Rounded corners shape |


# Comments

Any [`QrShapeModifier`](/alexzhirkevich/custom-qr-generator/wiki/QrShapeModifier) can be converted to `QrLogoShape` using `QrShapeModifier.asLogoShape` function