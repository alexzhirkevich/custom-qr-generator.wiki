Generator of the QR code image.

```kotlin
interface QrCodeGenerator {

    fun generateQrCode(data: QrData, options: QrOptions) : Bitmap

    suspend fun generateQrCodeSuspend(data: QrData, options: QrOptions) : Bitmap
}
```

# Methods

```kotlin
fun generateQrCode(data: QrData, options: QrOptions) : Bitmap
```

Generate a QR code bitmap

---

```kotlin
suspend fun generateQrCodeSuspend(data: QrData, options: QrOptions) : Bitmap
```

Wrapper for `generateQrCode` with cancellation support. Always performs with `Dispatchers.Default`

# ThreadPolicy

Number of threads used for code generating. More threads does not mean more performance.

```kotlin
enum class ThreadPolicy {
    SingleThread, DoubleThread, QuadThread
}
```

# Instantiating 

Generator can be created using the following function:

```kotlin
fun QrCodeGenerator(
    context: Context,
    threadPolicy: ThreadPolicy = ThreadPolicy.SingleThread
) : QrCodeGenerator
```
