[`QrOptions`](/alexzhirkevich/custom-qr-generator/wiki/QrOptions) and [`QrData`](/alexzhirkevich/custom-qr-generator/wiki/QrData) can be serialized using [kotlinx-serialization](https://github.com/Kotlin/kotlinx.serialization) (actually any class
from style package can be serialized). All options and QrData classes have `@Serializable` annotation.
Every class with interface preperties (or property interfaces themselve) have companion object with
`defaultSerializersModule` property. It provides kotlinx-serialization `SerializersModule` that
can be used to serialize it default instances.

There is global value `QrSerializersModule`, that can be used to serialize any serializable class instance.

‼️ If you implemented custom shape, color or other option, it must be added to module.

Example (requires `org.jetbrains.kotlinx:kotlinx-serialization-json` dependency and `kotlinx-serialization` plugin):

```kotlin

val options = createQrOptions(1024){
    //...
}

val json = Json {
    serializersModule = QrSerializersModule
}

val string = json.encodeToString(options)
val decoded = json.decodeFromString<QrOptions>(string)

assert(options == decoded) // true for default options only
```

If you want to serialize custom options, `QrSerializersModule` must be extended:

```kotlin
@Serializable
class Custom : QrPixelShape {
    override fun invoke(
        i: Int, j: Int, elementSize: Int, neighbors: Neighbors
    ): Boolean {
        //...
    }
}

val options = createQrOptions(1024){
    shapes {
        darkPixel = Custom()
    }
}

val json = Json {
    serializersModule = SerializersModule {
        include(QrSerializersModule)
        polymorphic(QrPixelShape::class){
            subclass(Custom::class)
        }
    }
}

val string = json.encodeToString(options)
val decoded = json.decodeFromString<QrOptions>(string)

assert(options == decoded) //true
```

Serialization can be useful for remote config QR code style changing or to store
generated codes with their options for later modification (for ex, in QR code generator apps)