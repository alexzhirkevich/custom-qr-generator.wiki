Style of QR code element painting

[Source](/alexzhirkevich/custom-qr-generator/blob/main/custom_qr_generator/src/main/java/com/github/alexzhirkevich/customqrgenerator/style/QrColor.kt)

```kotlin
fun interface QrColor  {

    @ColorInt
    operator fun invoke(i: Int, j: Int, width: Int, height: Int) : Int
}
```

# Methods

```kotlin
 @ColorInt
 operator fun invoke(i: Int, j: Int, width: Int, height: Int) : Int
```

Return [i,j] pixel color of current element

# Default implementations

| Implementation | Description |
| --- | --- |
| `QrColor.Unspecified` | Special color style. If it is applied to frame or ball - they will be painted as dark pixels. If it is applied to logo background - it will be painted as QR code background. Otherwise - returns transparent colour |
| `QrColor.Solid` | Solid color |
| `QrColor.LinearGradient` | Linear gradient |
| `QrColor.SquareGradient` | Square gradient |
| `QrColor.RhombusGradient` | Rhombus gradient |
| `QrColor.RadialGradient` | Radial gradient |
| `QrColor.CrossingGradient` | Crossing gradient |

