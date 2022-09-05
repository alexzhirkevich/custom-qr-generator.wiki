Shape of the QR code light and dark pixels

```kotlin
fun interface QrPixelShape : QrShapeModifier
```

# Default implementations

| Implementation | Description |
| --- | --- |
| `QrPixelShape.Default` | Square shape |
| `QrPixelShape.Circle` | Circle shape |
| `QrPixelShape.Rhombus` | Rhombus shape |
| `QrPixelShape.RoundCorners` | Rounded corners shape |
| `QrPixelShape.RoundCornersHorizontal` | Horizontal lines with rounded corners |
| `QrPixelShape.RoundCornersVertical` | Vertical lines with rounded corners |
| `QrPixelShape.Star` | Star shape |
