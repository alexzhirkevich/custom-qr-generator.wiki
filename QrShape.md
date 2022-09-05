Shape of the QR code pattern.

```kotlin
interface QrShape {

    val shapeSizeIncrease : Float

    fun apply(matrix: QrCodeMatrix) : QrCodeMatrix

    fun pixelInShape(i : Int, j : Int, modifiedByteMatrix: QrCodeMatrix) : Boolean
}
```

# Properties

```kotlin
val shapeSizeIncrease : Float
```

Pattern shape size cannot be decreased. But is can be increased.
This value represents the increase of shape relative to the original one.

# Methods

```kotlin
fun apply(matrix: QrCodeMatrix) : QrCodeMatrix
```

Transform actual matrix or return bigger one. Matrix is already filled with pattern.

---

```kotlin
fun pixelInShape(i : Int, j : Int, modifiedByteMatrix: QrCodeMatrix) : Boolean
```

Decide if pixel fits inside a QR code shape. Matrix is already changed by `apply` function

# Default implementations

| Implementation | Description |
| --- | --- |
| `QrShape.Default` | Square shape |
| `QrLogoPadding.Circle` | Circle shape |
