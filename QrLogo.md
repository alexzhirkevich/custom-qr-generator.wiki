QR code center logo

```kotlin
data class QrLogo(
    val drawable: DrawableSource = DrawableSource.Empty,
    @FloatRange(from = 0.0, to = 1/3.0) val size : Float = 0.2f,
    val padding : QrLogoPadding = QrLogoPadding.Empty,
    val shape: QrLogoShape = QrLogoShape.Default,
    val scale: BitmapScale = BitmapScale.FitCenter,
    val backgroundColor : QrColor = QrColor.Unspecified
)
```

| Property | Description |
| --- | --- |
| `val drawable : DrawableSource ` | Logo image represented as a source of android `Drawable` |
| `val size : Float ` | Size of the logo relative to QR code actual pattern size. Should be from `0f` to `.333f`. Otherwise, code can be unreadable |
| `val padding : QrLogoPadding ` | Style of the logo padding |
| `val shape : QrLogoShape ` | Shape of the logo. Applied both to image and padding |
| `val scale : BitmapScale ` | Way of resizing image to the appropriate size |
| `val backgroundColor : QrColor ` | Color of the code background. Applied below image |

# QrLogoPadding
Style of the logo padding

```kotlin
interface QrLogoPadding {

    val value : Float

    val shouldApplyAccuratePadding : Boolean

    fun apply(
        matrix: QrCodeMatrix, 
        logoSize: Int, 
        logoPos : Int,
        logoShape: QrLogoShape
    )

```

| Property | Description |
| --- | --- |
| `val value : Float` | Size of padding relative to logo size |
| `val shouldApplyAccuratePadding : Boolean` | Should ```Accurate``` padding be applied on top of this padding |

```kotlin
 fun apply
```

Apply padding to the `QrCodeMatrix`

| Default values | Description |
| --- | --- |
| `QrLogoPadding.Empty` | Empty logo padding. Some QR code pixels can be visible through the logo, if it has transparent parts |
| `QrLogoPadding.Accurate` | Accurate logo padding shape. Some QR code pattern pixels can be cut |
| `QrLogoPadding.Natural` | Similar to accurate, but all cute pixels will be fully removed |
