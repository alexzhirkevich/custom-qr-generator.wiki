Source of android `Drawable`

```kotlin
fun interface DrawableSource {

    suspend fun get(context: Context) : Drawable
}
```

# Methods

```kotlin
suspend fun get(context: Context) : Drawable
```

Get drawable using `context`

# Default implementations

| Implementation | Description |
| --- | --- |
| `DrawableSource.Empty` | Represents lack of `Drawable` |
| `DrawableSource.Resource` | Get drawable from app drawable resources |
| `DrawableSource.File` | Get drawable from android file system. App must have permission to read this file |

# Comments

It is `fun interface`. So, if you have direct `Drawable` instance, it can be easily wrapped to `DrawableSource`:

```kotlin
val source = DrawableSource { drawable }
```

[Serialization](/alexzhirkevich/custom-qr-generator/wiki/Serialization) will not work for this example