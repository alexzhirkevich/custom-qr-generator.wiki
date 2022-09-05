Offset of the QR code pattern relative to it padding. Allows QR code pattern not to be centred but shifted to some angle.

```kotlin
data class QrOffset(
    @FloatRange(from = -1.0, to = 1.0) val x : Float,
    @FloatRange(from = -1.0, to = 1.0) val y : Float,
)
```

| Property | Description |
| --- | --- |
| `val x: Float` | Horizontal shift of the QR code pattern. Must be from `-1f` to `1f` |
| `val y: Float` | Vertical shift of the QR code pattern. Must be from `-1f` to `1f` |
