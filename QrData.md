Payload of the QR code

```kotlin
fun interface QrData {

    fun encode() : String
}
```

# Default implementations

| Implementation | Description |
| --- | --- |
| `QrData.Text` | Plain text |
| `QrData.Url` | Web url |
| `QrData.Email` | Email |
| `QrData.GeoPos` | Latitude and longitude |
| `QrData.Bookmark` | Web browser bookmark |
| `QrData.Wifi` | Wi-fi hotspot |
| `QrData.EnterpriseWifi` | Enterprise Wi-fi hotspot with user authentication |
| `QrData.Phone` | Phone number |
| `QrData.SMS` | Sms/Mms |
| `QrData.BizCard` |  |
| `QrData.VCard` |  |
| `QrData.MeCard` |  |
| `QrData.YouTube` |  |
| `QrData.Event` | Calendar event |
| `QrData.GooglePlay` | Google Play Store |

# Comments

Default implementations does not validate input data.